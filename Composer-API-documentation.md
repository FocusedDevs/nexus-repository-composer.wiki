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

## /packages.json

This is the main composer endpoint which will be the first endpoint composer will access to retrieve information about other endpoints composer needs to call to do it's job.

    {
      "packages": [],
      "metadata-url": "/p2/%package%.json",
      "search": "https://packagist.org/search.json?q=%query%&type=%type%"
    }

* `metadata-url` => Relative path (probably also url) where composer can download package information. [Code reference](https://github.com/composer/composer/blob/e4038e5e3bffe22cb815dc1663ea76be96d4222e/src/Composer/Repository/ComposerRepository.php#L1234)
* `search` => Url to the search endpoint which includes placeholder to pass the search term. `composer search $term` will use this endpoint. [Code reference](https://github.com/composer/composer/blob/e4038e5e3bffe22cb815dc1663ea76be96d4222e/src/Composer/Repository/ComposerRepository.php#L556)

## /p2/%package%.json

This endpoint lists all versions of a given package. 

### Parameter

* `%package%` => Combination of vendor and package name. E.g. `psr/log`, `monolog/monolog`, `symfony/yaml`

    {
      "minified": "composer/2.0",
      "packages": {
        "psr/log": [
          {
            "name": "psr/log",
            "description": "Common interface for logging libraries",
            "keywords": [
              "log",
              "psr",
              "psr-3"
            ],
            "homepage": "https://github.com/php-fig/log",
            "version": "3.0.2",
            "version_normalized": "3.0.2.0",
            "license": [
              "MIT"
            ],
            "authors": [
              {
                "name": "PHP-FIG",
                "homepage": "https://www.php-fig.org/"
              }
            ],
            "source": {
              "url": "https://github.com/php-fig/log.git",
              "type": "git",
              "reference": "f16e1d5863e37f8d8c2a01719f5b34baa2b714d3"
            },
            "dist": {
              "url": "https://api.github.com/repos/php-fig/log/zipball/f16e1d5863e37f8d8c2a01719f5b34baa2b714d3",
              "type": "zip",
              "shasum": "",
              "reference": "f16e1d5863e37f8d8c2a01719f5b34baa2b714d3"
            },
            "type": "library",
            "support": {
              "source": "https://github.com/php-fig/log/tree/3.0.2"
            },
            "funding": [],
            "time": "2024-09-11T13:17:53+00:00",
            "autoload": {
              "psr-4": {
                "Psr\\Log\\": "src"
              }
            },
            "extra": {
              "branch-alias": {
                "dev-master": "3.x-dev"
              }
            },
            "require": {
              "php": ">=8.0.0"
            }
          }
        ]
      }
    }

* `packages: { "psr/log": [$object, $object]}` => each `$object` will be [composer.json](https://github.com/php-fig/log/blob/master/composer.json) of the tagged version of the selected composer package.

## /search.json?q=%query%&type=%type%

This endpoint returns a list of found packages matching the given search options.

### Parameter

* `%query%` => Search term to find packages. Composer will urlencode the given term (`composer search $term`)
* `%type%` => Type of the package which should be found. [Officially supported types.](https://getcomposer.org/doc/04-schema.md#type) Can be empty which should default to type `library`.

    {
      "results": [
        {
          "name": "monolog/monolog",
          "description": "Sends your logs to files, sockets, inboxes, databases and various web services",
          "url": "https://packagist.org/packages/monolog/monolog",
          "repository": "https://github.com/Seldaek/monolog",
          "downloads": 716941496,
          "favers": 21770
        }
      ]
    }
