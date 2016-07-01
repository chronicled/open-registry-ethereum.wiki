# From Raw Public Key to Identity in the Open Registry. secp256r1

Let's introduce example which we'll pass through the process.

## Roots
You already have a public key that you derived from previously generated private key.
In the beginning you have 32 bytes hex representations of the coordinates X and Y.

For example:

`X = 0x7462163f89fc02b989e564cf7a2ce39a806273ee4042201fb5544cc794c48975`

`Y = 0xd53acb27ef5da1cba6ff90e3611637e55a14ce6a9ec25063cd0de943f1dd3b04`

## Representation
To represent the key in a uniform octet string, mark first octet with `0x04` for uncompressed public key and compressed key with either `0x02` for even Y or `0x03` for odd Y.
More details in https://www.ietf.org/rfc/rfc5480.txt

Our public key in uncompressed representation:

`047462163f89fc02b989e564cf7a2ce39a806273ee4042201fb5544cc794c48975d53acb27ef5da1cba6ff90e3611637e55a14ce6a9ec25063cd0de943f1dd3b04`

## Identity
Before one can register public in the Open Registry, identity URN must be formed.

For elliptic curve public key we use URN schema:

`ec:pbk:secp256r1`

More on that here https://github.com/chronicled/open-registry-ethereum/wiki

Now we just need to append our public key:

`pbk:ec:secp256r1: 047462163f89fc02b989e564cf7a2ce39a806273ee4042201fb5544cc794c48975d53acb27ef5da1cba6ff90e3611637e55a14ce6a9ec25063cd0de943f1dd3b04`

# SDK takes it from here

## Recognizing Public Key

By matching URN schema to `pbk:ec:secp256r1`

## Parsing Public Key

If first octet is `04` then we must compress the key to optimize amount of data we're storing.
If first octet is `02` or `03` then the key is already compressed and we go to the next step.
Otherwise reject.

### Compressing Public Key

There's library provided to compress/decompress public keys at https://github.com/chronicled/open-registry-utils

Just use `ec.compress(<PublicKey>);`

Output for our example:

`027462163f89fc02b989e564cf7a2ce39a806273ee4042201fb5544cc794c48975`

## Encode with Base64

Last step before identity can go into Open Registry is encoding compressed public key hex into base64 format.

Conversion: 
Ruby

`[['027462163f89fc02b989e564cf7a2ce39a806273ee4042201fb5544cc794c48975'].pack('H*')].pack('m0')`

JS:

`new Buffer('027462163f89fc02b989e564cf7a2ce39a806273ee4042201fb5544cc794c48975', 'hex').toString('base64')`

Result of encoding:

`AnRiFj+J/AK5ieVkz3os45qAYnPuQEIgH7VUTMeUxIl1`

And now we only need to pack it back into URN we had:

`pbk:ec:secp256r1:AnRiFj+J/AK5ieVkz3os45qAYnPuQEIgH7VUTMeUxIl1`