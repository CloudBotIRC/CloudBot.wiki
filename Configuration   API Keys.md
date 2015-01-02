# Configuration - API Keys

CloudBot uses APIs (or [Application Programming Interfaces](https://en.wikipedia.org/wiki/Application_programming_interface)) to interact with various web services. Some of these APIs require special keys (API keys) to work. This wiki page will guide you through the process of obtaining API keys for all of the services CloudBot supports.

## Table of Contents

* [Bing](#bing)
* [TVDB](#tvdb)

## Instructions

### Bing
Used by: _bing.py_

1. Go to [this page](https://datamarket.azure.com/dataset/bing/search) and click "sign up".
2. Sign in with a Microsoft account and proceed with the signup process.
3. Browse to the [My Account](https://datamarket.azure.com/account) page and find the __Primary Account Key__.
4. Add this key to your bot config in the __api_keys__ section of config.json under the heading __bing_azure__.

### TVDB
Used by: _tvdb.py_

1. Create an account on the [TVDB website](http://thetvdb.com/).
2. Once you have created the account and logged in, go to the [API registration page](http://thetvdb.com/?tab=apiregister).
3. Fill in the form and click __Retrieve API Key__.
4. Your API key will be shown on the page. Add this key to your bot config in the __api_keys__ section of config.json under the heading __tvdb__.