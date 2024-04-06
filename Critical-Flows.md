#### The Critical Flows are documented using the Storefront theme. However, if the flow pertains to Blocks, such as the Block Checkout or Block Cart page, please switch to the Twenty-Twenty Four theme for testing or executing these flows.

-------

User Type | Flow Area | Flow Name | Testing instructions | E2E Test Status
-- | -- | -- | -- | -- 
Merchant | Configuration| Plugin Activation Without Errors | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#plugin-activation-without-errors) | ✅ 
Merchant |Configuration | Verify dependent plugin 'Require' functionality when the core plugin 'WooCommerce' is not active | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-dependent-plugin-require-functionality-when-the-core-plugin-woocommerce-is-not-active) | n/a
Merchant |Configuration |Payfast Gateway Disabled with Non-ZAR Currency | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#payfast-gateway-disabled-with-non-zar-currency) | ✅
Merchant |Configuration | Payfast Plugin Compatibility with ZAR Store Currency | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#payfast-plugin-compatibility-with-zar-store-currency) | ✅
Merchant | Functional | Enable Payfast Option | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#enable-payfast-option) | ✅
Merchant |Functional | Title and Description Display | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#title-and-description-display) | ✅
Merchant | Setup | Verify Merchant ID, Merchant Key, and Passphrase | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-merchant-id-merchant-key-and-passphrase) | ✅
Merchant | Setup | Verify Debug Email Configuration | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-debug-email-configuration) | ✅ 
Merchant |Setup | Verify Debug Email Configuration | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-debug-email-configuration) | ✅
Merchant |Setup | Verify Enable Logging Functionality | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-enable-logging-functionality) | ✅ 
Merchant |Setup | Verify Logging when "Enable Logging" is Not Checked | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-logging-when-enable-logging-is-not-checked) | - 
Shopper |Checkout | Verify Payfast Payment Option Availability | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-payfast-payment-option-availability) | ✅
Shopper |Checkout | Verify Payfast Option Visibility | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-payfast-option-visibility) | ✅
Shopper | Checkout | Verify Payfast Payment Process | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-payfast-payment-process) | ✅
Shopper/Marchant | My Account/Orders | Verify Payfast Payment Confirmation | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-payfast-payment-confirmation) | ✅
Merchant | Functional |Verify Payfast Payment Failure Handling | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-payfast-payment-failure-handling) | ✅ 
Merchant | Functional | Verify ITN for Successful Payment | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#verify-itn-for-successful-payment) | **Skipped:** As we are simulating ITN in E2E tests
Shopper | Functional | Test Payfast Payment Method on Block-Based Checkout | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#test-payfast-payment-method-on-block-based-checkout) | ✅
Shopper | Functional | Test Subscription Product with PayFast Payment Gateway  | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#test-subscription-product-with-payfast-payment-gateway) | ✅  
Shopper |Functional | Renew Subscription via PayFast | [Refer](https://github.com/woocommerce/woocommerce-gateway-payfast/wiki/Testing-instructions-for-critical-flows#renew-subscription-via-payfast) |✅
  

