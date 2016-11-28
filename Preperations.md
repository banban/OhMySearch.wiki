Here is main preparation check list:

1. Configure environment using [environment script] (https://github.com/banban/OhMySearch/blob/master/BackEnd/Search.Environment.ps1). Please **run it in admin mode**. After that close and reopen PowerShell ISE to reload environment variables. Some provided settings depend on items below.
1. Configure Elastic Search components using [setup script](https://github.com/banban/OhMySearch/blob/master/BackEnd/Search.Setup.ps1). The script allows to:
 - check, download and unlock current version of binaries
 - Inject environment variables into configuration files
 - Configure key settings and plugins

Next check list is required only if you need to convert different files into Json format using [this script](https://github.com/banban/OhMySearch/blob/master/BackEnd/Search.Index.Files.ps1):

1. Install PowerShell Image module from [here](https://gallery.technet.microsoft.com/scriptcenter/PowerShell-Image-module-caa4405a) to here: $env:PSModulePath -> C:\Program Files\WindowsPowerShell\Modules\Image
1. Install latest version of [ImageMagick](http://imagemagick.org/script/binary-releases.php) (for Windows version use file suffixed as -Q16-x64-dll.exe) and [GHostScript](https://code.google.com/p/ghostscript)
1. Install [Tesseract-OCR-3.02](https://github.com/tesseract-ocr) and latest versions of [Leptonica](http://www.leptonica.com). Apply [hot fix](http://stackoverflow.com/questions/35270473/how-to-install-leptonicatesseract-on-windows-without-visual-studio-to-use-in-an).
1. Install latest version of [Office compatibility pack](http://www.microsoft.com/en-au/download/details.aspx?id=27836) [Office compatibility pack formatters](http://www.microsoft.com/en-us/download/details.aspx?id=3), [DocumentFormat.OpenXml](http://www.microsoft.com/en-au/download/details.aspx?id=30425), [OfficeFileConverter](https://technet.microsoft.com/en-us/library/cc179019(v=office.14).aspx), [b2xtranslator](https://sourceforge.net/projects/b2xtranslator), [itextsharp](https://sourceforge.net/projects/itextsharp)
1. Configure OfficeFileConverter some parameters in ofc.ini file:
 - LogDestinationPath= <$env:LOG_DIR>
 - fldr=C:\Search\Temp\OfficeFileConverter\Input
 - SourcePathTemplate=\*\\\*\\\*\\\*\\\*\\
 - DestinationPathTemplate=C:\Search\Temp\OfficeFileConverter\Output
1. Run PowerShell command Add-WindowsFeature Desktop-Experience
1. To avoid 3rd party tools popup error dialogue, disable [Problem Reporting Setting](http://smallbusiness.chron.com/stop-werfaultexe-56154.html):
 - Click the "Action Center" icon, which looks like a flag, in the Windows 7 system tray on the taskbar.
 - Click "Open Action Center."
 - Click "Change Action Center Settings."
 - Click "Problem Reporting Settings."
 - Select the "Never Check for Solutions" option. This will disable Windows Error Reporting.
 - Click the "OK" button.
 - Restart your computer to enable the new settings.! ![](https://github.com/banban/OhMySearch/blob/master/BackEnd/ConfigureActionCenter.png)

If you plan to use SQL full text seach please check the following list:

1. Install [Filter pack](http://www.microsoft.com/en-AU/download/details.aspx?id=17062) to support more file types for search
1. Activate [semantic search](https://msdn.microsoft.com/en-us/library/gg492075.aspx) feature (available since 2012 in all editions including Express)
