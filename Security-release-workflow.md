To pull together a quick security release, follow the steps below:

1. In your local environment, `git checkout master` and `git pull origin` to make sure you local is up to date.

2. Download the latest database from Dev in Pantheon and put it into your local project in `/artifacts`.

3. Import the database: `lando db-import artifacts/[database]`. 

4. `git checkout -b powr-[ID]` with ID equal to the issue created in Jira to track the hotfix.

5. `lando composer install` to get your files caught up to the latest build.

6. `lando drush cim` to ensure all changes in the codebase are applied.

7. `lando composer update` will update all dependencies, but generally, we want to only update the packages affected by a security update. `lando update drupal/core --with-dependencies` would update just core and any dependencies for example.

8. `lando drush updb` to update the database with any changes from the composer update.

9. `lando drush cex` to ensure you have any config changes caused by the updates.

10. `git add -A` to add the files to git and `git commit -m "POWR-[ID] apply security updates"`.

11. `git fetch` to get any changes since you started. `git rebase -i origin/master` to clean up your commit to be at the tip of HEAD.

12. `git push -u origin powr-[ID]` to push to GitHub and set it as the remote.

13. Open the pull request and request reviewers. This will trigger a build to a multidev site and run automated smoke tests.

14. When build has passed (green), then you can merge the PR to add the security changes to master. This will build to the Dev environment.

15. TODO: ~Trigger full BDD test suite manually.~

16. Check Dev to make sure build was successful and the status report to make sure that all necessary code is up to date.

17. Open Test within Pantheon and trigger build to copy up code from Dev and a database down from Prod. Make sure to run update database and ensure that all configuration successfully imported.

18. TODO: ~Repeat on Production~