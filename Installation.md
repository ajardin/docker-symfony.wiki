## Requirements

1. **Docker** and **Docker Compose** must be installed before going further.
2. A **Symfony project** must already exist, and **Composer** must be available.

## Add the package to development dependencies

This Docker environment is available as a Composer package, and thus, can be retrieved like a PHP dependency. And thanks to Symfony Flex and the [repository recipe](https://github.com/symfony/recipes-contrib/tree/master/ajardin/docker-symfony/0.2), the installation process is almost fully automated.

```
$ composer config extra.symfony.allow-contrib true
$ composer require --dev ajardin/docker-symfony
```

🚀 **That's all!** ✨  

Now you have a `docker` directory inside your project.