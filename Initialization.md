Create a your project folder

```
cd /var/www
mkdir myProject
cd myProject
```

Now create a composer.json file or use the compser init command then add in 

```
"require": {
    "v-cult/phalcon": "dev-master",
    "google/apiclient": "1.1.7"
}
```

Then install the dependencies

```
composer install
```

Now create a symlink to the application file to use it as phalcon command

```
ln -s vendor/v-cult/phalcon/application.php ./phalcon
```

Then you can initialize your project with the first app [generate:project](Generate-Project)

```
./phalcon generate:project
```

Now you need to configure your application config.php file to set up google api and mysql.
When its done you can generate the models corresponding to your database or import those provided by the library [models:generate](Models-Generate)

```
./phalcon models:generate
```

You can now access to the application, authentificate with google plus and access to the [SCRUD](SCRUD), index and make your own application.