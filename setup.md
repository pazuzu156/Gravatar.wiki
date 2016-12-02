// [Home](https://github.com/pazuzu156/Gravatar/wiki) > Setup

# Setup & Configuration

## Setup
Setting up the library is easy (if you use Composer) Even then, it's still simple.

### Setup (Composer)
Using composer, install the library

```shell
$ composer require pazuzu156/gravatar ~1.0
```

Be sure to include Composer's autoloader!

Now you can use the Gravatar library

```php
use Pazuzu156\Gravatar\Gravatar;

$g = new Gravatar;
$prof = $g->profile()->get('email@domain.com');
$avat = $g->avatar()->img('email@domain.com');
```

### Setup (Manual)
Setting up the library manually is about as much work as Composer. Download the library and place it anywhere in your project. Then, be sure to include the built in autoloader

```php
require_once __DIR__.'/path/to/library/src/Pazuzu156/Gravatar/autoload.php'
```

Once it's included, you can now use the library

```php
use Pazuzu156\Gravatar\Gravatar;

$g = new Gravatar;
$prof = $g->profile()->get('email@domain.com');
$avat = $g->avatar()->img('email@domain.com');
```

### Laravel
To use the library with Laravel, you need to install with Composer using the composer command above, and then include the Laravel facade and service provider in `config/app.php`

```php
...
'providers' => [
    Pazuzu156\Gravatar\Scara\GravatarServiceProvider::class,
],
...
'aliases' => [
    'Gravatar' => Pazuzu156\Gravatar\Scara\GravatarFacade::class,
],
...
```

### Scara
To use the library with Scara, you need to install with Composer using the composer command above, and then include the Scara facade and service provider in `config/app.php`

```php
...
'services' => [
    'Pazuzu156\Gravatar\Scara\GravatarServiceProvider',
],
...
'aliases' => [
    'Gravatar' => 'Pazuzu156\Gravatar\Scara\GravatarFacade',
],
...
```

## Configuration
The library comes with a configuration file which just returns an array. You can either use your own configuration code to load in the file, or you can just use it as an array. Scara and Laravel both can use the configuration using their own config classes

### Laravel
In Laravel, you need to run the publish command, then you can use the config script

Publish:

```shell
$ php artisan vendor:publish
```

Use:

```php
$defaultSize = config('gravatar.default.size');
```

### Scara
Like Laravel, Scara requires the same setup flow for configuration

Publish:

```shell
$ php cli config:publish pazuzu156/gravatar
```

Use:

```php
$defaultSize = config_from('gravatar')->get('default.size');
```

