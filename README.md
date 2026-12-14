# chr-dd-image

> 镜像直链见 [Releases](https://github.com/li155135236/chr-dd-image/releases/latest)，匿名可下。

```
chr-v7.img.gz
sha256: 253048f8e7eea3211f2cecb2f0d4acf687b89809d7f58582ac8b07b1633cf869
```

# MikroTik CHR 7.25.3 — UEFI DD 镜像（DHCP 自动取址版）

`chr-v7.img.gz` — 解压后 128 MiB 裸盘镜像，可 DD 到任意 GPT+UEFI 云主机。

## 镜像内含

- RouterOS **7.25.3** (x86_64, CHR)
- **container 已激活**（`/system device-mode` → `container: yes`），`container-7.25.3.npk` 已装
- 分区 1 为 **FAT16 ESP**（UEFI 可引导，非官方原版 ext2）
- 开机脚本自动 **DHCP 取址**，接口名自适应（不绑死 etherN）
- DNS 兜底 `223.5.5.5, 1.1.1.1`

> **镜像内不含任何账号与密码。** 账号由刷机时的 `autorun.scr` 首启注入，
> 由 `chr-oneclick.sh` 现场指定或交互输入。用别人的镜像前请自己重刷一遍，
> 不要沿用镜像作者的任何凭据。

## 一键刷机（推荐）

在**另一台** Linux / WSL 上驱动，或在目标机自己身上跑本地模式：

```bash
curl -fsSL https://github.com/li155135236/chr-dd-image/releases/latest/download/chr-oneclick.sh -o /root/c.sh \
  && chmod +x /root/c.sh && /root/c.sh --ask
```

`--ask` 依次追问 RouterOS 新用户名（回车默认 `admin`）与新密码（必填、静默输入、不落命令行），
然后体检 → 下载镜像 → 注入账号/时区 → 重打包 → 建 initramfs → dd → sha256 回读校验 → 重启。

包装器版（远程驱动一台目标机）：

```bash
curl -fsSL https://github.com/li155135236/chr-dd-image/releases/latest/download/chr-1click.sh -o /root/c.sh \
  && chmod +x /root/c.sh && /root/c.sh TARGET --ask
```

## 写盘（手动，三选一）

### A. Rescue / Live 环境（最通用）

```bash
gunzip -c chr-v7.img.gz | dd of=/dev/vda bs=4M conv=fsync,notrunc
```

> `notrunc` 必须加。少了它 dd 会把盘截断成 128 MiB，云平台认不出盘。

### B. 云控制台挂载为数据盘

```bash
gunzip -c chr-v7.img.gz | dd of=/dev/vdb bs=4M conv=fsync,notrunc
```

写完在控制台把 vdb 换到系统盘位（或用平台"更换系统盘"功能指向它）。

### C. 只有 SSH 进现有 Linux（Debian/Ubuntu）

用上面的一键脚本，它会自动完成"塞进 initramfs → 重启时写盘 → 校验"整条链路：

```bash
/root/c.sh --ask
```

它在 `init-premount` 阶段（根文件系统尚未挂载）写盘并 sha256 校验，成功后 `sysrq-b` 硬重启。
**不要在活系统里直接 dd 自己的根盘** —— ext4 回写会把分区 2 写坏。

## 首启行为

1. 分区自动扩展到整块盘（20G / 40G 均可，实测 20G → 19.8 GiB 可用）
2. 等待 20 秒让接口枚举完成
3. 清空残留静态地址与默认路由 → 启动 DHCP 客户端
4. 按 `autorun.scr` 建号（已存在则改密码）、设时区
5. 启用 SSH，`autorun.scr` 自删

从重启到 SSH 可用约 **75 秒**（阿里云 ECS 实测）。
