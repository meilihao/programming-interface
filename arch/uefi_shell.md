# uefi_shell
## 命令
- 检查 NVRAM 启动顺序: bcfg boot dump -v
- 添加启动项: bcfg boot add 0 FS0:\EFI\BOOT\BOOTX64.EFI "My Loader"
- 翻页: PU/PD