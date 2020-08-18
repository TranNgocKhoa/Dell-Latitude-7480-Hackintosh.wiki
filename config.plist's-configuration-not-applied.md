If you removed `-v` flag in config.plist but when you boot your OS, it still show a wall of text. Maybe you should clear NVRAM. Execute this command in your terminal:

```shell
sudo nvram -c
```

Although it throws an error but just ignore and reboot.

What is NVRAM: https://support.apple.com/en-us/HT204063