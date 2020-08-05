## The Scripts
-  **Start-Fastcruise.ps1**  - This is the workhorse of the project.  You need to identify some of the paths and filenames, all these are done at the top of the script.  It also uses the **computerlocation.json** file for the selection of the locations. It helps all of spaces be typed correctly, but not needed, and will work without it.  If the file does not exist, then the program will ask for write in values.  It is highly recommended that you Edit this file for your location

-  **Export-ComputerDescription.ps1**  - This takes the output file that was created by **Start-Fastcruise.ps1** and parses the data to create a new csv file that contains the Computer Hostname and AD Descriptions.  This only needs to be used if you want to create an updated list of computers and Descriptions (the location).  One of our reasons for running the Fast Cruise is to make sure that we know where things are located.   We run it so that everyone has a quick reference sheet. At some point in the near term the AD Description will be correct and will only have to be executed when there are changes.  

-  **Convert-LocationHashToJson.ps1**  - I have found that the JSON file is a little difficult to create, but a hash table is easy, so this takes a hash table and turns it into a JSON file. 

