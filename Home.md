**xSerialize** is implementation of objects serialization in Java that is oriented on multiple formats support with base implementation of _JSON_ / _BJSON_ formats.

It is inspired by quick false search for java _BJSON_ implementation to use with _HBase_ / _MapR DB_. Just didn't find suitable solutions.

The other motivator - to extend supported objects range: e.g. allow cyclic references and optimize for duplicates.

So this library provides standrard/extended _JSON_ and _BJSON_ implementations with attempt to keep performance close to best available solutons. The attempt to compare performance to _Jackson_, _Gson_, _Simple.JSON_ is in tests.

As side effect _BASE64_ and _UTF-8_ enoding/decoding are implemented. Minor motivator: Base64 was not same in Java and Android Java... just wanted to have lightweight invariance.

WIP on _ASN.1_ and _XML_. These formats being wider and more formalistic require some compromise to keep implementations simple and usable (unlike _JSON_ family ): ).