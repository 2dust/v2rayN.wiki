## 发布文件介绍 (v7.x)

## 说明
1. 独立包：不需要安装[Microsoft .NET 8.0 Desktop Runtime]
1. 非独立包：需要安装[Microsoft .NET 8.0 Desktop Runtime]
1. `Windows` 发布包中含所有Core文件
1. `Linux` 和 `macOS` 发布包中含部分Core文件（`Xray`，`sing-box`, `mihomo`）,且全部是独立包
1. `zip`格式包为便携版，解压缩到文件夹后直接可以运行，存储文件位置为本文件夹；可以复制多份互相独立
1. 非`zip`格式包为安装版，存储文件位置为系统规定的用户文件中

### Windows x64
- `v2rayN-windows-64.zip`  非独立包 
- `v2rayN-windows-64-SelfContained.zip`  独立包

### Windows arm64
- `v2rayN-windows-arm64.zip` 非独立包

### 支持的Windows 版本
```
Windows 10+
```

### Linux x64
- `v2rayN-linux-64.zip`  执行： `chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-linux-64.deb`  安装：`sudo dpkg -i v2rayN-linux-64.deb`

### Linux arm64
- `v2rayN-linux-arm64.zip`  执行： `chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-linux-arm64.deb`  安装：`sudo dpkg -i v2rayN-linux-arm64.deb`

### 支持的Linux发行版
```
Debian 9+
Ubuntu 16.04+
Fedora 30+
```

### macOS x64
- `v2rayN-macos-64.zip`  执行：`chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-macos-64.dmg`  安装后需要运行：`xattr -cr /Applications/v2rayN.app`

### macOS arm64
- `v2rayN-macos-arm64.zip`  执行：`chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-macos-arm64.dmg`  安装后需要运行：`xattr -cr /Applications/v2rayN.app`

### 支持的macOS 版本
```
macOS 11+
```