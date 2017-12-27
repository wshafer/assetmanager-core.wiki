Upgrading from version 1 to version 2 should be pretty straight forward.   First we need to update our composer.json file to point to the new package.

Locate the following 
```
    "require" {
        "rwoverdijk/assetmanager" : "1.*"
    }
```

Change this to read:
```
    "require" {
        "wshafer/assetmanager" : "2.0.0-beta"
    }
```

Next run a `composer update` and you should be all set to go.


[BC BREAKS]
There is one backwards compatibility break that you should be aware of.  In version 1 you could set the filters on the extension of the target asset.  This is no longer the case.  Filters are now applied based on the source files extension.

Here's what an extension filter might look like in V1:

```
    'asset_manager' => [
        'resolver_configs' => [
            'private_collections' => [
                'assets/less.css' => [
                    __DIR__.'/../../assets/less.less',
                ],
            ],
        ],

        'filters' => [
            'css' => [
                [
                    'filter' => 'Lessphp'
                ]
            ],
        ],
    ],
```

To fix this you'll want to update this to point at the actual .less extension:

```
    'asset_manager' => [
        'resolver_configs' => [
            'private_collections' => [
                'assets/less.css' => [
                    __DIR__.'/../../assets/less.less',
                ],
            ],
        ],

        'filters' => [
            'less' => [
                [
                    'filter' => 'Lessphp'
                ]
            ],
        ],
    ],
```

Other minor BC breaks to note:
    * MimeType now based off of requested file extension instead of the source files.
    * Systems umask will no longer be overwritten when using file caches.