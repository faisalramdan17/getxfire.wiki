- To get debug hash key (SHA1 and others), enter the command below,

  - Just press enter if it asks password,

```sh
keytool -list -v -alias androiddebugkey -keystore ~/.android/debug.keystore
```

- And copy SHA1 key and paste it into `Project Settings => Android apps => SHA cetificate fingerprints`.
