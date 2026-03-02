## How to check version of Windows install media iso
- Mount iso file
- `dism /Get-Imageinfo /ImageFile:<Mounted drive letter>:\sources\install.<"esd" or "wim" depending on iso type> /index:1`
- Feature Updates, tell 24H2 or 25H2:  
  `Version : 10.0.<26200>`
- OS Builds number, tell KB number like December 9, 2025—KB5072033 (OS Builds 26200.7462 and 26100.7462)  
  `ServicePack Build : <7462>`
- Combine together to know Windows version of this iso file: `26200.7642`

## Where to get certain version of Windows
- Microsoft has a page that lists Windows build number [windows-11-version-24h2-update-history](https://support.microsoft.com/en-us/topic/windows-11-version-24h2-update-history-0929c747-1815-4543-8461-0160d16f15e5)
- On the page looking for `OS Build <version number>`, like 26100.2033
- Find build number in this website https://files.rg-adguard.net/version/f0bd8307-d897-ef77-dbd6-216fefbe94c5
- Follow instructions on page to download file
- Try mount the iso in system and run `setup.exe` directly to see if you can downgrade without reinstall
- If downgrade in-place upgrade failed, no choice but have to reinstall
- Set Windows Update group policy `Configure Automatic Updates` to `2 - Notify for download and auto install`  
to prevent unexpected version number change  
Next time remember to backup system partition before click on the cursed `Download & install all` button in Windows Update  
Use `Backup and Restore (Windows 7)`, `Create a system image`  
or `export virtual machine` to somewhere in case GPU Partition virtual machine doesn't support checkpoint