# HyperDesk

Desktop AI coding workbench. [View all releases →](https://github.com/hyper63/hyperdesk/releases)

## Download (Windows)

1. Go to [Latest Release](https://github.com/hyper63/hyperdesk/releases/latest)
2. Download `HyperDesk-Setup-X.X.X.exe`
3. Run the installer

## Windows SmartScreen

Since this app isn't code-signed, Windows will show a **SmartScreen warning** on first run:

1. Click **More info**
2. Click **Run anyway**

This is normal. The checksums file in each release lets you verify the download:

```powershell
# Download checksums.sha256 from the release page, then:
$hash = (Get-FileHash -Algorithm SHA256 .\HyperDesk-Setup-X.X.X.exe).Hash
findstr $hash checksums.sha256
```

## Auto-Updates

HyperDesk checks for updates on launch. When a new version is available, it downloads and installs automatically.

---

Source code is private. Report issues [here](https://github.com/hyper63/hyperdesk/issues).