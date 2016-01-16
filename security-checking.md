* look at http://retirejs.github.io/retire.js/ for js
* https://security.sensiolabs.org/ for php
* https://www.owasp.org/index.php/Top_10_2013-A9-Using_Components_with_Known_Vulnerabilities

* first step, scan dependencies for vulnerabilities and provide a report
* second, bump dependency versions to secure ones and submit a pull request


For composer this API provides a json report
`curl -H "Accept: application/json" https://security.sensiolabs.org/check_lock -F lock=@/path/to/composer.lock`

It would be cool to be able to provide a way (API) to bump the patch version to the highest necessary to remove the problems, with the understanding that patch versions are 'safe' to upgrade.

This packagist API provides available versions `https://packagist.org/packages/[vendor]/[package].json`