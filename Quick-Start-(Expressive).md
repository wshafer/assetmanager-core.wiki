This quick start aims at giving you an idea of what the asset manager is capable of. We will not be applying filters or caching. If you want to know how to apply either of these take a look at those pages in the wiki.

***

## Let's get started
We will use a standard [Expressive skeleton application](https://github.com/zendframework/ZendSkeletonApplication) and [Composer](http://getcomposer.org/):

```bash
~$ composer create-project zendframework/zend-expressive-skeleton expressive-test
Installing zendframework/zend-expressive-skeleton (2.0.3)
  - Installing zendframework/zend-expressive-skeleton (2.0.3): Loading from cache
 
~$ ./composer.phar require wshafer/assetmanager
./composer.json has been updated
Loading composer repositories with package information
Updating dependencies (including require-dev)
Package operations: 4 installs, 0 updates, 0 removals
  - Installing symfony/process (v3.3.9): Downloading (100%)         
  - Installing kriswallsmith/assetic (v1.4.0): Downloading (100%)         
  - Installing wshafer/assetmanager-core (dev-master b1bf9b3): Cloning b1bf9b3ab3 from cache
  - Installing wshafer/assetmanager-expressive (dev-master ff74a8f): Cloning ff74a8fc61 from cache

  Please select which config file you wish to inject 'AssetManager\Expressive\Module' into:
  [0] Do not inject
  [1] config/config.php
  Make your selection (default is 0):1

  Remember this option for other packages of the same type? (y/N)y

Installing AssetManager\Expressive\Module from package wshafer/assetmanager-expressive
Writing lock file
Generating autoload files

```

Next we'll need to register the middleware where the Assetmanager will run after everything but
just before we return any "not found" responses.   From a standard install we'll put this
just before `$app->pipe(NotFoundHandler::class);`

`config/pipeline.php`
```php
<?php

// ...

// Register the dispatch middleware in the middleware pipeline
$app->pipeDispatchMiddleware();

// Register the Assetmanager middleware
$app->pipe(\AssetManager\Expressive\MiddleWare\AssetManagerMiddleware::class);

// At this point, if no Response is return by any middleware, the
// NotFoundHandler kicks in; alternately, you can provide other fallback
// middleware to execute.
$app->pipe(NotFoundHandler::class);
```

Run the Application 
```bash
~$php -S 0.0.0.0:8080 -t public
```


## Assets
To verify that everything works, we will add a simple asset that will just paint everything in our page as green (just to make things really really obvious). It will be our `src/App/public/test-asset.css` (The `public` dir does not yet exist in the application, you will need to create it):

```css
* {color: green;}
```

We now need to teach the AssetManager where to look for our assets. To do so, we will edit our module's configuration. Now let's go to `src/App/src/ConfigProvider.php`, we need to add following configuration:

```php
<?php

namespace App;

/**
 * The configuration provider for the App module
 *
 * @see https://docs.zendframework.com/zend-component-installer/
 */
class ConfigProvider
{
    /**
     * Returns the configuration array
     *
     * To add a bit of a structure, each section is defined in a separate
     * method which returns an array with its configuration.
     *
     * @return array
     */
    public function __invoke()
    {
        return [
            'dependencies' => $this->getDependencies(),
            'templates'    => $this->getTemplates(),
            'asset_manager' => [
                'resolver_configs' => [
                'paths' => [
                    __DIR__ . '/../public/',
                ],
            ],
        ];
    }

// etc...
```

This basically means that any request that couldn't be routed to a controller will check also within our module's `public/` dir and eventually serve an asset from there.

__Warning__! By configuring your application this way, you're basically telling PHP to serve any content from within your module's public/ dir. This also means PHP sources (as text) if there are any in there. Keep it in mind!  Remember to read the [Resolvers](https://github.com/wshafer/assetmanager-core/wiki/Resolvers) section
to find different ways to configure your assets.

## Checking if it works
Once you've done all this, open your browser and go to `http://localhost:8080/test-asset.css`. You should see the contents we wrote in the CSS file before.

That's it! You can now add your CSS file in your `src/App/templates/app/home-page.phtml` as follows if you want (Using Zend View for example):
```php
<?php
    echo $this->headLink()->prependStylesheet('/test-asset.css');
?>
```
Enjoy! You can now build your modules to ship any images, js or generally assets!

## Next up
Now that you have a nice working example, it's time to move on to [caching](https://github.com/wshafer/assetmanager-core/wiki/Caching) and [check out the other wiki pages](https://github.com/wshafer/assetmanager-core/wiki) as well. Happy coding!