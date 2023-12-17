# Task: Update ClamAV Signature Database

## Step 1

* Go to [http://www.clamav.net/downloads#otherversions](http://www.clamav.net/downloads#otherversions) and download the most recent version

## Step 2

* Copy the **clamav-<version>-win-x64-portable.zip**, to the Windows 10 **Downloads** folder and extract files from the ZIP file

## Step 3

* Rename the configuration files **clamd.conf.sample** and **freshclam.conf.sample** in the **Downloads\clamav\conf_examples** folder by removing .sample from the file names.

## Step 4

* Once the files are renamed, move **clamd.conf** and **freshclam.conf** to the parent folder. 

## Step 5

* Install **npp.7.8.4.Installer.exe**.

## Step 6

* Edit the two configuration files (**clamd.conf** and **freshclam.conf**) using Notepad++ or another editor

## Step 7

* The virus database must be updated. To do this, click in the search bar within the Windows taskbar, type **PowerShell**, right-click the PowerShell icon that appears, and select **Run as administrator**. Note the full path name for ClamAV in your **Downloads** directory. Switch to this directory by issuing the **cd** command in PowerShell and running **.\freshclam**