[As per MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API).

APIs |  |  |  |
--   |:-----:|:-----:|:-----:|
**declarativeNetRequest** |  chromium | firefox | safari  |
MAX_NUMBER_OF_DYNAMIC_AND_SESSION_RULES | :white_check_mark: | :white_check_mark: | :white_check_mark: |
MAX_NUMBER_OF_ENABLED_STATIC_RULESETS | :white_check_mark: | :white_check_mark: | :construction: |
getAvailableStaticRuleCount | :white_check_mark: | :white_check_mark: | :x: |
getDynamicRules | :white_check_mark: | :white_check_mark: | :white_check_mark: |
getEnabledRulesets | :white_check_mark: | :white_check_mark: | :white_check_mark: |
isRegexSupported | :white_check_mark: | :white_check_mark: | :white_check_mark: |
setExtensionActionOptions | :white_check_mark: | :x: | :white_check_mark: |
updateDynamicRules | :white_check_mark: | :white_check_mark: | :white_check_mark: |
updateEnabledRulesets | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 &nbsp; |   |   |   |
**declarativeNetRequest.Rule** |  Chromium | Firefox | Safari  |
id | :white_check_mark: | :white_check_mark: | :white_check_mark: |
priority | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 &nbsp; |   |   |   |
**declarativeNetRequest.RuleAction** |  Chromium | Firefox | Safari  |
responseHeaders | :white_check_mark: | :white_check_mark: | :x: |
 &nbsp; |   |   |   |
**declarativeNetRequest.Redirect** |  Chromium | Firefox | Safari  |
transform | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 &nbsp; |   |   |   |
**declarativeNetRequest.RuleCondition** |  Chromium | Firefox | Safari  |
domainType | :white_check_mark: | :x: | ? |
initiatorDomains | :white_check_mark: | :white_check_mark: | ? |
excludedInitiatorDomains | :white_check_mark: | :white_check_mark: | :x: |
requestDomains | :white_check_mark: | :white_check_mark: | :white_check_mark: |
excludedRequestDomains | :white_check_mark: | :white_check_mark: | :construction: |
requestMethods | :white_check_mark: | :white_check_mark: | :x: |
excludedRequestMethods | :white_check_mark: | :white_check_mark: | :x: |
isUrlFilterCaseSensitive | :white_check_mark: | :white_check_mark: | :white_check_mark: |
urlFilter | :white_check_mark: | :white_check_mark: | ? |
regexFilter | :white_check_mark: | :white_check_mark: | ? |
 &nbsp; |   |   |   |
**i18n** |  Chromium | Firefox | Safari  |
getUILanguage | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 &nbsp; |   |   |   |
**permissions** |  Chromium | Firefox | Safari  |
contains | :white_check_mark: | :white_check_mark: | :white_check_mark: |
getAll | :white_check_mark: | :white_check_mark: | :white_check_mark: |
onRemoved | :white_check_mark: | :white_check_mark: | :white_check_mark: |
remove | :white_check_mark: | :white_check_mark: | :white_check_mark: |
request | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 &nbsp; |   |   |   |
**runtime** |  Chromium | Firefox | Safari  |
getManifest | :white_check_mark: | :white_check_mark: | :white_check_mark: |
getURL | :white_check_mark: | :white_check_mark: | :white_check_mark: |
onMessage | :white_check_mark: | :white_check_mark: | :white_check_mark: |
openOptionsPage | :white_check_mark: | :white_check_mark: | :white_check_mark: |
sendMessage | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 &nbsp; |   |   |   |
**scripting** |   Chromium | Firefox | Safari   |
getRegisteredContentScripts | :white_check_mark: | :white_check_mark: | :white_check_mark: |
insertCSS | :white_check_mark: | :white_check_mark: | :white_check_mark: |
registerContentScripts | :white_check_mark: | :white_check_mark: | :white_check_mark: |
unregisterContentScripts | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 &nbsp; |   |   |   |
**storage** |   Chromium | Firefox | Safari   |
local | :white_check_mark: | :white_check_mark: | :white_check_mark: |
session | :white_check_mark: | :white_check_mark: | :white_check_mark: |
 &nbsp; |   |   |   |
**tabs** |   Chromium | Firefox | Safari   |
query | :white_check_mark: | :white_check_mark: | :white_check_mark: |
reload | :white_check_mark: | :white_check_mark: | :white_check_mark: |
