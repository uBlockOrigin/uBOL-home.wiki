[[Back to Wiki home|Home]]

---

[As per MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API). To be completed.

APIs |  |  |  |
--   |:-----:|:-----:|:-----:|
**[declarativeNetRequest](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest)** |  chromium | firefox | safari  |
[MAX_NUMBER_OF_DYNAMIC_AND_SESSION_RULES](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/MAX_NUMBER_OF_DYNAMIC_AND_SESSION_RULES) |  |  |  |
[MAX_NUMBER_OF_ENABLED_STATIC_RULESETS](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/MAX_NUMBER_OF_ENABLED_STATIC_RULESETS) |  |  | :construction: |
[getAvailableStaticRuleCount](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/getAvailableStaticRuleCount) |  |  | :x: |
[getDynamicRules](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/getDynamicRules) |  |  |  |
[getEnabledRulesets](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/getEnabledRulesets) |  |  |  |
[isRegexSupported](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/isRegexSupported) |  |  |  |
[[setExtensionActionOptions]](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/setExtensionActionOptions) |  | :x: |  |
[updateDynamicRules](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/updateDynamicRules) |  |  |  |
[updateEnabledRulesets](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/updateEnabledRulesets) |  |  |  |
 |   |   |   |
**[declarativeNetRequest.Rule](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/Rule)** |  Chromium | Firefox | Safari  |
id |  |  |  |
priority |  |  |  |
 |   |   |   |
**declarativeNetRequest.RuleAction** |  Chromium | Firefox | Safari  |
responseHeaders |  |  | :x: |
 |   |   |   |
[**declarativeNetRequest.ModifyHeaderInfo**](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/declarativeNetRequest/ModifyHeaderInfo) |  Chromium | Firefox | Safari  |
responseHeaders.operation/append |  |  |  |
 |   |   |   |
**declarativeNetRequest.Redirect** |  Chromium | Firefox | Safari  |
extensionPath |  |  |  |
transform.queryTransform.removeParams |  |  |  |
 |   |   |   |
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
 |   |   |   |
**i18n** |  Chromium | Firefox | Safari  |
getUILanguage |  |  |  |
 |   |   |   |
[**permissions**](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/permissions) |  Chromium | Firefox | Safari  |
[contains](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/permissions/contains) |  |  |  |
[getAll](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/permissions/getAll) |  |  |  |
[onRemoved](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/permissions/onRemoved) |  |  |  |
[remove](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/permissions/remove) |  |  |  |
[request](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/permissions/request) |  | Firefox for Android:<br>[not working](https://bugzilla.mozilla.org/show_bug.cgi?id=1810047) |  |
 |   |   |   |
**runtime** |  Chromium | Firefox | Safari  |
getManifest |  |  |  |
getURL |  |  |  |
onMessage |  |  |  |
openOptionsPage |  |  |  |
sendMessage |  |  |  |
 |   |   |   |
**scripting** |   Chromium | Firefox | Safari   |
getRegisteredContentScripts |  |  |  |
insertCSS |  |  |  |
registerContentScripts |  |  |  |
unregisterContentScripts |  |  |  |
[ISOLATED](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/scripting/ExecutionWorld) |  |  | ? |
[MAIN](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/scripting/ExecutionWorld) |  | :x: | ? |
 |   |   |   |
**storage** |   Chromium | Firefox | Safari   |
local |  |  |  |
[[managed]](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage/managed) |  |  | :x: |
[[session]](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/storage/session) |  |  |  |
 |   |   |   |
**tabs** |   Chromium | Firefox | Safari   |
query |  |  |  |
reload |  |  |  |
