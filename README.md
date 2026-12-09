# Unofficial Telegram Copier App for MT5

**Free Windows companion app for the MetaTrader 5 utility "Telegram MT5 Copier".**

Unofficial Telegram Copier App for MT5 reads the Telegram channels you choose with **your own Telegram account**, recognises trading signals and follow-up messages, and hands them to the Telegram MT5 Copier EA in MetaTrader 5 through files in the MT5 *Common* folder. The EA sizes and executes the trades with your risk settings.

Unofficial Telegram Copier App for MT5 is an **unofficial Telegram client** and is not affiliated with Telegram. It only reads; it never sends a message.

## Download

> **Version 1.1 is not released yet.** The release page still holds the older 1.0.0 build under its former name. This page describes 1.1; the download will appear here when it is published.

Get the latest version from **[Releases](../../releases/latest)**:

- `TelegramMT5CopierApp-<version>-win-x64.exe` – the app (single file, no installer)
- `Telegram_MT5_Copier_ExportM1.ex5` – free MT5 script that exports the M1 candles the channel backtest needs
- `SHA256SUMS.txt` – checksums to verify the downloads

### Verify the download (recommended)

In PowerShell, in your Downloads folder:

```powershell
Get-FileHash .\TelegramMT5CopierApp-1.1.0-win-x64.exe -Algorithm SHA256
```

The hash must match the line in `SHA256SUMS.txt` (and the value in the Telegram MT5 Copier blog post on MQL5).

### "Windows protected your PC"

The app is not code-signed yet, so Windows SmartScreen may warn on the first start. After verifying the checksum, click **More info → Run anyway**.

## Requirements

- Windows 10/11 or Windows Server 2016+ (64-bit), PC or VPS
- MetaTrader 5 with the Telegram MT5 Copier EA, on the **same** computer and Windows user
- A Telegram account (no API key needed; the login is a QR code you scan with Telegram on your phone)
- Edge, Chrome or Firefox (Internet Explorer is not supported)

The MQL5 VPS rented inside the terminal is **not** enough – Unofficial Telegram Copier App for MT5 has to run next to the terminal on a full Windows machine or Windows VPS.

## First start

1. Start `TelegramMT5CopierApp-1.1.0-win-x64.exe`. Your browser opens the app page on `127.0.0.1` (only reachable from this computer).
2. On the card **Connect your Telegram account** choose **QR code**, press **Show QR code** and scan it in Telegram on your phone: *Settings → Devices → Link Desktop Device* (and enter your two-step password if you use one). Logging in with phone number and code is still possible.
3. Tick the channels to follow – leave **Dry run** on for every new channel.
4. In MT5, attach the Telegram MT5 Copier EA to one chart per account. Its panel shows **LISTENING**.
5. If nothing is copied, open **Diagnosis**: it checks the whole chain and names what is missing.

Full setup guide: see the Telegram MT5 Copier blog post on the author's MQL5 profile and the user manual.

### Run at log-on (VPS)

Task Scheduler → *Create Task* → trigger **At log on** → action: start `TelegramMT5CopierApp-1.1.0-win-x64.exe`. Enable automatic Windows log-on so the app and MT5 start again after a restart. Close Remote Desktop sessions instead of logging off.

## Privacy

- Your Telegram session (and, if you enter them, an AI key or a Discord bot token) is stored **encrypted for your Windows user** (DPAPI) in `%LOCALAPPDATA%\TelegramMT5Copier`.
- No server of the author in between, no telemetry, no licence check.
- The app connects to Telegram and checks GitHub once a day for a new version. Only if you switch them on: the AI provider you chose receives the text (or picture) of a message the built-in rules could not read; Discord is read through your own bot; TradingView alerts arrive through your own tunnel.
- The app reads only the chats you tick and never sends a message.

## Uninstall

Delete the EXE and the folder `%LOCALAPPDATA%\TelegramMT5Copier`. End the session in Telegram → *Settings → Devices* ("Unofficial Telegram Copier App for MT5"). Signal files in `%APPDATA%\MetaQuotes\Terminal\Common\Files\TelegramMT5Copier` can be deleted as well.

## Support

Questions and bug reports: via the Telegram MT5 Copier product page / comments on MQL5.

## Disclaimer

Trading forex and CFDs on margin carries a high risk of loss. Signals can be wrong; a signal copier executes what a channel writes, within your limits. Test every channel in dry run first. See [LICENSE.txt](LICENSE.txt).

© 2026 Pitt Petruschke (PiP)
