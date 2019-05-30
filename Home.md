Welcome to the reHackable scripts wiki!

## Overview

The reHackable scripts repository provides a set of bash scripts primarily aimed to increase productivity for Linux and OSX enthusiasts that own a reMarkable tablet.

The repository provides a broad range of scripts, ranging from simple patchers meant to fix obnoxious little flaws, all the way to push and pull scripts that can transfer documents from- and to the reMarkable from the bash command line.

## Host scripts
Host scripts are meant to be executed on the host device and will frequently require a connection the device either locally via USB, or wirelessly via SSH.

- [rezone.sh](rezone.sh)
- [repush.sh](repush.sh)
- [repull.sh](repull.sh)
- [retext.sh](retext.sh)
- [reclean.sh](reclean.sh)
- [resnap.sh](resnap.sh)
- [webui_invincibility.sh](webui_invincibility.sh)

## Troubleshooting

### The WiFi switch in the settings menu is unresponsive!
This issue is likely a result of a premature script end. To fix this, simply unblock the wireless device using `rfkill`.

```bash
$ ssh root@10.11.99.1
ｒｅＭａｒｋａｂｌｅ
╺━┓┏━╸┏━┓┏━┓   ┏━╸┏━┓┏━┓╻ ╻╻╺┳╸┏━┓┏━┓
┏━┛┣╸ ┣┳┛┃ ┃   ┃╺┓┣┳┛┣━┫┃┏┛┃ ┃ ┣━┫┗━┓
┗━╸┗━╸╹┗╸┗━┛   ┗━┛╹┗╸╹ ╹┗┛ ╹ ╹ ╹ ╹┗━┛
remarkable: ~/ rfkill unblock 0
```

Then restart xochitl, or simply reboot the device
```bash
remarkable: ~/ systemctl restart xochitl
```