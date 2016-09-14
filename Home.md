# Overview

The cfboom-util module provides core utilities used with cfboom

## Installation Instructions

Just drop into your **modules** folder or use CommandBox to install

`box install cfboom-util`

## Settings
There are no settings for this module


## ApiDocs

Check out the API Docs for all the possible functions.


## DateUtils

Wirebox mapping `DateUtils@cfboomUtil`

```
var DateUtils = getInstance( "DateUtils@cfboomUtil" );
var myDate = DateUtils.parseIso8601Date( "2016-09-14T17:01:34.000Z" );
var myIsoDateString = DateUtils.formatIso8601Date( myDate );
```
