# Welcome to the EventsExpress wiki!
*****************************
## step 0: Software requirements

- MS Visual Studio (2017 or later)
  https://visualstudio.microsoft.com/ru/downloads
- .NET Core SDK (v 2.1.607)
  https://dotnet.microsoft.com/download/dotnet-core/2.1
- NodeJS (v 12.13.1 LTS or later) 
  https://nodejs.org

## step 1: Clone repository

- git clone https://github.com/sand0/EventsExpress.git
- then checkout to develop branch

## step 2: Prepare project

- go to 'solution explorer' -> 
	'EventExpress' project -> 
	right-click -> 
	Properties -> 
	Build -> 
	go to 'Output' section
- uncheck checkbox 'XML documentation file' and then check it again
- go to 'solution explorer' -> 
	'EventExpress' project -> 
	right-click -> 
	Properties -> 
	Debug ->
	go to 'Web server settings' section
- make sure that 'Enable SSL' is checked
- make sгre that  URL near is 'https://localhost:44376/'*
* otherwise go to appsettings.json and change value for 'Port' in 'HostSettings' section 
- press Ctrl+Shift+S for save all
- press Ctrl+Shift+B or Build -> Build Solution
- wait until process completed


## step 4: Start project
- make sure that EventsExpress chosen as startup project
- click 'down-arrow' near 'IIS Express' button and then chose your web browser
- click Ctrl+F5 to start project

## step 5: Enjoy testing and developing

