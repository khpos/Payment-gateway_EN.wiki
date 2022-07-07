The security and trustworthiness of the communication between the merchant and the gateway is guaranteed by the signing of the calls (and responses) using the keys. The description of the process for obtaining the required keys can be found on the page [Integration and API security](Integration-and-API-security). 

[Signing requests by the merchant](Request-Signing-and-Response-Signature-Validation#request-signing) is mandatory, [verification of the signatures](Request-Signing-and-Response-Signature-Validation#response-verification) of the payment gateway responses is recommended. 

Compilation of the signature calls <a name="request-signing">&nbsp;</a>
---
From the data sent to the server, `TEXT_TO_SIGN` is compiled by ordering the individual data items in the same order in which these are listed in the specification. The "`|`" delimiter is used to separate individual items. All parameters sent in the request are included in the list. If any of the optional parameters is not added, it will not appear in the resulting compiled chain. 

If the message item is a nested data object, it is transmitted through the items of that object. In the case of a list (e.g. items in payment initialisation), items are inserted into the resulting string in the same order as these appear in the message. 

Numbers are represented in ASCII form, characters are written in their binary representation (entities `\uXXXX` are not allowed).

The merchant's private key is subsequently used for the signature calculation itself:
```
signature = BASE64_ENCODE(RSA_SIGN(TEXT_TO_SIGN))
```