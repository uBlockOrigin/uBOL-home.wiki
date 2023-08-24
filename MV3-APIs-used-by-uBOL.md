[As per MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API). To be completed.

APIs |  |  |  |
--   |:-----:|:-----:|:-----:|
**declarativeNetRequest** |  chromium | firefox | safari  |
[MAX_NUMBER_OF_DYNAMIC_AND_SESSION_RULES](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/MAX_NUMBER_OF_DYNAMIC_AND_SESSION_RULES) |  |  |  |
[MAX_NUMBER_OF_ENABLED_STATIC_RULESETS](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/MAX_NUMBER_OF_ENABLED_STATIC_RULESETS) |  |  | :construction: |
[getAvailableStaticRuleCount](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/getAvailableStaticRuleCount) |  |  | :x: |
[getDynamicRules](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/getDynamicRules) |  |  |  |
[getEnabledRulesets](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/getEnabledRulesets) |  |  |  |
isRegexSupported |  |  |  |
setExtensionActionOptions |  | :x: |  |
updateDynamicRules |  |  |  |
updateEnabledRulesets |  |  |  |
 &nbsp; |   |   |   |
**declarativeNetRequest.Rule** |  Chromium | Firefox | Safari  |
id |  |  |  |
priority |  |  |  |
 &nbsp; |   |   |   |
**declarativeNetRequest.RuleAction** |  Chromium | Firefox | Safari  |
responseHeaders |  |  | :x: |
 &nbsp; |   |   |   |
**declarativeNetRequest.Redirect** |  Chromium | Firefox | Safari  |
transform |  |  |  |
 &nbsp; |   |   |   |
**declarativeNetRequest.RuleCondition** |  Chromium | Firefox | Safari  |
domainType |  | :x: | ? |
initiatorDomains |  |  | ? |
excludedInitiatorDomains |  |  | :x: |
requestDomains |  |  |  |
excludedRequestDomains |  |  | :construction: |
requestMethods |  |  | :x: |
excludedRequestMethods |  |  | :x: |
isUrlFilterCaseSensitive |  |  |  |
urlFilter |  |  | ? |
regexFilter |  |  | ? |
 &nbsp; |   |   |   |
**i18n** |  Chromium | Firefox | Safari  |
getUILanguage |  |  |  |
 &nbsp; |   |   |   |
**permissions** |  Chromium | Firefox | Safari  |
contains |  |  |  |
getAll |  |  |  |
onRemoved |  |  |  |
remove |  |  |  |
request |  |  |  |
 &nbsp; |   |   |   |
**runtime** |  Chromium | Firefox | Safari  |
getManifest |  |  |  |
getURL |  |  |  |
onMessage |  |  |  |
openOptionsPage |  |  |  |
sendMessage |  |  |  |
 &nbsp; |   |   |   |
**scripting** |   Chromium | Firefox | Safari   |
getRegisteredContentScripts |  |  |  |
insertCSS |  |  |  |
registerContentScripts |  |  |  |
unregisterContentScripts |  |  |  |
 &nbsp; |   |   |   |
**storage** |   Chromium | Firefox | Safari   |
local |  |  |  |
session |  |  |  |
 &nbsp; |   |   |   |
**tabs** |   Chromium | Firefox | Safari   |
query |  |  |  |
reload |  |  |  |
