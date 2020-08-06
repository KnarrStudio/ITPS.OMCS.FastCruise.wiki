## Edit the Variables
These are the primary variables that you would need to modify to make the script work in your location.

### Software Checks
This captures the versions of the software you select.  This uses the [Get-InstalledSoftware](https://github.com/KnarrStudio/ITPS.OMCS.Tools/blob/master/Scripts/Get-InstalledSoftware.ps1) script.  
The parameters that are passed to the script are:
- SoftwareName - Used to select the software you want to investigate
- SortList - Used to sort the output, but in this script it is used to select the versions 

Use the ` $SoftwareChecks ` variable to select the software you want to check.  The format is a nested Array.
``` PowerShell 
$SoftwareChecks = @(@('Adobe', 'Version'), @( 'Mozilla Firefox', 'Version'))  
```

The JSON file is used to create a meaningful selection of department, building and rooms.  
``` PowerShell 
$jsonFilePath = '..\ConfigFiles\computerlocation.json' 
```

## Edit the splats 
To customize the script.  
_As I am writing this, I realize that the application test, will have to be edited in the script.  I think we are going to have to rewrite this section of the script to loop through a list.  Right now each App has to be called._

``` PowerShell 
$FastCruiseSplat = @{
  FastCruiseReportPath = 'C:\temp\Report'
  FastCruiseFile       = 'FastCruise.csv'
  Verbose              = $true
}
$PDFApplicationTestSplat = @{
  TestFile    = '\\Server\Share\FastCruiseTestFile.pdf'
  TestProgram = "${env:ProgramFiles(x86)}\Adobe\Acrobat 2015\Acrobat\Acrobat.exe"
  ProcessName = 'Acrobat'
}
$WordpadApplicationTestSplat = @{
    TestFile    = "$env:windir\DtcInstall.log"
    TestProgram = "$env:ProgramFiles\Windows NT\Accessories\wordpad.exe"
    ProcessName = 'wordpad'
    }
```