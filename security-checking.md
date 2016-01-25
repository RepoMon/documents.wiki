## js
* http://retirejs.github.io/retire.js/ for js
* https://nodesecurity.io/tools
* https://docs.npmjs.com/cli/outdated 

## php
* https://security.sensiolabs.org/ for php

## general
* https://www.owasp.org/index.php/Top_10_2013-A9-Using_Components_with_Known_Vulnerabilities

## plan
* first step, scan dependencies for vulnerabilities and provide a report
* second, bump dependency versions to secure ones and submit a pull request


For composer this API provides a json report
`curl -H "Accept: application/json" https://security.sensiolabs.org/check_lock -F lock=@/path/to/composer.lock`

It would be cool to be able to provide a way (API) to bump the patch version to the highest necessary to remove the problems, with the understanding that patch versions are 'safe' to upgrade.

This packagist API provides available versions `https://packagist.org/packages/[vendor]/[package].json` - it could be read and used to bump patch versions of libs to the highest. 

This could cause problems though and maybe a better API would provide the highest safe patch version for any packagist library.

An API would develop over time records of libs and issues and by using the security API which patches fix which problems.

eg. supply the library and the current version and it responds with the safest version.

GET http://safe-version-service/vendor/library/version (this is a composer format, for npm packages specify the vendor as npm? or add a language parameter before vendor?

Respond with either the same version if it is safe or next highest safe if not?

build up the database on demand

Then deal with updating a composer file and all its dependencies.

