This Nexus Repository Manager plugin implements the API required by the composer package manager used by PHP developer.

There are multiple services already implementing the api to certain degree. The best reference implementation is packagist.org as that is the default source for composer packages.

Other known tools which implement a composer compatible api are:
* [Gitlab](https://docs.gitlab.com/ee/user/packages/composer_repository/)
* [JFrog Artifactory](https://jfrog.com/help/r/jfrog-artifactory-documentation/php-composer-repositories)
* [Satis](https://github.com/composer/satis)

References to other composer API documentations (might not include full api specification):
* [https://packagist.org/apidoc](https://packagist.org/apidoc)
* [https://docs.gitlab.com/ee/api/packages/composer.html](https://docs.gitlab.com/ee/api/packages/composer.html)