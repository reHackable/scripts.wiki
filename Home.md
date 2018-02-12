This repository contains a set of bash scripts that may enhance your reMarkable experience

## Host
All scripts that fall under this category are host-sided scripts. In other words, these scripts are executed on your PC, not your reMarkable. Host scripts will however in most cases require connection to your reMarkable, either trough USB or Wireless.

- [rezone.sh](rezone.sh)
- [repush.sh](repush.sh)
- [repull.sh](repull.sh)
- [retext.sh](retext.sh)
- [clean.sh](clean.sh)

## Troubleshooting

### The WiFi switch in the settings menu is unresponsive!
This issue should not occur in first place and is likely a result of a premature script end. To fix this, simply unblock the wireless device using `rfkill`.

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

Now the wireless switch should be fully responsive again!