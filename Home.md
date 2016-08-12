# URN Specification
> Draft

In the Open Registry, all Things have identities. We have adopted a Uniform Resource Name (URN) format for encoding and storing these identities, ranging from cryptographic public keys to BLE & NFC device IDs. The URN format is easily readable and allows for the support of a wide variety of identities. It complies with current standards for representing products, books, electronics, and standardized algorithms and protocols. This extensibility is essential for building a universal and open platform for the Internet of Things.

## Format
Each identity will be split by `:` into multiple sections, denoting more specific information about the identity after each subsequent colon. The last section denotes the actual identity of the Thing.
```
<Category>[:<Subcategory>[:<sub-Subcategory> … ]]:<ID>
```
All categories are case-insensitive, whereas the `ID` is case-sensitive to allow for BASE64 encoding support.

## Construction

`pbk` -- public key
`pbk:ec` -- elliptic curve public key
`pbk:rsa` -- rsa public key
`pbk:ec:secp256r1` -- Elliptic curve using random parameters
`pbk:ec:secp256r1:0260fed4ba255a9d31c961eb74c6356d68c049b8923b61fa6ce669622e60f29fb6` -- Full ECC URN

## Elliptic Curve Public Key
We will be using compressed elliptic curve cryptographic public keys. A compressed ECC public key uses only the `x` coordinate and the polarity or sign (+/-) of the `y` coordinate to recover the uncompressed public key. Additionally, if we are only interested in reading the public key from a device and verifying a cryptographic signature, we can store only the `x` coordinate in the Open Registry, asserting that this public key coordinate matches the one received from interacting with the device. If the Open Registry contains the same `x` coordinate as is returned by the device, then we need not worry about the polarity of the ECC public key coordinate - the Thing is authentic.

We have decided to store the polarity as well in order to verify the signature without reading the public key directly from the device. This complies with how compressed ECC public keys are viewed today and will allow better compatability in the future.

### Polarity
Polarity in public key modulus is represented as even or odd. The polarity is appended to the beginning of the `x` coordinate that will be stored in the Open Registry.
```
even --> 0x02
odd  --> 0x03
```
As is used in Bitcoin's public key compression. The byte is used here since padding will always be applied to the identity. In BASE64, it will be the same length as if it was only a bit.

## RSA Public Key
The format of an RSA public key in URN format is as follows:
`pbk:rsa:<key size in bits>:<public key of defined size><exponent used>`

A sample RSA public key in URN format with `2048` bit key and `0x010001` will be the following:
`pbk:rsa:2048:cb47e6aada931986bb6bbf02c8618437c072cefa4e19c1ee6cb189b95a49e3ce94fb4de129c30ab7e683f827c98eb05e844af24f809ed5f217e93c14d58f64b98fc9136d3c2b56a672853a8f52c7ac7acd201b09d0f578f32f377f954905e18fa360448901d0ac538cd1102dc0821cd13a843e370471c00e95daf4bba001186c5b2220e15f2f4777aa9b0a823186c34d82fd557e245b4d5816f48bdc09dd34806982609b63012dd13fe603f23730940e68463b1b68f24ee77907925d286d55ec22bad53119f8354388e051854ef436589538f1efbf104af477dc3ca2cf29974fcf432639b8716c38c717d44c8f0c90d59f02f2ab0aef8b59c2feb460e2cbfb57010001`


## Examples
Elliptic Curve Public Key

`pbk:ec:secp256r1:0260fed4ba255a9d31c961eb74c6356d68c049b8923b61fa6ce669622e60f29fb6`

BLE

`ble:1.0:0A153C993D9C`

NFC

`nfc:1.0:04062782DF4980`

Serial number

`sn:C02EK02HG8DL`

RSA public key

