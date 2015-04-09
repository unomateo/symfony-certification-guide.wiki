## Questions

1. How do you define the environment?
in the root file (app.php, app_dev.php) you pass the environment to the AppKernel class.

the configuration loader will then use the environment to load the proper config file

`$loader->load(__DIR__.'/config/config_'.$this->getEnvironment().'.yml');`

2. Can you set debugging in the production environment?
Yes, the AppKernel constructor takes 2 arguments. The first is the environment and the second is the debug variable (true or false).

3. how do you define the environment from command line?

`php app/console command_name --env=test --no-debug`