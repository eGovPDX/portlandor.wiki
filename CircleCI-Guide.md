## Overview

The local DEV environment is based on Lando's [Pantheon recipe for Drupal8](https://github.com/lando/lando/tree/master/plugins/lando-recipes/recipes/pantheon). The center piece is the Web Server (Nginx) with the AppServer as the PHP processor. Cache (Redis), Index (Solr), Database (MariaDB), Node (Node.js) provide additional services to the AppServer. Edge (Varnish) and Edge_SSL (Nginx) provide caching in front of the Web Server.

![Lando overview](/eGovPDX/portlandor/raw/document/assets/images/lando-overview.png)

CircleCI also runs a Docker environment. The core containers are the web/app server (PHP+Apache) and the database server (MariaDB). A Selenium container with the latest stable Chrome browser is used for UI testing.

![CircleCI overview](/eGovPDX/portlandor/raw/document/assets/images/circleci-overview.png)

## Security

CircleCI authenticates GitHub and BitBucket accounts via OAuth. After the initial login process, CircleCI starts listening to commits and is able to checkout code. Anyone in your GitHub organization can view and update project settings.

To debug the container on CircleCI, you can choose the option "run tests with SSH" which will provide you a IP:port combo to SSH into. You need the same private key that you use to push commits to GitHub.

To run Terminus commands on Pantheon, CircleCI must have a machine token. The token and associated email address is securely set in "Build Settings -> Environment Variables" for PortlandOR in CircleCI settings page.

To push to Pantheon via Git, CircleCI needs a private key whose public key is trusted by your Pantheon account. This private key is set in "Permissions -> SSH Permissions".

## Workflow

The three key components shared across local DEV environment, CircleCI and Pantheon are **code, database, files**. GitHub contains what's unique for your site: custom developed code, dependency config, Drupal config files. Pantheon has the latest database and files. CircleCI is responsible to combine pieces from GitHub and Pantheon to build a test site, run Behat tests, and deploy the site to Pantheon.

After you log into CircleCI with your GitHub account for the first time, CircleCI starts to listen to changes in your GitHub projects via Webhooks. On PortlandOR, when a Pull Request is created, CircleCI checks out the latest code from the feature branch, runs composer to install all dependencies, import downloaded database, copy files from the TEST environment at Pantheon, run Drush to import config files to create a test environment in CircleCI. If Behat tests pass, CircleCI deploys the site to the Multidev feature branch environment on Pantheon. QA can start testing on the Multidev site.

![CircleCI workflow](/eGovPDX/portlandor/raw/document/assets/images/ci-workflow.png)

When the PR is merged into the Master branch, CircleCI runs the same "checkout -> test -> deploy" process. The only difference is that Master branch is deployed to the DEV environment instead of Multidev. The Multidev environment on Pantheon is automatically deleted if all tests on the PR merge succeed.
