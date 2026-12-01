# inkmemoir releases

inkmemoir is a writing app that labels every word with who wrote it.

This repository holds only the Windows installers and the update file the app checks. It holds no source code.

## Install
1. Open **Releases** on the right and download `inkmemoir_<version>_x64-setup.exe`.
2. Run it. No administrator rights are needed.
3. Windows may say "Windows protected your PC" because the installer is not code-signed yet. Click **More info**, then **Run anyway**.

## Updates
The installed app checks this repository once at start. Each update is signed, and the app refuses any download whose signature does not match.
