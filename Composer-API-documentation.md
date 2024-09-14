This Nexus Repository Manager plugin implements the API required by the composer package manager used by PHP developer.

There are multiple services already implementing the api to certain degree. The best reference implementation is packagist.org as that is the default source for composer packages.

Other known tools which implement a composer compatible api are:
* [Gitlab](https://docs.gitlab.com/ee/user/packages/composer_repository/)
* [JFrog Artifactory](https://jfrog.com/help/r/jfrog-artifactory-documentation/php-composer-repositories)
* [Nexus Repository Manager (by this plugin)](https://github.com/FocusedDevs/nexus-repository-composer)
* [Satis](https://github.com/composer/satis)

References to other composer API documentations (might not include full api specification):
* [https://packagist.org/apidoc](https://packagist.org/apidoc)
* [https://docs.gitlab.com/ee/api/packages/composer.html](https://docs.gitlab.com/ee/api/packages/composer.html)

***

# Most important API endpoints

This documentation only mentions the endpoints and elements used by composer version 2. As composer version 1 is obsolete we do not document these fields and endpoints.

We include `packagist.org` as url if the api etc. requires it.

## Main repository endpoint

`/packages.json`

    {
      "packages": [],
      "metadata-url": "/p2/%package%.json",
      "search": "https://packagist.org/search.json?q=%query%&type=%type%"
    }

* `metadata-url` => Relative path (probably also url) where composer can download package information. [Code reference](https://github.com/composer/composer/blob/e4038e5e3bffe22cb815dc1663ea76be96d4222e/src/Composer/Repository/ComposerRepository.php#L1234)
* `search` => Url to the search endpoint which includes placeholder to pass the search term. `composer search $term` will use this endpoint. [Code reference](https://github.com/composer/composer/blob/e4038e5e3bffe22cb815dc1663ea76be96d4222e/src/Composer/Repository/ComposerRepository.php#L556)
