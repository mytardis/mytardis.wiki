# Introduction[](#Introduction)

This page details the parameters to be used for the architectural review
and scalability testing.

# Details[](#Details)

Data from the Australian Synchrotron suggests that Datafiles typically
have 10 - 15 parameters associated with them.

Based on sampling at the Australian Synchrotron, experiments typically
only contain a few datasets, maybe 6, and may contain up to 20,000
datafiles.

To allow for 10 year growth, and based on the above numbers, scalability
testing for TARDIS will assume the following table sizes:

  ------------------------ --------------
  Table                    Record Count
  Experiment               20,000
  Dataset                  60,000
  Dataset\_File            50,000,000
  ExperimentParameterSet   30,000
  DatasetParameterSet      80,000
  DatafileParameterSet     70,000,000
  ExperimentParameter      300,000
  DatasetParameter         800,000
  DatafileParameter        500,000,000
  Schema                   100
  ParameterName            10,000
  ExperimentOwner          100,000
  Author                   100,000
  AuthorExperiment         100,000
  UserProfile              60,000
  ------------------------ --------------

# Method[](#Method)

Our method of testing is based on the following assumptions:

-   The bottleneck is in processing the vast amount of parameters in the
    database
-   There are approximately 700-1200 experiments per year, and an
    average of 10000 for 10 years
-   Concurrent usage of the system is not an issue

To test the system, we will pick a representation set of METS (minimum
6) for ingest. Once we have this set, we will do the following:

1.  Write a script to take the METS files as input and generate a large
    amount of parameters in the database. (We can assume that the
    non-indexed field can just contain repetitive data - to view the
    index structure of the db, see
    [MyTardisDBIndexStructure](MyTardisDBIndexStructure))
2.  Write a script to automate standard operations such as view, edit,
    download and search for experiments, record the time for each
    operation in csv format.

There should be 5 iteration cycle, each one with a different
(increasing) number of parameters in the database. The numbers should be
as follows:

  ----------- -------------------
  Iteration   No. of parameters
  1           0
  2           500,000
  3           5 million
  4           50 million
  5           500 million
  ----------- -------------------

We shall automate the tests to run overnight.

# Set Up[](#Set_Up)

We need the following set up:

1.  A CentOS VM to host the myTardis server (see
    [MyTardisApacheSetup](MyTardisApacheSetup) for
    details on how to serve up myTardis with Apache)
2.  A real machine to host a postgres database (see
    [PostgresDBInstructions](PostgresDBInstructions)
    for details on how to set up myTardis with a postgres DB)

The real machine with postgres db has 1TB space The server VM has 40GB
space We use the myTARDIS code from the trunk, SVN [revision
2019](/p/mytardis/source/detail?r=2019).

# Implementation[](#Implementation)

Here are the different stages of implementation

## Repository Setup[](#Repository_Setup)

We have set up the scalability testing repository in this location:

