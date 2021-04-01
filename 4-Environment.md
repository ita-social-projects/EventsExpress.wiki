# Welcome to the EventsExpress wiki!
*****************************
## step 0: Software requirements

- MS Visual Studio (2017 or later)
  https://visualstudio.microsoft.com/ru/downloads
- .NET Core SDK (v 3.1.403)
  https://dotnet.microsoft.com/download/dotnet-core/3.1
- NodeJS (v 12.13.1 LTS or later) 
  https://nodejs.org
- Azure Storage Emulator (v 5 or later)
  https://go.microsoft.com/fwlink/?linkid=717179&clcid=0x409

## step 1: Clone repository

- git clone https://github.com/sand0/EventsExpress.git
- then checkout to develop branch

## step 2: Prepare project

- choose EventsExpress as startup project
![EventsExpress  as startup project](https://i.ibb.co/TtFNTmh/Screenshot-23.png)
- choose IIS Express profile for Windows and EventsExpress otherwise
![choose profile](https://i.ibb.co/r0vFHbv/Screenshot-24.png)
- start Azure Storage Emulator with Start menu -> Azure Storage Emulator
- press Ctrl+Shift+B or Build -> Build Solution
- wait until process completed

## step 3: Start project
- click Ctrl+F5 to start project without debugging or F5 otherwise
  (you can use command Debug -> Start Debugging / Start Without Debugging)

## step 4: Enjoy testing and developing

