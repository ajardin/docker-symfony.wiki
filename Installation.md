### Add the package to development requirements

This Docker environment is available as a Composer package, and thus, can be retrieved like a PHP dependency. And thanks to Symfony Flex and the [repository recipe](https://github.com/symfony/recipes-contrib/tree/master/ajardin/docker-symfony/0.1), the installation process is almost fully automated.

```
$ composer config extra.symfony.allow-contrib true
$ composer require --dev ajardin/docker-symfony
```

You have now a `docker` directory inside your project! 

Several ways to customize the environment are displayed once the installation is completed. You can find more details about them on the dedicated page.  
It will help you to configure the environment to suit your needs.