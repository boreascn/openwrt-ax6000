# AX6000 固件自动编译

Xiaomi Redmi Router AX6000（ubootmod）ImmortalWrt 自动编译。

## 固件下载

- 网页打开 [Releases](https://github.com/boreascn/openwrt-ax6000/releases)，下载最新的 `*-AX6000-sysupgrade.bin`。
- 路由器上一条命令下载最新固件到 `/tmp/ax6000-sysupgrade.bin`：

```sh
cd /tmp
ASSET=$(curl -fsSL https://api.github.com/repos/boreascn/openwrt-ax6000/releases/latest \
  | sed -n 's/.*"name": "\([^"]*-AX6000-sysupgrade\.bin\)".*/\1/p' | head -1)
wget -O ax6000-sysupgrade.bin \
  "https://github.com/boreascn/openwrt-ax6000/releases/latest/download/$ASSET"
```

下载后在 LuCI 网页「系统 → 备份与升级 → 上传固件」选择该文件升级。

## 编译

- 定时：每周六北京时间 09:00（UTC 周六 01:00）自动编译。
- 手动：GitHub 页面「Actions → 编译 AX6000 固件 → Run workflow」。
- 自动保留最近 4 个 Release（约一个月）。

## 文件说明

- `.github/workflows/firmware.yml`：极简单工作流，clone 源码 → feeds → seed → make → 发 Release → 清理旧版。
- `build/Mt798x/seed/ax6000`：编译配置（192.168.16.1、argon 2.4.3、mihomo-meta/nikki/lucky/easytier 等）。
- `build/Mt798x/diy-part.sh`：原模板脚本，保留作参考（极简 workflow 不使用）。

## 源码

`padavanonly/immortalwrt-mt798x-24.10`，分支 `openwrt-24.10-6.6`。