`pbk:rsa:2048:cb47e6aada931986bb6bbf02c8618437c072cefa4e19c1ee6cb189b95a49e3ce94fb4de129c30ab7e683f827c98eb05e844af24f809ed5f217e93c14d58f64b98fc9136d3c2b56a672853a8f52c7ac7acd201b09d0f578f32f377f954905e18fa360448901d0ac538cd1102dc0821cd13a843e370471c00e95daf4bba001186c5b2220e15f2f4777aa9b0a823186c34d82fd557e245b4d5816f48bdc09dd34806982609b63012dd13fe603f23730940e68463b1b68f24ee77907925d286d55ec22bad53119f8354388e051854ef436589538f1efbf104af477dc3ca2cf29974fcf432639b8716c38c717d44c8f0c90d59f02f2ab0aef8b59c2feb460e2cbfb57010001`

IDs itself which are in hex/binary form should be converted into base64 to save space.



# URN format
> Draft

Multiple sections (between “:”) can be used to point out which type of id is used. Number of sections is variable, though there should be at least one.

### Format 

`<Category>[:<Subcategory>[:<sub-Subcategory> … ]]:<ID>`

All categories are case-insensitive. But `<ID>` is **case-sensitive**, mostly because of Base64 encoding support.


### Examples
Elliptic Curve Public Key

`pbk:ec:secp256r1:0260fed4ba255a9d31c961eb74c6356d68c049b8923b61fa6ce669622e60f29fb6`

BLE 

`ble:1.0:0A153C993D9C`

NFC

`nfc:1.0:04062782DF4980`

Serial number

`sn:C02EK02HG8DL`

RSA public key

`pbk:rsa:2048:cb47e6aada931986bb6bbf02c8618437c072cefa4e19c1ee6cb189b95a49e3ce94fb4de129c30ab7e683f827c98eb05e844af24f809ed5f217e93c14d58f64b98fc9136d3c2b56a672853a8f52c7ac7acd201b09d0f578f32f377f954905e18fa360448901d0ac538cd1102dc0821cd13a843e370471c00e95daf4bba001186c5b2220e15f2f4777aa9b0a823186c34d82fd557e245b4d5816f48bdc09dd34806982609b63012dd13fe603f23730940e68463b1b68f24ee77907925d286d55ec22bad53119f8354388e051854ef436589538f1efbf104af477dc3ca2cf29974fcf432639b8716c38c717d44c8f0c90d59f02f2ab0aef8b59c2feb460e2cbfb57010001`


IDs itself which are in hex/binary form should be converted into base64 to save space.


## Elliptic Curve Public Key
We’ll be using compressed public key, which means we’ll store only X coordinate + polarity (+ / –). Also we could store only X if we will not need to store whole public key. For example if we read public key from device and verify signature for it, then we just can compare device’s Xd and Xr stored in Registry. If they’re equal then it’s authentic. Though we will store polarity anyway for ability to verify signature without reading pubkey from device and also for the future compatibility.
Format:
`<Polarity>:<Xcoordinate>`

### Polarities
Polarity in pubkey modulus is represented as even or odd.

`even` —> `0x02`

`odd` —> `0x03`

As it's used for Bitcoin's public key compression. 

Though it’s a bit of actual information we’ll gonna use whole byte because it will anyway be padded with 0s. In base64 it will be the same length.

### URN format is following:
`pbk` — public key

`ec` — elliptic curve  (there can be different one as RSA, which is based on math factorization problem)

`secp256k1` (nistp256) — particular elliptic curve (and it’s parameters) used, this one is NIST P-256. For example in Bitcoin curve is named secp256k1 which means SEC (Standards for Efficient Cryptography), P-256, k1 (Koblitz curve). So I’ve used same format for ours as well. There’s also equivalent for this curve in SEC which is secp256r1, it is also called prime256v1 by ANSI X9.62. Because SEC standard list is most complete one, it’s reasonable to use it’s name.


So public key `'60fed4ba255a9d31c961eb74c6356d68c049b8923b61fa6ce669622e60f29fb6'` will be saved as 

`’pbk:ec:secp256r1:’ + ’02’ + '60fed4ba255a9d31c961eb74c6356d68c049b8923b61fa6ce669622e60f29fb6’`

