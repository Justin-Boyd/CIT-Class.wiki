# Task: Update an Allow list in a ClamAV Database

## Step 1

* Verify that you have the file eicar.com in your Downloads folder. If not, repeat step 7 of task 2, and step 6 of task 3 from lab L1.

## Step 2

* In your Windows 10 VM, search for Windows PowerShell in the search bar and run it as an administrator.

## Step 3

* Click Yes for the request to make changes.

## Step 4

* Use the command cd C:\Users\<user>\Downloads\clamav-0.102.2-win-x86- portable\ to navigate to the ClamAV directory.

## Step 5

* Use the command .\clamscan.exe -v ..\eicar.com to scan the file eicar.com.
* Note that it marks the file as infected.

## Step 6

* Use the command .\sigtool.exe --md5 ..\eicar.com to generate an MD5 hash value of the file eicar.com.

## Step 7

* Copy the output of the command by selecting it and right-clicking it.

## Step 8

* Run Notepad++ and paste the copied content by pressing Ctrl + v.

## Step 9

* Click File and select Save as.

## Step 10

* Navigate to the database folder in the ClamAV folder and save the file with the name eicar.fp.

## Step 11

* Perform a scan on the file eicar.com again using the following command:

```
.\clamscan.exe -v ..\eicar.com
```

* Note that this time the file isn’t marked as infected.