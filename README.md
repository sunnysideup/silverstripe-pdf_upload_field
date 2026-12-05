# Silverstripe pdf upload field module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-pdf_upload_field.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-pdf_upload_field)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-pdf_upload_field/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-pdf_upload_field/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-pdf_upload_field/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-pdf_upload_field?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/pdf_upload_field/version)](https://packagist.org/packages/sunnysideup/pdf_upload_field)
[![License](https://poser.pugx.org/sunnysideup/pdf_upload_field/license)](https://packagist.org/packages/sunnysideup/pdf_upload_field)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/pdf_upload_field/d/monthly)](https://packagist.org/packages/sunnysideup/pdf_upload_field)


## TL;DR

Usage is as follows:

```php
<?php
    PDFUploadField::create("MyFile", "Upload a PDF");
```

### Options

You can set the PDF folder as the fourth parameter, like this:

```php
<?php
    PDFUploadField::create("MyFile", "Upload a PDF", null, "my-folder");
```
Or you can set it in the yml configs:

```yml
PDFUploadField:
  pdf_folder_name: 'pdf-folder-number-two'
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/pdf_upload_field
```

### Configuration



In the `_config` folder you will find the `pdf_upload_field.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `pdf_upload_field.yml.example` files into your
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
