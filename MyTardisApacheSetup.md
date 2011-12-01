# Assumptions[](#Assumptions)

Here we assume the following

-   You are setting this up on a CentOS VM
-   You already checked out the code for myTARDIS
-   You have started setting up according to install.rst
-   You already set up the postgres database to myTARDIS

# Pre-requisites[](#Pre-requisites)

Make sure you have these components before you start:

**Apache** Python26 **python26-mod\_wsgi** python26-devel **gcc**
openssl-devel

# Steps[](#Steps)

1.  Add these 2 lines to "settings.py":
2.  Create python26\_mod\_wsgi.conf (be sure to change the path
    accordingly)
3.  Add "Executable" permission to the parent directory of "myTardis"
4.  Restart the server
5.  Visit the url `http://<your_vm_address_here>`, you should see
    MyTardis up and running

# Troubleshooting[](#Troubleshooting)

Things to check when you can't connect and not sure why:

Error logging: "/var/log/httpd/error\_log"

Try `wget localhost` from the VM and see if you can connect. If not,
check the following:

-   IPTables - configure it to allow 80/443 through
-   SELinux - Check that: Security Level = Disabled. SELinux = Disabled

