# Installing [Nerd Fonts](https://www.nerdfonts.com/#home)
You have to install Nerd Font to see all icons properly. (Statusline icons, bufferline icons, Dashboard icons etc.)  
## `First option: installing with choco package manager`
### Installing [`choco`](https://chocolatey.org) 
1. Open **Powershell** and run `Get-ExecutionPolicy`. If it returns `Restricted`, then run `Set-ExecutionPolicy AllSigned` or `Set-ExecutionPolicy Bypass -Scope Process`.
2. Install `choco` by running this command:  
```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```
### Installing a `nerd font`
I decided to use *Hack* font by default, but you can install any font you want. See [this](https://community.chocolatey.org/packages?q=nerd-fonts).  
Open Cmd **as Administrator** and run this command:
```powershell
choco install nerd-fonts-hack
```
# Setting up config
## Installing [`packer.nvim`](https://github.com/wbthomason/packer.nvim)
1. If you are using Windows 10+, enable [**Developer mode**](https://github.com/wbthomason/packer.nvim#requirements).  
See this guide:  
https://learn.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development  
Or this:  
https://www.wikihow.com/Enable-Developer-Mode-in-Windows-10
2. Open **Powershell** and run:
```powershell
git clone https://github.com/wbthomason/packer.nvim "$env:LOCALAPPDATA\nvim-data\site\pack\packer\start\packer.nvim"
```
