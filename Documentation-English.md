# Deutsche Post Direkt Datafactory Autocomplete for Magento® 2

The module *Datafactory Autocomplete* provides automated completion of billing and shipping addresses in Germany for customers in the shop frontend.

This document covers the **installation, configuration, and usage** of the module.

## Table of Contents

[[_TOC_]]

## Requirements

The following requirements must be met before installing the extension.

### Magento® 2

The following Magento® 2 versions are supported:

* Open Source 2.3.0 or newer
* Commerce 2.3.0 or newer

### PHP

These PHP versions are supported:

* PHP 7.1 or newer

Further information can also be found in these files inside the extension package / repository:

* `README.md`
* `composer.json`

If in doubt: the version information in the file *composer.json* supersedes any other information.

### Browser support

The extension supports common browsers in their latest versions. It might also work in older browser versions. However, this is not guaranteed.

The functionality in the shop frontend has been tested in the following desktop browsers:

* Chrome 69
* Firefox 62
* Edge 42
* Safari 11
* Opera 56

## Hints for Using the Module

### Login Credentials

The module communicates with the service *Datafactory Autocomplete* by Deutsche Post Direkt. To use this service, login credentials are required. You must obtain valid credentials from Deutsche Post Direkt.

A new account can be registered via https://www.deutschepost.de/en/d/deutsche-post-direkt/addressfactory.html

### Supported Countries

Address autocompletion is only available for addresses in Germany.

We recommend setting the shop's default country to Germany so the address autocompletion is active by default.

If another country is chosen, then no autocomplete suggestions will be shown.

### Data Protection / GDPR

To facilitate address autocompletion, the customer's personal data (street, ZIP code, and city) are transmitted to Deutsche Post Direkt. According to the GDPR, the merchant needs the agreement from the customer to pass this data on to Deutsch Post Direkt, e.g. via the shop's terms and conditions.

No additional information or metadata are stored in Magento® 2.

## Installation and Configuration

### Installation

Install the module according to the instructions from the file *README.md* which you can find in the module package. It is very important to follow all steps exactly as shown there. Do not skip any steps.

No database tables or fields are modified during installation.

### Module Configuration

The configuration in the Magento® 2 admin panel can be found here:

```
Stores → Configuration → Customers → Deutsche Post Direkt
```

In this configuration section, the following settings can be made:

* *API User*: Enter the user name which you received from Deutsche Post Direkt, see [Login Credentials](#login-credentials).
* *API Password*: Enter the password for the above user.
* *Enable Address Autocompletion*: Select if the module should be active.
* *Enable Show house number hint*: Select if the house number hint should be active.
* *House number hint text*: Enter the text which will be shown as infobox on the street address field on address suggestion selection.

The module does not have a sandbox mode. You need valid [login credentials](#login-credentials) to use this module.

## Module Usage

### Address Inputs During Checkout

In the checkout, address autocompletion is available for *billing* and *shipping* addresses.

![Screenshot_2020-02-28_at_09.40.07](uploads/c0fb9a614ce9d572548d365955324e20/Screenshot_2020-02-28_at_09.40.07.png)

The following input fields are processed by the Datafactory Autocomplete module:

* Street 1
* Postal code (ZIP)
* City

As soon as sufficient data has been entered into one of the above fields, suggestions will be displayed from which the customer can choose. The other fields will then be filled in automatically (as far as possible).

The country has be set to Germany before entering data into the above fields. Otherwise, no autocompletion will happen. See also the notes about [supported countries](#supported-countries).

### Address Input in the Customer Account Section

When editing *billing* or *shipping* addresses in the customer account section in the shop fronted, address autocompletion is available as well. The same conditions apply as for [address inputs during checkout](#address-inputs-during-checkout).

### Address Input in the Admin Panel

Address autocompletion is not available in the admin panel.

## Troubleshooting

### No Address Suggestions

If no address suggestions appear, check the following things:

* Is the module enabled?
* Is the address country set to Germany?
* Are there problems with the login data? This can be checked in the browser console and in the error log.

## Uninstalling the Module

To uninstall the module, follow the steps described in the file *README.md* from the module package.

## Technical Support

In case of questions or problems, please have a look at the Support Portal (FAQ) first:

[postdirekt.support.netresearch.de](http://postdirekt.support.netresearch.de/)

If the problem cannot be resolved, you can contact the support team via the Support Portal or by sending an email to <postdirekt.support@netresearch.de>.
