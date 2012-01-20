If you're submitting a pull request, please run through this check-list first:

 1. Have you merged or rebased your change against the current master?
 2. Have you run the full suite of tests in a clean environment? ie:

```bash
# Clean your environment
unset PYTHON_SETTINGS_MODULE
find . -name '*.py[co]' -delete
# Clean install and full test
bin/buildout install && bin/django test --no-skip
```

 3. Does your change introduce new code? You should have tests covering it.
 4. Does your change introduce new features? You should update the documentation in `docs/` accordingly.