# WORK IN PROGRESS

Oxide is a server that communicates with the Client to load in and allow you to play. This will start out with the Client (which you must already have), and then go through the Oxide server requirements and installation. We will be using Git for easy updating when new releases of Oxide come out.

# Client Setup
NOTE: We recommend making a backup of your client before making changes.
1. Manifest CRC
If your client does not have a manifest.crc file, you will want to create it, and then find your clients manifest CRC value. To do this, go to your Client directory, and locate the Assets_Manifest.txt file. Go to [SimplyCalc](https://simplycalc.com/crc32-file.php), and where it says Data File, upload the Assets_Manifest.txt file. Copy the result decimal value, and paste that into the manifest.crc file.

2. Client Config INI file
You will also need to modify your ClientConfig.ini file to point where Assets are located. Edit this file and look for the [AssetDelivery] Section. Where it says `IndirectServerAddress`, replace the URL with `file://./`. It should look something like the following:
```
[AssetDelivery]
IndirectEnabled=1
IndirectServerAddress=file://./
TctServerAddress=http://ccg.patch.station.sony.com/patch/clonewarstcg/live/client/
```

You can then proceed to setting up the Oxide Server

***
# Oxide Setup
## Prerequisites
Download and install [Microsoft Visual Studio C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
- When running the installer, you will be prompted to select a workload. Select Desktop development with C++.

Download and install [Rust](https://www.rust-lang.org/learn/get-started).
- Download the edition for your Operating System (likely Windows 64-Bit).
- Run the installer

### Optional (but recommended)
Download and install [Git](https://git-scm.com/)
- Run the installer with default options

### TODO
