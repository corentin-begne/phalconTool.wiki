This tool can be used to manage any [Phalcon](https://phalconphp.com/fr/) project with one or more application using Mysql and Apache.  
It provide a complete Client/Server structure to help to make applications easier and manage data from SCRUD.

### Environnement
The server libraries are manage by [composer](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx) and the client by [bower](https://bower.io/).

## Composer

```
{
    "require": {
        "v-cult/phalcon": "dev-master",
        "google/apiclient": "1.1.7"
    }
}
```

[API doc](http://corentin-begne.github.io/phalconTool/docs/)
[Google library](https://github.com/google/google-api-php-client/tree/1.1.7) only used for authentification

## Bower

```
"dependencies": {
    "cb-models": "*"
}
```

This library include some [helpers](http://corentin-begne.github.io/jsHelpers/docs/) and [models](http://corentin-begne.github.io/jsModels/docs/), [jquery](https://jquery.com/) and [require](http://requirejs.org/).

### Features : 
* [CLI commands](Commands)
* [SCRUD](SCRUD)
* [Rest API](API)
* [User management](User-Social-and-Permissions)
* [Websocket](Websocket)
* [Library engine](Library-Engine)
* [Translations](Message)
* [Release system](Release)