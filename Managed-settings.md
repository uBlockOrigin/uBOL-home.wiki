[[Back to Wiki home|Home]]

---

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

Value: Array of strings.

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

---

People who know how to manage those settings under other OSes are welcome to contribute their knowledge here for the benefit of others, feel free to add useful information.

See related issue <https://github.com/uBlockOrigin/uBOL-home/discussions/35>.
