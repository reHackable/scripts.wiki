> [Source](https://github.com/reHackable/scripts/blob/master/host/repull.sh)

> Note: In order for this script to work, the reMarkable web interface must be enabled first under `device settings > storage`

A host sided script that can download one or more documents from the reMarkable via the web client. Files can be downloaded trough USB, as well as remotely trough the `-r` option

### Dependencies
In order for this script to function as intended, the following software must be available on the host machine

- [cURL](https://curl.haxx.se/)
- [ssh](https://www.openssh.com/)
- [nc](https://en.wikipedia.org/wiki/Netcat)

### Usage:
```
repull: No document names provided
Usage: repull.sh [-o out] [-r ip] [-p port] docname1 [docname2 ...]

Options:
-o                      Output file or directory
-r                      Pull remotely via ssh tunneling
-r                      Pull remotely via ssh tunneling
-p                      If -r has been given, this option defines port to which the webui will be tunneled (default 9000)

If multiple documents share the same name, the script will prompt you
to select one or more documents from a list that is sorted by modification
date. The first list entry represents the most recently updated document.
```

### Example:
Download a document that goes by the name of test1 while the device is connected trough USB
```sh
$ bash repull.sh /test1
```
The output will either be a PDF or a EPUB, depending on the document type

Download test1 and /myfolder/test2 remotely. This example assumes the devices network ip is `10.0.0.43`.
```sh
$ bash repull.sh -r 10.0.0.43 /test1 /myfolder/test2
```

### Usage Guide
This guide attempts to describe an typical execution of this script

#### 1. Downloading/Installing the script
To download this script, we'll be using `wget`, a application present on most bash compatible systems by default
```
wget https://github.com/reHackable/scripts/raw/master/host/repull.sh
```

From here on, you may opt to copy the script to a path defined in the `$PATH` variable so that it can be executed directly from the terminal

#### 2. Executing the script
> It is important to note, that the device must remain unlocked until the script has completed

In this scenario we're going to remotely download `/Test/test`. For the sake of simplicity, we'll assume that the LAN ip of our device is `192.168.42.255`.

> Note: Downloading may take significantly longer than uploading

```
bash repull.sh -r 192.168.42.255 /Test/test

Attempting to establish connection with the device...
Successfully established connection, please do not lock your device until the script has completed!
repull: Checking device for documents...
Searching for /Library/CS/Embedded Systems/Test...
Document found!
Downloading...
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 17.2M  100 17.2M    0     0   288k      0  0:01:01  0:01:01 --:--:-- 4717k
Test.pdf: Success
Exit request sent.
```

#### 3. Done
The document should now appear on your host machine