http://symfony.com/doc/2.3/cookbook/bundles/best_practices.html
http://symfony.com/doc/2.3/quick_tour/the_architecture.html#understanding-the-bundle-system

## Questions

1. How do you clear the app cache in production?

`php app/console cache:clear --env=prod`

2. Do you have to clear the cache in development?
No, you only have to manually clear the cache in production environment

3. Where does Symfony store the app cache?
In the app/cache/ directory.

4. Where are the bundles registered?
app/AppKernel.php - AppKernel class - registerBundles function

5. What file is used to configure the bundles?
app/config/config.yml

6. What is a logical file name?
Symfony allows the developer to extend and overwrite bundles. The logical filename is @BUNDLENAME/path/to/file. Symfony will resolve @BUNDLENAME to the real path to the bundle. Example: @UserBundle/Controller/DefaultController.php => src/UserBundle/Controller/DefaultController.php

7. What is the logical file name for controllers
Very similar to normal logical file names, but do not use the @ symbol. You can extend and override controller actions. 
BUNDLENAME:CONTROLLER:ACTION
Example: UserBundle:Default:index

8. How do you find command usage for the console
you can append --help to any command.

`php app/console router:debug --help`

9. how do you discover available console commands?

`php app/console`

10. where are core Symfony files stored along with other 3rd party code?
In general, vendor are the dependencies of your project (aka third party libraries). It's the same meaning in Symfony2. **Do not edit files in vendor - composer manages all vendor packages** 