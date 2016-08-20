**Advanced options:**<br/>
You also can specify advanced options for some schemes like this:
```javascript
options = {
  encryptionScheme: {
    scheme: 'pkcs1_oaep', //scheme
    hash: 'md5', //hash using for scheme
    mgf: function(...) {...} //mask generation function
  },
  signingScheme: {
    scheme: 'pss', //scheme
    hash: 'sha1', //hash using for scheme
    saltLength: 20 //salt length for pss sign
  }
}
```

```javascript
options = {
  encryptionScheme: {
    scheme:'pkcs1',
      encryptionScheme:{
      padding: constants.RSA_NO_PADDING
    }
  }
}
```
> *NOTICE:* encryptionScheme.hash, encryptionScheme.mfg and signingScheme.saltLength don't work in `node` environment