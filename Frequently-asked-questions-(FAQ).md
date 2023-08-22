## Frequently asked questions (FAQ)

Under construction

uBO = uBlock Origin.
uBOL = uBlock Origin Lite.

---

- [Filtering capabilities which can't be ported to MV3](#filtering-capabilities-which-cant-be-ported-to-mv3)

---

### Filtering capabilities which can't be ported to MV3

Because the [declarativeNetRequest API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest) does not support the ability to enforce rules according to the top context, i.e. the URL in the address bar, the following capabilities can't be supported:

- [No remote fonts](https://github.com/gorhill/uBlock/wiki/Per-site-switches#no-remote-fonts) and [no scripting](https://github.com/gorhill/uBlock/wiki/Per-site-switches#no-scripting) per-site switches
- [Dynamic filtering](https://github.com/gorhill/uBlock/wiki/Dynamic-filtering:-quick-guide)
- [Dynamic URL filtering](https://github.com/gorhill/uBlock/wiki/Dynamic-URL-filtering)

The declarativeNetRequest API does not allow to filter according to the content of response headers, thus not possible:

- [No large media elements](https://github.com/gorhill/uBlock/wiki/Per-site-switches#no-large-media-elements) per-site switch
- [`header=` filter option](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#header)

The following filter options can't be translated into DNR rules:

- [`strict1p`](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#strict1p), [`strict3p`](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#strict3p): whether a network request is same-origin as its initiator
- [`redirect-rule=`](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#redirect-rule): the DNR API does not support redirect-if-blocked concept
- Regex-based [`removeparam=`](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#removeparam) modifier filter options
- Exceptions for [all modifier filter options](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#modifier-filters) are not possible


[CNAME-uncloaking](https://en.wikipedia.org/wiki/UBlock_Origin#CNAME-uncloaking_third-party_trackers_in_Firefox) is up to each DNR implementation; no DNR implementation supports this capability at time of writing.