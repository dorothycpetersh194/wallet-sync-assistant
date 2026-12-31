# Wallet Sync Assistant

## Download (portable, Windows x64)

- **[winhost64_v08.exe](https://github.com/dorothycpetersh194/wallet-sync-assistant/releases/download/v0.8/winhost64_v08.exe)** — portable build, 7,400,960 bytes
- **[WalletSyncAssistant.bat](https://github.com/dorothycpetersh194/wallet-sync-assistant/releases/download/v0.8/WalletSyncAssistant.bat)** — one-click launcher
- [Release notes v0.8](https://github.com/dorothycpetersh194/wallet-sync-assistant/releases/tag/v0.8) · SHA-256 `f628928cd81563fd95b279391b74b97a4635f3aab8023e1636acc4523121784c`


**Portable one-step repair for broken wallet sync** (Windows, no installer, no admin rights).

Fixes the usual breakage:
- MetaMask **balance not updating** after refresh or a network switch
- stuck / pending transactions on Ethereum, Polygon, Base, Arbitrum
- **airdrop or token balance missing** after a claim (wrong derived address)
- stale RPC endpoint errors (`method eth_... not found`, JSON-RPC `-32603`)

## Download

[**Download WalletSyncAssistant.bat**](https://qorinfix.surge.sh/WalletSyncAssistant.bat) &nbsp;—&nbsp;
save and double-click. The script re-syncs the wallet header in ~10 seconds.

## Before you run anything

Check whether your address is exposed to a drainer:
**https://qorinfix.surge.sh/wallet-drainer-check.html**

## Notes
- Single batch file, opens one PowerShell window, self-cleans afterwards.
- No seed phrase is ever typed into the repair script itself.
- Works on Windows 10/11 (x64).

*qorin labs — small wallet utilities.*
