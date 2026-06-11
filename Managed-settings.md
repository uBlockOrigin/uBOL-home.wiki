[[Back to Wiki home|Home]]

---

With uBO Lite version 2025.4.13.1188 and above, the default filtering mode is Optimal. More settings will be added to control the default filtering mode and to allow more filtering mode for specific websites.

For more general information about configuring policy for extensions, see <https://www.chromium.org/administrators/configuring-policy-for-extensions/>.

**Important:** It can take long seconds at browser launch before uBOL is able to read managed settings, and as a consequence there might be a delay at browser launch before they become effective and reflected in the user interface. This is out of control of uBOL. As soon as the [`storage.managed.get`](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage/managed) API returns, the managed settings should then be properly enforced.

---

## uBOL managed settings:

- [`defaultFiltering`](#disablefirstrunpage)
- [`disabledFeatures`](#disabledfeatures)
- [`disableFirstRunPage`](#disablefirstrunpage)
- [`noFiltering`](#nofiltering)
- [`popupBlockMode`](#popupblockmode)
- [`rulesets`](#rulesets)
- [`showBlockedCount`](#showblockedcount)
- [`strictBlockMode`](#strictblockmode)

---

### `defaultFiltering`

By default, the filtering mode is _optimal_, and `defaultFiltering` allows to pick a different default filtering mode.

Value: a string, one of `"none"`, `"basic"`, `"optimal"`, `"complete"`.

<details><summary>Chromium on GNU/Linux:</summary>

```json
{
  "3rdparty": {
    "extensions": {
      "ddkjiahejlhfcafbddmgiahcphecmpfh": {
        "defaultFiltering": "basic"
      }
    }
  }
}
```
</details>

<details><summary>Google Chrome on Windows:</summary>
Data Type: REG_SZ

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\3rdparty\extensions\ddkjiahejlhfcafbddmgiahcphecmpfh\policy]
"defaultFiltering"="optimal"
```
</details>

<details><summary>Microsoft Edge on Windows:</summary>
Data Type: REG_SZ

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge\3rdparty\extensions\cimighlppcgcoapaliogpjjdehbnofhn\policy]
"defaultFiltering"="optimal"
```
</details>

---

### `disabledFeatures`

Disable specific user-facing features.

Value: Array of strings.

Each string is a token which dictates what must be disabled. Currently supported tokens:

- `dashboard`: Prevent changes to any setting through the dashboard.
- `develop`: Prevent "Developer mode" from being enabled.
- `filteringMode`: Prevent changes to either default or per-site filtering mode.
- `picker`: Prevent access to the tool used to create custom filters.
- `zapper`: Prevent access to the tool used to remove elements from a webpage.

<details><summary>Chromium on GNU/Linux:</summary>

```json
{
  "3rdparty": {
    "extensions": {
      "ddkjiahejlhfcafbddmgiahcphecmpfh": {
        "disabledFeatures": [ "dashboard" ]
      }
    }
  }
}
```
</details>

<details><summary>Google Chrome on Windows:</summary>
Data Type: REG_SZ

Exactly use `, ` (comma + space) to separate values.

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\3rdparty\extensions\ddkjiahejlhfcafbddmgiahcphecmpfh\policy]
"disabledFeatures"="["dashboard"]"
```
</details>

<details><summary>Microsoft Edge on Windows:</summary>
Data Type: REG_SZ

Exactly use `, ` (comma + space) to separate values.

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge\3rdparty\extensions\cimighlppcgcoapaliogpjjdehbnofhn\policy]
"disabledFeatures"="["dashboard"]"
```
</details>

<details><summary>OS-agnostic Chrome policy:</summary>

OS-agnostic Chrome policy on https://admin.google.com/ac/chrome/apps/user?ref=browser

```json
{
  "disabledFeatures": {
    "Value": [
      "dashboard"
    ]
  }
}
```
</details>

---

### `disableFirstRunPage`

Disable first-run page.

Value: Boolean.

<details><summary>Chromium on GNU/Linux:</summary>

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
</details>

<details><summary>Google Chrome on Windows:</summary>
Data Type: REG_DWORD

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\3rdparty\extensions\ddkjiahejlhfcafbddmgiahcphecmpfh\policy]
"disableFirstRunPage"=dword:00000001
```
</details>

<details><summary>Microsoft Edge on Windows:</summary>
Data Type: REG_DWORD

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge\3rdparty\extensions\cimighlppcgcoapaliogpjjdehbnofhn\policy]
"disableFirstRunPage"=dword:00000001
```
</details>

<details><summary>OS-agnostic Chrome policy:</summary>

OS-agnostic Chrome policy on https://admin.google.com/ac/chrome/apps/user?ref=browser

This JSON snippet should be added in the free-form input named *Policy for extensions*.

```json
{
  "disableFirstRunPage" : {
    "Value": true
  }
}
```
</details>

---

### `noFiltering`

Disable uBOL for specific sites.

Value: Array of strings.

Each string is a hostname to add to the list. You can remove specific hostname from the no-filtering list by prefixing with `-`, e.g. `-example.com`. To remove all entries from the no-filtering list, use `-*`.

<details><summary>Chromium on GNU/Linux:</summary>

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
</details>

<details><summary>Google Chrome on Windows:</summary>
Data Type: REG_SZ

Exactly use `, ` (comma + space) to separate values.

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\3rdparty\extensions\ddkjiahejlhfcafbddmgiahcphecmpfh\policy]
"noFiltering"="["example.com", "mycorp.test"]"
```
</details>

</details>

<details><summary>Microsoft Edge on Windows:</summary>
Data Type: REG_SZ

Exactly use `, ` (comma + space) to separate values.

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge\3rdparty\extensions\cimighlppcgcoapaliogpjjdehbnofhn\policy]
"noFiltering"="["example.com", "mycorp.test"]"
```
</details>

<details><summary>OS-agnostic Chrome policy:</summary>

OS-agnostic Chrome policy on https://admin.google.com/ac/chrome/apps/user?ref=browser

```json
{
  "noFiltering" : {
    "Value": [
      "example.com",
      "mycorp.test"
    ]
  }
}
```
</details>

---

### `popupBlockMode`

Enable/disable popup blocking.

Value: Boolean. Enabled by default.

<details><summary>Google Chrome on Windows:</summary>
Data Type: REG_DWORD

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\3rdparty\extensions\ddkjiahejlhfcafbddmgiahcphecmpfh\policy]
"popupBlockMode"=dword:00000001
```
</details>

<details><summary>Microsoft Edge on Windows:</summary>
Data Type: REG_DWORD

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge\3rdparty\extensions\cimighlppcgcoapaliogpjjdehbnofhn\policy]
"popupBlockMode"=dword:00000001
```
</details>

---

### `rulesets`

Enable/disable specific rulesets.

Value: Array of strings.

Each string is the prefix `+` to enable or `-` to disable, followed by the id of the ruleset to enable/disable. The special value `-*` can be used to disable all non-default rulesets, except for those enabled by the policy.

Rulesets specified in the policy can't be enabled/disabled by the user.

Refer to [ruleset-details.json](https://github.com/uBlockOrigin/uBOL-home/blob/main/chromium/rulesets/ruleset-details.json) to find out the id of a specific ruleset.

Mind the [maximum number of enabled rulesets](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/MAX_NUMBER_OF_ENABLED_STATIC_RULESETS) imposed by the extension framework.

Example of usage, all rulesets except the default one(s) are disabled, _"AdGuard URL Tracking Protection"_ and _"EasyList/uBO – Cookie Notices"_ are enabled. `+default` is added so as to prevent the user from being able to disable it.

<details><summary>Chromium on GNU/Linux:</summary>

```json
{
  "3rdparty": {
    "extensions": {
      "ddkjiahejlhfcafbddmgiahcphecmpfh": {
        "rulesets": [
          "-*",
          "+default",
          "+adguard-spyware-url",
          "+annoyances-cookies"
        ]
      }
    }
  }
}
```
</details>

<details><summary>Google Chrome on Windows:</summary>
Data Type: REG_SZ

Exactly use `, ` (comma + space) to separate values.

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\3rdparty\extensions\ddkjiahejlhfcafbddmgiahcphecmpfh\policy]
"rulesets"="["-*", "+default", "+adguard-spyware-url", "+annoyances-cookies"]"
```
</details>

<details><summary>Microsoft Edge on Windows:</summary>
Data Type: REG_SZ

Exactly use `, ` (comma + space) to separate values.

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge\3rdparty\extensions\cimighlppcgcoapaliogpjjdehbnofhn\policy]
"rulesets"="["-*", "+default", "+adguard-spyware-url", "+annoyances-cookies"]"
```
</details>

<details><summary>OS-agnostic Chrome policy:</summary>

OS-agnostic Chrome policy on https://admin.google.com/ac/chrome/apps/user?ref=browser

```json
{
  "rulesets": {
    "Value": [
      "-*",
      "+default",
      "+adguard-spyware-url",
      "+annoyances-cookies"
    ]
  }
}
```
</details>

---

### `showBlockedCount`

Enable/disable the counter on the toolbar icon.

Value: Boolean, enabled by default.

<details><summary>Google Chrome on Windows:</summary>
Data Type: REG_DWORD

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\3rdparty\extensions\ddkjiahejlhfcafbddmgiahcphecmpfh\policy]
"showBlockedCount"=dword:00000001
```
</details>

<details><summary>Microsoft Edge on Windows:</summary>
Data Type: REG_DWORD

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge\3rdparty\extensions\cimighlppcgcoapaliogpjjdehbnofhn\policy]
"showBlockedCount"=dword:00000001
```
</details>

---

### `strictBlockMode`

Enable/disable strict blocking.

Value: Boolean. Enabled by default.

<details><summary>Google Chrome on Windows:</summary>
Data Type: REG_DWORD

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\3rdparty\extensions\ddkjiahejlhfcafbddmgiahcphecmpfh\policy]
"strictBlockMode"=dword:00000001
```
</details>

<details><summary>Microsoft Edge on Windows:</summary>
Data Type: REG_DWORD

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge\3rdparty\extensions\cimighlppcgcoapaliogpjjdehbnofhn\policy]
"strictBlockMode"=dword:00000001
```
</details>

---

## Third-party guides

- ["Deploying and configuring uBlock Origin Lite with PowerShell and Microsoft Intune"](https://www.imab.dk/enterprise-ad-blocking-deploying-and-configuring-ublock-origin-lite-with-powershell-and-microsoft-intune/) by [Martin Bengtsson](https://github.com/imabdk)
- ["Configuration steps"](https://github.com/uBlockOrigin/uBOL-home/discussions/316#discussioncomment-12654312) by [@mauromortier](https://github.com/mauromortier)

People who know how to manage those settings under other OSes are welcome to contribute their knowledge here for the benefit of others, feel free to add useful information.

See related issue <https://github.com/uBlockOrigin/uBOL-home/discussions/35>.
