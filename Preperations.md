To be able index files you need set up environment variables and executables. Here is preparation check list:

1. Run PowerShell command Add-WindowsFeature Desktop-Experience
1. Install ImageMagick-6.9.3-Q16 or higher version
1. Install Tesseract-OCR-3.02, GHostScript gs9.18 or latest versions
1. Install DocumentFormat.OpenXml, OfficeFileConverter, b2xtranslator, itextsharp
1. Configure OfficeFileConverter here C:\Search\Tools\Binn\OfficeFileConverter\Tools\ofc.ini 
 - LogDestinationPath= <$env:LOG_DIR>
 - fldr=C:\Search\Temp\OfficeFileConverter\Input
 - SourcePathTemplate=\*\\\*\\\*\\\*\\\*\\
 - DestinationPathTemplate=C:\Search\Temp\OfficeFileConverter\Output
1. Configure Azure (optional):
        Entity Recognition web services and keys
        Search Services and keys
1. To avoid 3rd party tools popup error dialogue, disable [Problem Reporting Setting](http://smallbusiness.chron.com/stop-werfaultexe-56154.html):
 - Click the "Action Center" icon, which looks like a flag, in the Windows 7 system tray on the taskbar.
 - Click "Open Action Center."
 - Click "Change Action Center Settings."
 - Click "Problem Reporting Settings."
 - Select the "Never Check for Solutions" option. This will disable Windows Error Reporting.
 - Click the "OK" button.
 - Restart your computer to enable the new settings.! ![](https://github.com/banban/OhMySearch/blob/master/BackEnd/ConfigureActionCenter.png)
1. Install PowerShell Image module from [here](https://gallery.technet.microsoft.com/scriptcenter/PowerShell-Image-module-caa4405a) to here: $env:PSModulePath -> C:\Program Files\WindowsPowerShell\Modules\Image

Elastic Search stack of products can be configured using [setup.ps1](https://github.com/banban/OhMySearch/blob/master/BackEnd/Setup.ps1). That file allows to:
 
1. Download current version of binaries
1. Setup environment variables
1. Configure some key settings and plugins

The script is provided as a example and should be customized based on your vision