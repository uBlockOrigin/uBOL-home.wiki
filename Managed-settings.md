See:
https://github.com/uBlockOrigin/uBOL-home/discussions/35


* [Disable first-run page](https://github.com/gorhill/uBlock/commit/b9f3523c9539ecf1c603d304742e1d010ff22a7a):
Example of usage (Chromium on GNU/Linux):

```json
    {
      "3rdparty": {
        "extensions": {
          "ddkjiahejlhfcafbddmgiahcphecmpfh": {
            "disableFirstRunPage": true
          }
        }
      }
    }
```