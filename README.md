<p align="center"><img src="assets/icon.png" alt="Cascade Download Manager icon" width="128"></p>

# Cascade Download Manager

**Cascade Download Manager by Blueflame OPC** is a fast, multi-connection download manager for Windows, built for people and for scripts and AI agents. It splits a file into segments, resumes where it left off, checks what it downloaded, and can be driven from the command line.

> **Download:** open [**Releases**](../../releases/latest) and grab `Cascade.DM.<version>.zip` (GitHub shows the spaces in the name as dots).

## Why Cascade DM

- **Fast and resumable** - up to 32 connections per file, pause and resume, a queue with priorities, speed limits and automatic retries.
- **Checks what it downloads** - every finished file gets the Windows "downloaded from the internet" mark and is handed to Windows Defender (or your antivirus). It also looks for disguised programs (a `.exe` named `.pdf`), dangerous file types, risky archives and unsigned installers. Anything serious is **quarantined** instead of landing in your folders, and you decide whether to release or delete it. It is a safety net, not a replacement for your antivirus: it can miss threats or flag harmless files. A web page, such as a login page, is not saved in place of the file you asked for.
- **A fast native window** - starts quickly, stays responsive with thousands of downloads, and works from the keyboard (arrow keys in dialogs, shortcuts, screen-reader names).
- **A download list you can arrange** - show, hide, resize and reorder columns, and double-click a column divider to size it to fit.
- **Built-in browser with tabs** - open sites that create download links on the fly; downloads you click are captured with your login and referrer, so they stay segmented and resumable.
- **Made for scripts and agents** - the `cdm` command-line tool prints plain text or `--json`, uses clear exit codes, and can ask you to approve a download before it starts. Agents are kept away from private network addresses and your own folders by default. A switch in *Settings -> Agents & Safety* stops agents sending or receiving files over your network. To teach your agent to use it, copy the prompt from *Settings -> Agents & Safety* and paste it into the agent.
- **Share with another PC on your network** - send files or folders to another computer on the same Wi-Fi or wired network, from the **File transfer** button in the app or with the `cdm` tool. No cloud and no account. The connection is encrypted, each PC is recognised by a fingerprint and proves who it is, and nothing is released until the sending side has checked who is receiving. See [Share files with another PC](#share-files-with-another-pc-on-your-network).
- **Tidy by default** - files sort into `Downloads\CDM\<category>`, with the file name the server provides. Optional checksum verification (SHA-256, MD5, SHA-1).
- **Quiet in the background** - tray icon, start with Windows, clipboard link detection and notifications, all optional.
- **Safe updates** - check for updates or update from a file inside the app, with a backup first and one-click rollback. Installing an older version is blocked; rollback is the way back.
- **Private by design** - no account, no ads, no telemetry, and nothing is sent to Blueflame. It connects only to the sites you download from or open in its browser, and to GitHub when you press *Check for updates*. If you turn on encrypted DNS (optional), website name lookups go to the resolver you choose, for example Cloudflare or Google. Sharing with another PC is off until you start it, stays on your local network, and never goes through a server of ours.

## Requirements

- Windows 10 or 11 (64-bit)
- Microsoft Edge WebView2 Runtime, used only by the built-in browser tab (already present on Windows 11 and most Windows 10 installs). The rest of the app is a native Windows window. Cascade DM uses the copy already on your PC and does not bundle it. It keeps its own separate browser profile inside its data folder, so it never shares cookies, logins or settings with other apps that also use WebView2.

## Install

1. Download `Cascade.DM.<version>.zip` from the latest release.
2. Check it (optional): the release page lists its SHA-256. In PowerShell: `Get-FileHash "Cascade.DM.<version>.zip" -Algorithm SHA256`.
3. Unzip the `Cascade DM` folder anywhere you like (for example `C:\Apps`).
4. Run `cascade-dm.exe`.

The first run may show **"Windows protected your PC"** because Cascade DM is not code-signed yet. Choose *More info* then *Run anyway* only if you downloaded it from this page.

## Update and roll back

- **Check for updates:** *Settings -> About -> Check for updates* finds a newer release, verifies its signature and installs it. It contacts GitHub only when you press it. The browser extension picks up the new version by itself, the next time you start a download or open its popup. If it can't, it shows a red **!** and asks you to reload it on the extensions page.
- **Update from a file:** in the app, go to *Settings -> About -> Update from file...* and pick the newer zip (the `Cascade.DM.<version>.zip` file you downloaded). Your downloads, settings and saved credentials are kept. You can also run `Update Cascade DM.bat` from the install folder.
- **Roll back:** *Settings -> About* lists the backups made before each update. Pick one to go back.

## Browser extension

Cascade DM includes an extension for Chrome, Edge, Brave and Firefox (or Floorp) that sends downloads you start in your browser to Cascade DM, with the cookies and referrer the site expects. There is no separate download and no store: the extension files are built into the app. Cascade DM offers to set it up the first time you run it.

1. In Cascade DM open *Settings -> Browser integration* and click **Link** next to your browser.
2. Click **Prepare extension files**. Cascade DM writes the extension to a folder under `%LOCALAPPDATA%\CascadeDM\extension`.
3. In Chrome, Edge or Brave open the extensions page (`chrome://extensions`, `edge://extensions`, `brave://extensions`), switch on the toggle that allows unpacked extensions, click **Load unpacked** and choose that folder. In Firefox or Floorp open `about:debugging#/runtime/this-firefox` and use **Load Temporary Add-on** (Firefox removes temporary add-ons when it closes; Settings explains how to keep it).

The extension passes the address, cookies and referrer of a download you start to Cascade DM on the same PC and nowhere else. By default a download from the browser waits in Cascade DM until you press **Start download** (setting: *Ask before starting browser downloads*).

Files a page makes itself (an exported chat, a generated report) cannot be downloaded a second time, so the browser writes them first; the extension then moves each one from your Downloads folder into Cascade DM's folders, where it is scanned and listed. If you picked a different folder in a *Save As* dialog, the file stays there and is only listed. To skip that dialog, turn off *Ask where to save each file* in the browser.

## How to use

### Download something

1. Start `cascade-dm.exe`.
2. Add a link: one address, several, or a pasted list. You can also drop links or a text file onto the window, or turn on clipboard detection in Settings.
3. Files go to `Downloads\CDM\<category>` (for example Documents or Archives). Use the toolbar or right-click menu to pause or resume (one button), cancel or retry, to set a priority, to open the file or its folder, and to **Remove from list** (the file stays) or **Delete file from disk** (it is removed, after a confirmation).
4. For sites that create the download link when you click, use the built-in browser tab, or the browser extension (see below).
5. Settings has connections per file, speed limits, proxy, folders and categories, the security scan options and encrypted DNS.

Every finished download is checked as described above. A file that is quarantined stays out of your folders until you release or delete it.

### Command line

The `cdm` tool is installed next to the app. It prints plain text, or machine-readable output with `--json`, and uses fixed exit codes so a script can react to the result.

```powershell
cdm --agent "my script" get https://example.com/file.zip   # download, then scan the result (--agent is required from an agent or script while Settings > Agents & Safety > "Agents must say who they are" is on)
cdm get https://example.com/file.zip --json   # machine-readable progress and result
cdm status <job-id> --wait
cdm list --state quarantined
cdm --help
```

Exit codes: `0` success, `2` wrong arguments, `3` network error, `4` blocked by the safety policy, `5` refused (for example a protected setting, or a device that is not verified), `6` approval rejected or the other device declined, `7` approval timed out, `8` the destination file already exists, `9` checksum mismatch, `10` not enough disk space or file too large, `11` not found, `12` quarantined by the security scan, `130` cancelled.

### Share files with another PC on your network

Send files or folders to another computer on the same Wi-Fi or wired network. Nothing goes through the internet or a server of ours. You can do it in the app (the **File transfer** button) or with the `cdm` command-line tool; both work together, so one PC can use the app and the other the command line.

**You need**

- Cascade DM on both PCs (either edition).
- Both PCs on the **same local network**. A guest network, a VPN, or two different routers will not work, and the receiving PC refuses the files if it sees the sender at a different address than the one it was given.
- When Windows Firewall asks the first time, choose **Allow** for private networks.

**In the app: send to a PC**

1. On the receiving PC, click **File transfer**, then **Receive files**, and choose *Trusted devices only* or *Everyone nearby, with my approval*. The button shows how long receive mode stays on; it switches itself off after 10 minutes (changeable under **Manage devices**).
2. On the sending PC, click **File transfer**, then **Send files**, choose files or a folder, and click **Send to a device**. Pick the receiving PC from the list (press **Rescan** if it is missing).
3. The receiving PC shows who wants to send what, with a six-digit pairing code. Choose **Decline** (the default), **Accept once**, or **Accept and trust**.
4. The sending PC then shows **its own** pairing code. It must be identical to the one on the receiving PC's screen. If it is, click **Codes match, send**; if not, click **Codes differ, cancel**. Tick *Remember this device* to skip this step next time.
5. A progress bar shows the percentage, the amount sent, the speed and the time left. The files arrive in `Downloads\CDM\Received\<sender name>\` and are checked like any other download. If the other PC stops receiving (for example you cancel the download there), the sending PC says so after about 15 seconds and ends the transfer by itself after two minutes.

**In the app: share a link or QR code**

Click **File transfer**, then **Send files**, choose what to share, and click **Create link**. The dialog shows the link and a QR code, how long it stays valid, and the delivery progress. Open the link on another PC running Cascade DM, or use `cdm receive "<link>"`.

**Manage devices** (in the **File transfer** window) sets this PC's name as others see it, the receive-mode timeout, the default link lifetime, and lists the devices you trust or have verified so you can remove them.

**The quick way from the command line: a link**

1. On the sending PC, share a file or folder from your download folder:
   `cdm share "%USERPROFILE%\Downloads\CDM\photos" --once`
   It prints a link starting with `cdm://share?` and waits.
2. On the receiving PC, paste the link:
   `cdm receive "cdm://share?..."`
3. The files arrive in `Downloads\CDM\Received\<sender name>\` and are checked like any other download.

`--once` closes the share when everything has been delivered. `--ttl 10m` limits how long it stays open. `--hash` lets the receiving PC verify every file before it keeps it.

**Send to a PC by name (command line)**

1. On the receiving PC: `cdm listen`. This is "receive mode": it switches itself off after 10 minutes. Add `--visibility everyone` so a PC you have not trusted can ask to send; you approve each request.
2. On the sending PC: `cdm devices` lists the PCs in receive mode, then
   `cdm send "%USERPROFILE%\Downloads\CDM\photos\holiday.jpg" --to "<name>"`
3. The receiving PC shows who wants to send what, with a six-digit pairing code. Accept or decline.
4. The sending PC then shows **its own** pairing code. Compare it with the code on the receiving PC's screen: they must be identical, otherwise answer no. Choose *always* to remember that PC so it is not asked again.
5. The files arrive in `Downloads\CDM\Received\<sender name>\`.

**Scripts and agents**

- `cdm send` never releases files to a PC it has not verified. Without a terminal it exits with code `5` and sends nothing.
- To verify once: read the pairing code from the **receiving PC's own screen** and pass it with `--confirm-code`, or remember the PC with `cdm trust pair <fingerprint>` (the fingerprint is printed by that PC's `cdm listen`).
- On the receiving PC, `cdm trust add <fingerprint> --auto-accept` lets a PC you trust send without a prompt while receive mode is on. `cdm trust list` shows both lists; `cdm trust remove` and `cdm trust unpair` undo them.

**How it stays safe**

- The connection is encrypted. Each PC has its own certificate, and the other side only talks to a PC that presents exactly the fingerprint it expects. There are no passwords and no certificate authority.
- A PC that makes an offer must prove it holds the certificate it names, so nobody on the network can pose as one of your trusted PCs to get its "trusted" label or skip your approval.
- The link that fetches the files is not handed to a PC until the sending side has verified it. A PC that only claims a name gets nothing.
- By default `cdm share` and `cdm send` only accept files inside your download folder, the same folder rule that protects against scripts.
- Received files are never overwritten, their names are checked, and they go through the same security scan as other downloads.

**If something does not work**

| Symptom | What to try |
|---|---|
| The other PC is missing from the list, or `cdm devices` shows nothing | Wi-Fi often drops discovery packets, and guest networks block them. Press **Rescan** or run it again, or use the address instead: `cdm send <path> --addr <ip:port> --fp <fingerprint>`, both printed by `cdm listen`. |
| The transfer is slower than the network's top speed | Over Wi-Fi both PCs share the router's radio, so real speeds are often a fraction of the advertised link speed. A cable on one or both PCs is much faster. |
| The other PC never shows up, although Windows Firewall appeared once | If the firewall prompt was closed instead of answered, Windows can add a **Block** rule. Open *Windows Defender Firewall -> Advanced settings -> Inbound rules*, remove the Block rules for Cascade DM and try again. |
| "refused the link" or "same local network" | Both PCs must be on the same local network and behind the same router. |
| Nothing connects | Allow Cascade DM through Windows Firewall on private networks; check the network is set to *Private*. |
| "not verified", exit code 5 | Verify the PC first: confirm the pairing code, or use `cdm trust pair`. |
| A send that was interrupted starts again from zero | A new share gets a new link. Resuming works when the same link is used again. |

## Your data

Downloads go to `Downloads\CDM`. The job history and settings live in `%LOCALAPPDATA%\CascadeDM`. A proxy password, if you set one, is kept in Windows Credential Manager, not in a file. The optional browser extension hands the address, cookies and referrer of a download you start in your browser to Cascade DM on the same PC, so the site accepts the download; they are not sent anywhere else.

## Status

Release notes are on each release page. Sharing with another PC arrived in 1.4 (app and command line) and is still being refined; a phone app is planned.

## Use it responsibly

Cascade DM is a general download tool. You decide what to download, and you are responsible for having the right to download and use it and for following the terms of the sites you use. It is not built to bypass copy protection or DRM, and you must not use it for that.

## License

Cascade Download Manager is free to use under the [End User License Agreement](EULA.txt) (also included in the download as `EULA.txt`). It is proprietary software: the source code is not public and you may not resell or modify it. It includes open-source components, whose licenses are listed in `THIRD-PARTY-NOTICES.txt` inside the download. By installing or using it you agree to the EULA.

---

Cascade Download Manager is made by Blueflame OPC and provided as is, without warranty (see the EULA). Found a bug? Open an [issue](../../issues).

Windows, Windows Defender, Microsoft Edge and WebView2 are trademarks of Microsoft Corporation. Chrome, Firefox, Brave, Cloudflare, Google and other names mentioned belong to their owners. Cascade Download Manager is an independent product and is not affiliated with or endorsed by any of them.
