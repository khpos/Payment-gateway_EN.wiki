To transition from an integration to a production environment, the merchant must perform the following test scenarios.

⚠️ If you are interested in the way how to test during development within an integration environment, please check out [use of test cards and simulating various transaction scenarios](Test-cards-and-credentials). These cards are not usable in a production environment.

The following tests are performed on the integration environment (`https://api.sandbox.khpos.hu`). These tests differ from the free tests you performed during development only by the use of specific card numbers.

## Communication test - echo (GET)

1. call the [`echo`](Basic-Methods#echo-operation) operation using the `GET` method
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0)

## Communication test - echo (POST)

1. call the [`echo`](Basic-Methods#echo-operation) operation using the `POST` method
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0)

## Successfully authorised payment

1. perform the payment initialization ([`payment/init`](Basic-Methods#payment-init-operation)) and the subsequent redirection to the payment gateway ([`payment/process`](Basic-Methods#payment-process-operation))
1. use the test card # 4000007000010006, any valid expiry and CVC 100. Submit the payment. This will result in a successful payment authentication and authorization and redirect back to the e-shop. Check that you returned to the shop on the desired page. 
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0),`paymentStatus` (4 or 7 depending on `closePayment` settings for the transaction)

## Payment cancelled by the customer

1. perform the payment initialization ([`payment/init`](Basic-Methods#payment-init-operation)) and the subsequent redirection to the payment gateway ([`payment/process`](Basic-Methods#payment-process-operation))
1. click the"Cancel payment and return to the shop" button 
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0), `paymentStatus` (3)

## Expired payment (timeout)

1. perform the payment initialization ([`payment/init`](Basic-Methods#payment-init-operation)) and the subsequent redirection to the payment gateway ([`payment/process`](Basic-Methods#payment-process-operation))
1. do NOT enter any card details, do NOT submit the payment and wait for 30 minutes for the automatic redirect back to the e-shop. You can alternatively close the window and call [`payment/status`](Basic-Methods#payment-status-operation) after 30 or more minutes)
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (130), `paymentStatus` (6)

## Payment reversal 

1. perform the payment initialization ([`payment/init`](Basic-Methods#payment-init-operation)) and the subsequent redirection to the payment gateway ([`payment/process`](Basic-Methods#payment-process-operation))
1. use the test card # 4000007000010006, any valid expiry and CVC 100, submit the payment which will be authorized and you will be redirected to the shop
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0), `paymentStatus` (4 or 7 depending on `closePayment` settings for the transaction)
1. perform [`payment/reverse`](Basic-Methods#payment-reverse-operation) operation for the particular transaction you just did
1. check the response code (200 OK)
1. check the signature of the response (using the key for the integration environment)
1. in the returned JSON response - check `resultCode` (0), `paymentStatus` (5)

## Execution of all test cases and ask for review

As soon as you are done with all the scenarios, please confirm the completion in email to pos support [vpos_khpos@kh.hu](mailto:vpos_khpos@kh.hu). K&H Payment services support will check your test integration as well.  

## Activation of the production payment gateway

After checking the successful completion of the tests, we will inform you about the activation of the production environment. From now on, you can make actual payments and collect money from customers.  Don't forget to perform the following steps: 

- reconfigure URL to the payment gateway API from the integration environment (`https://api.sandbox.khpos.hu`) to the production payment gateway (`https://api.khpos.hu`). 
- check that the merchant's private key (used for request signing) is configured on the production environment 
- check that the payment gateway's [public key](https://github.com/khpos/Payment-gateway_EN/tree/main/keys) (used for response signature verification) is configured on the production environment 
- in case of applepay@shop is used by merchant the Apple Pay production configuration has to be used (i.e. merchantID, Apple Pay processing certificate etc., see description of [Apple Pay](https://github.com/khpos/Payment-gateway_EN/wiki/Apple-Pay) payment method) 
- in case of googlepay@shop is used by merchant the Google Pay production configuration has to be used (see description of [Google Pay](https://github.com/khpos/Payment-gateway_EN/wiki/Google-Pay) payment method) 

## Production test

We also recommend performing a production test before making payments available to clients. You can use any working credit card you normally use. You can, of course, return this test transaction afterwards.