[https://mytardis.googlecode.com/svn/apps/scalability\_testing/](https://mytardis.googlecode.com/svn/apps/scalability_testing/)

Here is a brief outline of the directory structure of this repository:

~~~~ {.prettyprint}
scalability_testing
  - data
      + input      <-- this folder should hold sample METS files
      + output     <-- this folder should hold generated METS files
  + doc
  - script   
     + results     <-- this folder holds the results (including output logs, wget dumps and the recorded times for each wget operation) for each iteration
     __init__.py
     generate_data.py <-- this module generates METS files with randomised parameters
     getallstats.py <-- this script parses through all xml files in /input and get parameters information 
     ingest.py     <-- this module ingests the randomised METS files
     main.py       <-- this is the harness script for scalability testing, runs all other scripts
     operations.py     
     parse_mets.py
     randomiser.py
     util.py
     README.txt    <-- this is the basic instructions on how the test should be run
     register.sh   <-- this is the script that ingests METS file
     sumparams.py  <-- this script does the maths on how many files should be generated for each iteration
     time_ops.py   <-- this module runs the wget commands and record the time taken
  __init__.py   
~~~~

## Pre-processing[](#Pre-processing)

Before we can start running the tests, we need to determine the
following

-   What METS files we want to use
-   Given the set of METS files, how many files with randomised data do
    we generate from each of those METS files to make up the number of
    parameters for each iteration

### Choose the METS file set[](#Choose_the_METS_file_set)

We have picked at least 1 METS file from a different Beamline for input,
and try registering those files and see if they can be ingested
properly. Some have issues of 'None' values in float parameters, we do
not use those.

Here is the list of files we used:

  --------------------- --------------
  filename              size (bytes)
  IR\_1113.xml          5828859
  IR\_1164.xml          201046
  Kowari\_689.xml       196925
  mets-1070\_SAXS.xml   5000118
  mets-1071\_SAXS.xml   4706934
  mets-1115\_ir.xml     115234
  mets-1128\_SAXS.xml   1667689
  mets-1156\_mx.xml     2771776
  mets-1162\_SAXS.xml   11907549
  mets-1163\_saxs.xml   11933133
  MX\_1021.xml          26112245
  MX\_1045.xml          5701893
  Platypus\_675.xml     783822
  Quokka\_673.xml       4462820
  Wombat\_687.xml       141545
  --------------------- --------------

Note that we did not use any files from Echidna, because the input METS
for Echidna has None for the float parameter `ChemicalAmount`, and thus
fails ingestion.

Once we have this list, we put these files in "/data/input"

### Find out how many METS files to
generate[](#Find_out_how_many_METS_files_to_generate)

We now have the necessary input files for generating METS files with
randomised parameters, but we need to work out how many do we need to
generate for each different METS file.

We use the script "getallstats.py" to get the parameter count for each
METS files in the "/data/input" directory. For parameter details of each
METS file, please see "/scalability/script/params\_stats.txt"

Once we have the numbers (in "params\_stats.txt"), we run the script
"/scalability/script/sumparams.py" to get the numbers we need for each
iteration. Here is the output we got:

~~~~ {.prettyprint}
Total params: 551618
500,000 params     = 1 file (which makes 551618 params) <-- that's generate 1 file from each MET files in the /input directory
5,000,000 params   = 9 files (which makes 4964562 params)
50,000,000 params  = 90 files (which makes 49645620 params)
500,000,000 params = 906 files (which makes 499765908 params)
~~~~

## Running each iteration cycle[](#Running_each_iteration_cycle)

For each run, there are 3 phases:

Generate METS files with randomised parameters (output files are stored
in "/data/output")

Ingest the METS files generated

Run the following operations (and record their times in a csv):

-   ingest
-   list experiments
-   view an experiment
-   view metadata of an experiment
-   download METS
-   search by title
-   search by EPN
-   search by filename (we chose filename searcg on IR datafile)
-   search by numerical value (we chose "peak from" search on IR
    datafile)
-   search by string value (we chose "sampling procedure" search on IR
    datafile)

To automate these operations, all apart from "ingest" (we use curl for
that, see "/scalability\_testing/script/register.sh") we use wget and
enables cookie handling. We first do a wget log in, save the cookie,
then use the cookie info for the rest of the operations.

On how to run the test harness, please see
"scalability\_testing/script/README.txt"

## Post-processing[](#Post-processing)

Once the script has finished running, you'll get the following
artefacts:

-   index.html`*` files: these are outputs of the wgets
-   result.csv : the recorded times for each wget
-   output.log : the console output for each iteration

You can cross-reference the operations in "output.log" and the
corresponding "index.html`*`" to see whether the wget operations were
successful.

These files are saved in
"scalability\_testing/script/results/iterationX", where X is the
iteration number

## Analysis of results[](#Analysis_of_results)

First run results so far:

  --------------- --------------- ------------- ------------- --------------- -------------- -------------- ------------- ----------------- ------------------------- -------------------------
  No. of params   Ingest Exp      List Exp      View Exp      View Metadata   Download Exp   Search title   Search EPN    Search Filename   Search Numerical          Search String
  0               127.47314 sec   0.03901 sec   n/a           n/a             n/a            0.22096 sec    0.14870 sec   0.00372 sec       6.54140 sec               0.71611 sec
  500,000         128.28417 sec   0.05886 sec   0.11137 sec   0.08104 sec     3.37951 sec    0.22998 sec    0.25583 sec   0.00570 sec       0.04819 sec               0.31942 sec
  5 million       127.15251 sec   0.06651 sec   2.39880 sec   1.19870 sec     42.07138 sec   0.34900 sec    0.21463 sec   15.79082 sec      215.29315 sec             22.76243 sec
  50 million      130.14675 sec   0.07268 sec   0.99635 sec   0.46590 sec     41.72872 sec   0.88986 sec    0.25759 sec   n/a (timed-out)   n/a (failed to connect)   n/a (failed to connect)
  --------------- --------------- ------------- ------------- --------------- -------------- -------------- ------------- ----------------- ------------------------- -------------------------


