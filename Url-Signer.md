## Pre-packaged url signers

thumbor comes pre-packaged with a HMAC-SHA1 url signer.

### URL signer

The url signer is responsible for signing and validating requests to prevent url tampering.

The configuration key `URL_SIGNER` allows modifying the url signing module thumbor will use to validate requests.


## Creating a url signer

A reference implementation can be found at [HMAC-SHA1 Signer](https://github.com/thumbor/thumbor/blob/master/thumbor/url_signers/base64_hmac_sha1.py)

The required method is `signature` which returns a signature for the given url parameter.

#### Compatibility
Changing the url signer will require implementing support for the signing strategy on the different libraries used to generate urls.