## Hasznos információk / Small useful information

| Magyar| English
|:-:|---
|**Kosár tartalom** javasoljuk paraméterként a teljes összeget (végösszeget) megjeleníteni - jelenleg max. két termék adható meg - a megadott paraméter(ek) a fizetési felületen megjelennek! Ennek figyelembevételével kell megadni az értéket.|**Cart content** we recommend to display the total amount (final amount) as a parameter - currently max. two products can be entered - the given parameter(s) will be displayed in the payment interface! The value should be entered taking this into account.
|**Google ID**  a Google Pay Business Console-on belül, a cégprofiljában található: [Google Pay Business Console](https://pay.google.com/business/console/)|**Google ID**  located within Google Pay Business Console. Look at [Google Pay Business Console](https://pay.google.com/business/console/) website.
|**vPOS ID** az új API-ban csak a vPOS ID használatos! M1XXXXXXXX (minden esetben M1+8karakter.|**vPOS ID** Only the vPOS ID is used in the new API! M1XXXXXXXXXXXX (in all cases M1+8 character).
|**Kulcs generálás** kulcs generáláshoz vPOS ID-t és a szerződött technikai email címet kell használni, nem a Merchant ID-t (MID).|**Key generation** To generate a key you must use vPOS ID and the contracted technical email address, not the Merchant ID (MID).
|**ÉLES kulcs generálás** Éles kulcsot csak az éles környezet aktiválása után lehet generálni, részeletek a    [A kulcsgenerálás](https://github.com/khpos/Payment-gateway_HU/wiki/A-kulcs-gener%C3%A1l%C3%A1s) weboldalon.|**Production key generation** Production key can only be generated after activating the live environment Find more detail on  [Key generation](https://github.com/khpos/Payment-gateway_EN/wiki/Generating-a-key) webpage.
|**POS24 belépés** A fejlesztőnek a kereskedő tud hozzáférést adni a POS24 alkalmazáshoz.  [POS24](https://khpos.hu/KH-POS24-alkalmazas) weboldalon.|**POS24 login** Production key can only be generated after activating the live environment Find more detail on  [POS24](https://khpos.hu/KH-POS24-alkalmazas) webpage.
|**Banner** megjelenítendő banner   [K&H PS Banner](https://khpos.hu/sw/static/file/Magyar_webshop_cimke.pdf).|**Banner** banner to be displayed [K&H PS Banner](https://khpos.hu/sw/static/file/Angol_webshop_cimke.pdf).
|**Email sikeres tranzakcióról** 1. Sikeres tranzakció esetében kereskedő alkalmazása jelenítse meg a banki tranzakció sikerességét a webáruházba történő visszatéréskor . 2. Sikeres tranzakció esetében igazoló emailt kell küldeni a vásárló részére az alábbi kötelező elemekkel. - e-mail tartalma (pay_id, összeg (amount), valutanem (ccy), banki engedélyszám (auth code), kereskedő (elfogadó) cégszerű neve, kereskedő (elfogadó), internet címe, áru/szolgáltatás megnevezése)|**Email about successful transaction** 1.In case of a successful transaction, merchant application should display the success of the bank transaction when returning to the webshop. 2.In case of a successful transaction, a confirmation email will be sent to the customer with the following mandatory elements. - email content (pay_id, amount, currency (ccy), bank authorisation number (auth code), company name of merchant (acquirer), merchant (acquirer), internet address of the acquirer, description of goods/services).


### Notification of Change in Refund Processing
Dear Clients,

Due to new rules introduced by the card associations, the way of refunds are processed is changing. Refunds will now be handled as online refunds (“Refunds”).

Going forward, online refunds will be authorised directly by the card issuer—similar to a standard payment—meaning the authorisation happens at the moment the refund request is initiated. Previously, refunds were processed asynchronously as an “advice” message, meaning they could not be rejected by the issuer. The response you received did not reflect the actual outcome of the refund, so you had no real-time visibility into its final status.

Under the new process, card issuers will also be able to notify cardholders through online banking or other tools when the refund request has been accepted. This will reduce the number of refund related enquiries and, in turn, decrease calls to both issuer and merchant call centres—ultimately improving customer satisfaction.

After this project is deployed, we will be able to return the actual refund status to you (the merchant). If a refund is unsuccessful, you will be able to distinguish between a technical error and a merchant related (business) error.

With these changes, customers will immediately know whether their online refund request has been approved or denied.

Please note that customers may submit multiple refund attempts. If a request is denied due to technical reasons (e.g., temporary service unavailability, timeout, network issues), retrying is appropriate.

If, however, the refund is denied for business reasons, additional attempts will not help. We therefore recommend making no more than one additional attempt in the case of a business error. If the second attempt is also denied, the refund must be handled outside the payment gateway.

From the merchant’s perspective, the immediate decision provides clarity on the refund status, removes unnecessary manual steps, and reduces the risk of errors. This improves internal efficiency and speeds up dispute resolution, helping to maintain healthier cash flow.

### How it worked until now
Until now, you used the existing payment/refund method and received an immediate confirmation from the payment gateway (within milliseconds) that the request had been accepted for processing. You could check the refund status via a payment/status request. For the first refund, the status changed from 8 (settled) to 10 (returned) once the refund was processed.

However, after the first refund, no further status change was available, so you could not verify whether additional refunds were actually processed.

### What is changing
When you call the payment/refund method, you will now wait slightly longer for the result since the request is processed by the card issuer.
The gateway response will remain fast, but the final result will typically take 3–7 seconds, and in rare high load cases, up to 32 seconds.
### ### Technical errors
If the HTTP status code is between 500–599 and the resultCode is 900, this indicates a technical error.
In such cases, retrying the refund is appropriate.
The issue may be caused by temporary system unavailability or a connection interruption. We recommend retrying the refund request after a delay (e.g., after 1 hour).
### ### Business errors
If the HTTP status code is between 200–299 and the resultCode is 190, this indicates a business related error.
These are usually issuer rejections, and historically, retries have also been rejected.
Therefore, we recommend making only one additional attempt. If that attempt is also declined, you must resolve the refund outside the payment gateway.

### Can we accept EUR payments? 

Sure. Incoming payments will be settled to your EUR account. Currencies and accounts are defined in the contract. If you need to make any changes to your account or service setup, please contact [saleskhpos@kh.hu](mailto:saleskhpos@kh.hu) or [khpos@kh.hu](mailto:khpos@kh.hu).

### Which currencies are supported? 

The payment gateway currently accepts payments in HUF, EUR, USD.
Currencies and accounts are defined in the contract. If you need to make any changes to your account or service setup, please contact [saleskhpos@kh.hu](mailto:saleskhpos@kh.hu) or [khpos@kh.hu](mailto:khpos@kh.hu).

### How do you ensure security of online payments?

Communication between the customers and the gateway is secured using the standard https connection. The integration interface with merchants requires the use of encryption keys that sign the messages transmitted in both directions. The payment gateway is therefore sure that it communicates with the merchant (and not some middleman attacker) and the merchant can verify the authenticity of the bank's messages. 
The transactions itself support the state of the art 3D Secure technology developed by Visa and Mastercard to authenticate the cardholder. 

### What is 3D-Secure?

3D-Secure is [authentication](Payment-Authentication) technology for card payments that complies with the [PSD2](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32015L2366&from=EN) directive of the European Union.

It is a security technology developed by Visa and Mastercard. All sensitive cardholder data is processed outside the shop and (if supported by the issuer) the customer needs to authenticate the transaction (e.g. using a one-time code sent in a text message to the customer's phone). The technology is also known as Mastercard SecureCode and Verified by Visa.

### How can we manage the transactions? 

All transactions from the payment gateway as well as payment terminals (softpos excluded) is visible in the [K&H POS 24](https://manage.khpos.hu) system (please check your contract if you are searching for the access credentials).

### We shipped only a part of the original order to the customer. How do we refund the money?
Please use the [`payment/refund`](Basic-Methods#payment-refund-operation) API operation to initiate a partial refund. 

### Do I need K&H account to accept online payments? 

No. 

### Do you provide the payment gateway for smartphones and tablets?

Of course. You do not need to change anything on your side, the payment gateway detects the customer's device and adapts automatically. 

### When will you settle the funds to our bank account?

Payments from customers are settled within the next business day. 

### Will I need to change the technical implementation when you roll-out new features in the future?

As the API of the payment gateway evolves, you do not need to immediately upgrade to the new version. However, in the longer term, some services will be closed or some service will be turned to mandatory based on card schemes regulation. You will be informed in advance about the need to upgrade your integration in such cases.  

### How can we import the transaction information to our accounting system? 
Sure. By contracting ask for our txt - or cvs file format, what merchant can download from our K&H POS 24 system. The format description of the file is available on the khpos.hu webpage. 

### Can we pre-authorize the transaction and debit the funds from the customer's account only when we ship the goods?

Yes. You can flag each individual transaction to automatically transfer the money at the end of the day or later. If you choose to transfer the money later, you need to complete the transaction within 7 days using the eAPI from your shop backend.

### The customer complains that she/he can not pay online on your gateway. What could be the issue?

Based on our experience and data, the customers very often use cards which are blocked for internet payments. In such a case, the customer needs to contact her/his issuing bank and activate internet payments.

### Can I accept cards also in my store or pickup location? 

Yes, of course. We will be happy to offer you a payment terminal as an add-on to the payment gateway.