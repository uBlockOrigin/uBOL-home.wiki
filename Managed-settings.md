[[Back to Wiki home|Home]]

---

See: https://github.com/uBlockOrigin/uBOL-home/discussions/35


#### `disableFirstRunPage`

Disable first-run page.

Value: Boolean.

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

#### `noFiltering`

Disable uBOL for specific sites.

Value: An array of strings

Example of usage (Chromium on GNU/Linux):

```json
    {
      "3rdparty": {
        "extensions": {
          "ddkjiahejlhfcafbddmgiahcphecmpfh": {
            "noFiltering": [ "example.com", "mycorp.test" ]
          }
        }
      }
    }
```
