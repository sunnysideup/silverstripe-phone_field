# Silverstripe phone field module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-phone_field.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-phone_field)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-phone_field/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-phone_field/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-phone_field/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-phone_field?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/phone_field/version)](https://packagist.org/packages/sunnysideup/phone_field)
[![License](https://poser.pugx.org/sunnysideup/phone_field/license)](https://packagist.org/packages/sunnysideup/phone_field)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/phone_field/d/monthly)](https://packagist.org/packages/sunnysideup/phone_field)


## TL;DR

Provides a database field for Silverstripe. This turns a local phone number
e.g. `(09) 7894 4332` into a phone number that can be used by the device to call
e.g. `+31978944332`.  You can set a default country code or specify a custom one.

There is also a callto link which is the preferred method for skype.

### Usage

```php
<?php
    class MyClass extends DataObject
    {
        private static $db = [
            'MyPhoneNumber' => 'PhoneField'
        ];

    }
```

in your `app/_config/config.yml` you can add:

```yml
Sunnysideup\PhoneField\Model\Fieldtypes\PhoneField:
  default_country_code: 31
```

in your template files you can now write:

```html
call us: <a href="$MyPhoneNumber.TelLink">$MyPhoneNumber.IntlFormat</a>
<br />

call us on skype: <a href="$MyPhoneNumber.CallToLink">$MyPhoneNumber</a>
<br />

calls us in Germany: <a href="$MyPhoneNumber.TelLink(49)">$MyPhoneNumber</a>
<br />

calls us only from within your country: <a href="$MyPhoneNumber.TelLink(0)">$MyPhoneNumber</a>
<br />
```

Instead of `TelLink` you can also use `CallToLink`.  However, the `TelLink` is recommended.

see: https://stackoverflow.com/questions/1164004/how-to-mark-up-phone-numbers

Also available

#### Outstanding issues (Silverstripe 6 review)

- composer.json: suggest `innoweb/silverstripe-international-phone-number-field` (optional front-end support) not verified as Silverstripe 6 compatible, left in suggest - minor


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/phone_field
```

### Configuration



In the `_config` folder you will find the `phone_field.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `phone_field.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
