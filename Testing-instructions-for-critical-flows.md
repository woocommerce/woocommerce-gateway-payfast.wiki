## Please follow the below instructions to execute/run cases mentioned in the critical flow.
------

### Plugin Activation Without Errors

Verify that the Payfast Payment Gateway plugin installs and activates successfully without any errors.

**Test Steps:**

1. Navigate to the Woo account or GitHub and download the plugin zip file.
2. Log in to the WordPress Admin Dashboard.
3. Install the plugin.
4. After successful installation, click the "Activate" button to activate the plugin.
5. Observe the activation process for any error messages or issues.
6. Check the "Plugins" page to ensure that the newly installed plugin appears in the list of active plugins.


**Expected Result:** 

The plugin should install and activate without any errors. A success message should be displayed after activation, indicating that the Payfast Payment Gateway plugin is now active.



***


### Can see a message when the core plugin (WooCommerce) is not active

This plugin is an extension of WooCommerce so plugin should check the active status of WooCommerce when activating.
If WooCommerce is not active, it should give Notice in the admin area to activate WooCommerce first.

**Test Steps:**

1. Go to the Plugins section of the WordPress dashboard. 
2. Deactivate WooCommerce if active.
3. Activate the plugin. 
4. Check the header area of the dashboard. 
5. Check the error log file


**Expected Result-** 

A message should appear for the admin to activate the core plugin and there should not be any critical/fatal error in log file. 

***

Test Case: Payfast Gateway Disabled with Non-ZAR Currency

To verify that the Payfast Gateway integration is disabled and displays an appropriate message when the store currency is set to a currency other than South African Rands (ZAR) in the General Settings.

**Test Steps:**

1. Navigate to the General Settings or Currency Settings section.
1. Verify that the store currency is set to a currency other than ZAR (e.g., USD, EUR, GBP, etc.).
1. Attempt to enable the Payfast Gateway integration while the store currency is set to a non-ZAR currency.
1. Observe any error messages or notifications displayed during the enabling process.

**Expected Result:** 

An appropriate error message is displayed, indicating that the Payfast Gateway integration cannot be enabled with the current store currency, and it suggests changing the store currency to South African Rands (ZAR) to enable the Payfast Gateway.

![Screenshot 2023-07-26 at 8 27 59 PM](https://github.com/woocommerce/woocommerce-gateway-payfast/assets/6384299/7e7732b7-2a24-40b3-b51b-293006ee126e)

***


### Payfast Plugin Compatibility with ZAR Store Currency

To verify that the Payfast plugin works correctly when the store currency is set to South African Rands (ZAR).

**Test Steps:**


1. Navigate to the Payment Gateway settings or Plugins section.
2. Locate the Payfast plugin and ensure that it is enabled.

**Expected Result:** 

The Payfast plugin is enabled without any errors.
Verify that all the required Payfast configuration settings are available, including Merchant ID, Merchant Key, etc.

![image](https://github.com/woocommerce/woocommerce-gateway-payfast/assets/6384299/c45db12d-f961-4a9c-b5ac-dc1d03a46473)



***





