1. Ensure that the commit message of any commit that changes the database starts with "Migrate:". Rebase if necessary.
2. Ensure we're on the master branch
3. Make a new commit updating the version number, in ``src/easydmp/__init__.py``, ``docs/conf.py`` and ``CHANGELOG.rst``. The commit message should be "Bump version to {version}".
4. Tag that commit with "v{version}" and add a brief summary of the changes as the tag message
5. Push the code to the official repo
6. Update the deployment repo(s) (currently only kubernetes) to use the new code, via the version-number, and commit as per the rules of that repo, push.
7. After the push, if any of the commits in the new release starts with "Migrate:", run the migration on the production database
8. After the migration, wait for staging to be up (check!), then activate the final push to production