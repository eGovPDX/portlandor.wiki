## Overview

The local DEV environment is based on Lando's [Pantheon recipe for Drupal8](https://github.com/lando/lando/tree/master/plugins/lando-recipes/recipes/pantheon). The center piece is the Web Server (Nginx) with the AppServer as the PHP processor. Cache (Redis), Index (Solr), Database (MariaDB), Node (Node.js) provide additional services to the AppServer. Edge (Varnish) and Edge_SSL (Nginx) provide caching in front of the Web Server.

![Lando overview](/eGovPDX/portlandor/raw/document/assets/images/lando-overview.png)

CircleCI takes the code, runs Composer to install dependencies, import DB and user files from Pantheon, and run Drush to import config files. To deploy the site, everything except DB and user files are copied over to Pantheon as is.

![CircleCI overview](/eGovPDX/portlandor/raw/document/assets/images/circleci-overview.png)

## Workflow

Once you log into CircleCI with your GitHub account, CircleCI listens to changes in your GitHub projects via Webhooks. On PortlandOR, when a Pull Request is created, CircleCI checks out the latest code from the feature branch and pull database and files from the TEST environment at Pantheon to create a test environment in CircleCI. Behat tests are run in this test environment. If tests pass, CircleCI deploys the code to the Multidev environment on Pantheon.

![CircleCI workflow](/eGovPDX/portlandor/raw/document/assets/images/ci-workflow.png)

When the PR is merged into the Master branch, CircleCI runs the same "checkout -> test -> deploy" process. The main difference is that it deploys to the DEV environment instead of Multidev. The Multidev environment on Pantheon is automatically deleted if all tests on the PR merge succeed.
