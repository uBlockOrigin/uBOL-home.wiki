Self-diagnose the proper functioning of uBO Lite (uBOL).

- [The default filtering mode automatically switches back to _basic_](#the-default-filtering-mode-automatically-switches-back-to-basic)
- [Safari: uBOL does not filter anything](#safari-ubol-does-not-filter-anything)

---

### Default filtering mode


| The default filtering mode of uBOL is meant to be _optimal_ | In _optimal_ mode, some ad placeholders may remain. Switch to _complete_ mode for that site to hide them. |
|:--- |:--- |
| <img width="277" height="411" alt="Screenshot from 2026-07-28 09-15-10" src="https://github.com/user-attachments/assets/39c1818c-45c1-47f7-ae24-ff6cf145dc68" /> | <img width="277" height="411" alt="Screenshot from 2026-07-28 09-18-57" src="https://github.com/user-attachments/assets/1c832a82-eb50-4931-801d-294e30eedade" /> |

When the default mode is _basic_, uBOL will still filter network requests, but will not apply cosmetic- or scriptlet-based filters.

---

### The default filtering mode automatically switches back to _basic_

This happens if you do not give uBOL the permissions to "read and change" data on all websites by default:

<details><summary>Chromium</summary>
<img width="682" height="714" alt="Screenshot from 2026-07-28 09-32-56" src="https://github.com/user-attachments/assets/750556a3-e6cc-44da-bac4-66a0ae641448" />
</details>

<details><summary>Firefox</summary>
<img width="663" height="554" alt="Screenshot from 2026-07-28 09-29-05" src="https://github.com/user-attachments/assets/7184931f-2845-43b5-a92e-fbe0dd6c0c81" />
</details>

<details><summary>Safari (macOS)</summary>
Safari ⇒ "Settings..."<br>
<img width="800" height="574" alt="signal-2026-07-28-09-42-29-402_002" src="https://github.com/user-attachments/assets/36db3612-38cd-4ff5-93e1-662e3d246cf0" />
</details>

<details><summary>Safari (iOS)</summary>
Settings ⇒ Apps ⇒ Safari ⇒ Extensions ⇒ "uBlock Origin Lite"<br>
<img width="368" height="800" alt="Screenshot 2026-07-28 at 09 51 21" src="https://github.com/user-attachments/assets/daa9c445-41e8-4715-98b4-e8fae55a9939" />
</details>

---

### Safari: uBOL does not filter anything

This happens if you do not allow content blockers in Safari. You need to be sure the "Content Blockers" setting is enabled for all websites.

<details><summary>Safari (macOS)</summary>
Safari ⇒ "Settings..."<br>
<img width="868" height="638" alt="signal-2026-07-28-10-08-16-688" src="https://github.com/user-attachments/assets/8e1f59f7-fa84-4906-8a51-a4c6e0fedfd8" /><br>
Above is the default setting for all websites. Be sure that content blockers are not disallowed on a given website:<br>
<img width="472" height="470" alt="signal-2026-07-28-10-14-24-469" src="https://github.com/user-attachments/assets/168917b2-90ad-45f9-b7bf-5e4a2eef657f" />
</details>

<details><summary>Safari (iOS)</summary>
Settings ⇒ Apps ⇒ Safari ⇒ "Settings for Websites" section ⇒ "Content Blockers"<br>
<img width="368" height="800" alt="Screenshot 2026-07-28 at 10 44 30" src="https://github.com/user-attachments/assets/e85d765a-5de7-4c8f-aee5-a385be5896a4" /><br>
Above is the default setting for all websites. Be sure that content blockers are not disallowed on a given website:<br>
<img width="368" height="800" alt="Example Domain" src="https://github.com/user-attachments/assets/ea44b02a-781b-4cd9-921e-71792dce7ec6" />
</details>

#### I can't find the "Content Blockers" setting

This is a Safari bug (see [Bug 303800](https://bugs.webkit.org/show_bug.cgi?id=303800)). The "Content Blockers" setting appears only after you install a third-party content blocker from the ‌App Store‌ -- uBOL is primarily considered a "browser extension", hence it's not meant to be affected by the "Content Blockers" setting, but the bug causes uBOL to be partially affected.

To ensure the "Content Blockers" setting is enabled for all websites:
- Install a third-party content blocker from the ‌App Store‌ (probably the one you had already installed in the past)
- The "Content Blockers" setting should now be available, be sure it is enabled for all websites (see above)
- You can now remove the content blocker you just installed

uBOL should now be able to filters properly all websites.