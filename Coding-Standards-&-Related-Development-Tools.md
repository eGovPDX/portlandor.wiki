In order to keep our custom code consistent and maintainable, developers on the POWR project should adhere to standardized Drupal/php coding conventions as described in detail on Drupal.org. Developers are encouraged to read and follow these well-established conventions.

For the time being, individual developers are responsible for writing code that follows these standards and employing development tools that aid that goal, and standards will be enforced though code reviews done as part of pull requests.

## Standards documentation
* [Standards overview](https://www.drupal.org/docs/develop/standards)
* [Coding standards](https://www.drupal.org/docs/develop/standards/coding-standards)
* [API documentation and comment standards](https://www.drupal.org/docs/develop/coding-standards/api-documentation-and-comment-standards)
* [API documentation samples](https://www.drupal.org/docs/develop/coding-standards/api-documentation-samples)
* [CSS](https://www.drupal.org/docs/develop/standards/css)
* [Javascript](https://www.drupal.org/docs/develop/standards/javascript)
* [Object-oriented code](https://www.drupal.org/docs/develop/coding-standards/object-oriented-code)
* [PHP exceptions](https://www.drupal.org/docs/develop/coding-standards/php-exceptions)
* [Twig coding standards](https://www.drupal.org/docs/develop/coding-standards/twig-coding-standards)

## Recommended development tools
Though not mandated, developers are encouraged to use VS Code as their primary IDE. The extensions listed here are geared towards VS Code users, but equivalent extensions may be available for other editor tools. 

Visit [Configuring Visual Studio Code](https://www.drupal.org/docs/develop/development-tools/configuring-visual-studio-code) for the full list of recommendations from Drupal.org, as well as recommended editor settings for each extension.

* Debugger for Chrome (msjsdiag.debugger-for-chrome) is a Microsoft official extension that adds JavaScript debugging support.
* PHP Debug (felixfbecker.php-debug) provides launch configuration support for XDebug. Requires XDebug.
* PHP DocBlocker (neilbrayfield.php-docblocker) provides auto-complete for PHP docblocks.
* PHP Intelephense (bmewburn.vscode-intelephense-client) provides support for PHP intellisense that supports any PHP file (module, inc, etc...), which is not supported by the
* PHP IntelliSense (felixfbrecker.php-intellisense) extension. phpcs (ikappas.phpcs) provides integration for PHP CodeSniffer (phpcs) code linting.
* Composer (ikappas.composer) provides an interface to Composer dependency manager for PHP. It also provides schema validation for composer.json configuration files.
* Twig Language 2 (mblode.twig-language-2) provides snippets, syntax highlighting, hover, and formatting for the Twig file format.
* PHP_CodeSniffer is a library that tokenises PHP, JavaScript and CSS files and detects violations of a defined set of coding standards.

