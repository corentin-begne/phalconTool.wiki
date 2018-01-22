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