## RSA public key

Format: 

`pbk:rsa:<key size in bits>:<public key of defined size><exponent used>`

### Example

`pbk:rsa:2048:cb47e6aada931986bb6bbf02c8618437c072cefa4e19c1ee6cb189b95a49e3ce94fb4de129c30ab7e683f827c98eb05e844af24f809ed5f217e93c14d58f64b98fc9136d3c2b56a672853a8f52c7ac7acd201b09d0f578f32f377f954905e18fa360448901d0ac538cd1102dc0821cd13a843e370471c00e95daf4bba001186c5b2220e15f2f4777aa9b0a823186c34d82fd557e245b4d5816f48bdc09dd34806982609b63012dd13fe603f23730940e68463b1b68f24ee77907925d286d55ec22bad53119f8354388e051854ef436589538f1efbf104af477dc3ca2cf29974fcf432639b8716c38c717d44c8f0c90d59f02f2ab0aef8b59c2feb460e2cbfb57010001`


#### Explanation

Size in bits:

`2048`

Key (modulus):

`cb47e6aada931986bb6bbf02c8618437c072cefa4e19c1ee6cb189b95a49e3ce94fb4de129c30ab7e683f827c98eb05e844af24f809ed5f217e93c14d58f64b98fc9136d3c2b56a672853a8f52c7ac7acd201b09d0f578f32f377f954905e18fa360448901d0ac538cd1102dc0821cd13a843e370471c00e95daf4bba001186c5b2220e15f2f4777aa9b0a823186c34d82fd557e245b4d5816f48bdc09dd34806982609b63012dd13fe603f23730940e68463b1b68f24ee77907925d286d55ec22bad53119f8354388e051854ef436589538f1efbf104af477dc3ca2cf29974fcf432639b8716c38c717d44c8f0c90d59f02f2ab0aef8b59c2feb460e2cbfb57`

Key (exponent):

`010001`


Note: exponent may be omitted, in this case exponent `0x010001` should be used as default.

### [OUTDATED] BASE64 version for the same URNs 

Elliptic Curve Public Key

`pbk:ec:secp256r1:AWD+1LolWp0xyWHrdMY1bWjASbiSO2H6bOZpYi5g8p+2`

BLE

`ble:1.0:ChU8mT2c`

NFC

`nfc:1.0:BAYngt9JgA==`

Serial number

`sn:C02EK02HG8DL`

RSA Public Key

`pbk:rsa:2048:jDPRuvuyCoDw+VrIy58GDTm1dEeQqn2WzSl3OYJXsqwTlq67YhgsXG+KhSfmKvJ+iFMYfh15YvDvAwEpvDNOhHG0NSxZTItBODX4gneQOKVvRMmk0Yn44HAgh+4EpQoehPUkQ8SMMXa+O+F1Cb8UJHfl7ur0pB3Yfptspc6mI0LcDgiuWrcBpAFr1yMROgzTzwvltHLyM1WYG+UZHGyEQpzEu0Jw0Yu5I8o3OglQ10uDVFv0DZKDs6LL4Bc+4iTBVdhhXeOMtYy14j8wt+30vizNejAYSqcA/8vx8x6p7xlhuJvFi8bUdJCZ+gpVA/1uXL3UI1cAK+KFZGY7MF/W2w==`

There’s the standard PKCS #1 for RSA public keys but the only things that defines RSA pubkey is the exponent integer and modulus size n, where pubkey itself is the exponent and 2048 is the modulus size. So we’ll only use those two parameters.


Conversion:
Ruby

`[[‘0260FED4BA255A9D31C961EB74C6356D68C049B8923B61FA6CE669622E60F29FB6'].pack('H*')].pack('m0’)`

JS:

`new Buffer('0260fed4ba255a9d31c961eb74c6356d68c049b8923b61fa6ce669622e60f29fb6', 'hex').toString('base64’)`






### Resources used:

https://www.ietf.org/rfc/rfc4492.txt