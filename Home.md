# URN format
> Draft

Multiple sections (between “:”) can be used to point out which type of id is used. Number of sections is variable, though there should be at least one.

### Format 

`<Category>[:<Subcategory>[:<sub-Subcategory> … ]]:<ID>`

All categories are case-insensitive. But `<ID>` is **case-sensitive**, mostly because of Base64 encoding support.


### Unencoded examples (see Base64 below)
Elliptic Curve Public Key

`pbk:ec:secp256r1:0260fed4ba255a9d31c961eb74c6356d68c049b8923b61fa6ce669622e60f29fb6`

BLE 

`ble:1.0:0A153C993D9C`

NFC

`nfs:1.0:04062782DF4980`

Serial number

`sn:C02EK02HG8DL`

RSA public key

`pbk:rsa:2048:8c33d1bafbb20a80f0f95ac8cb9f060d39b5744790aa7d96cd2977398257b2ac1396aebb62182c5c6f8a8527e62af27e8853187e1d7962f0ef030129bc334e8471b4352c594c8b413835f882779038a56f44c9a4d189f8e0702087ee04a50a1e84f52443c48c3176be3be17509bf142477e5eeeaf4a41dd87e9b6ca5cea62342dc0e08ae5ab701a4016bd723113a0cd3cf0be5b472f23355981be5191c6c84429cc4bb4270d18bb923ca373a0950d74b83545bf40d9283b3a2cbe0173ee224c155d8615de38cb58cb5e23f30b7edf4be2ccd7a30184aa700ffcbf1f31ea9ef1961b89bc58bc6d4749099fa0a5503fd6e5cbdd42357002be28564663b305fd6db`


IDs itself which are in hex/binary form should be converted into base64 to save space.

## BASE64 version for the same URNs 
###(which is stored in the Open Registry)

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



## Public key itself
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



### Resources used:

https://www.ietf.org/rfc/rfc4492.txt