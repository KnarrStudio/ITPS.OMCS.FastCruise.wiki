## Edit the Variables
These are the primary variables that you would need to modify to make the script work in your location.

##i# Software Checks
This captures the versions of the software you select.  This uses the [Get-InstalledSoftware](https://github.com/KnarrStudio/ITPS.OMCS.Tools/blob/master/Scripts/Get-InstalledSoftware.ps1) script.  The parameters that are passed to the script are:
- SoftwareName - Used to select the software you want to investigate
- SortList - Used to sort the output.  In this case it is used to select the versions, but can also be sort by **_InstallDate_** or **_Name_**
- 

$SoftwareChecks = @(@('Adobe', 'Version'), @( 'Mozilla Firefox', 'Version'), @('McAfee Agent', 'Version')) #,@('VMware','Version'))

$jsonFilePath = '..\ConfigFiles\computerlocation.json' 

## Edit the splats to customize the script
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
$PowerPointApplicationTestSplat = @{
  TestFile    = '\\Server\Share\FastCruiseTestFile.pptx'
  TestProgram = "${env:ProgramFiles(x86)}\Microsoft Office\Office16\POWERPNT.EXE"
  ProcessName = 'POWERPNT'
}
<#$WordpadApplicationTestSplat = @{
    TestFile    = "$env:windir\DtcInstall.log"
    TestProgram = "$env:ProgramFiles\Windows NT\Accessories\wordpad.exe"
    ProcessName = 'wordpad'
    }
#>