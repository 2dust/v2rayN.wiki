## 发布文件介绍 (v7.x)

## 说明
1. 独立包：不需要安装[Microsoft .NET 8.0 Desktop Runtime]
1. 非独立包：需要安装[Microsoft .NET 8.0 Desktop Runtime]
1. 第一次下载了`不包含Core文件`的包安装后，
从[这里](https://github.com/2dust/v2rayN-core-bin)拷贝相同系统架构的`bin文件夹`放入`存储所在位置`
（运行后点击菜单可`打开存储所在位置`）
### Windows x64
- `v2rayN-windows-64-With-Core.zip`  包含所有Core文件，如您第一次使用请下载此包；非独立包
- `v2rayN-windows-64.zip`  不包含Core文件；非独立包
- `v2rayN-windows-64-SelfContained-With-Core.7z`，包含所有Core文件；独立包
- `v2rayN-windows-64-SelfContained.zip`，不包含Core文件；独立包

### Windows arm64
- `v2rayN-windows-arm64.zip` 不包含Core文件；非独立包

### Linux x64
- `v2rayN-linux-64.zip`  包含部分Core文件；独立包； `chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-linux-64.deb`  不包含Core文件；安装：`sudo dpkg -i v2rayN-linux-64.deb`

### Linux arm64
- `v2rayN-linux-arm64.zip`  包含部分Core文件；独立包； `chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-linux-arm64.deb`  不包含Core文件；安装：`sudo dpkg -i v2rayN-linux-arm64.deb`
### 支持的Linux发行版
```
Debian 9+
Ubuntu 16.04+
Fedora 30+
```

### macOS x64
- `v2rayN-macos-64.zip`  包含部分Core文件；独立包； `chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-macos-64.dmg`  不包含Core文件；安装后需要运行：`xattr -cr /Applications/v2rayN.app`

### macOS arm64
- `v2rayN-macos-arm64.zip`  包含部分Core文件；独立包； `chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-macos-arm64.dmg`  不包含Core文件；安装后需要运行：`xattr -cr /Applications/v2rayN.app`
### 支持的macOS 版本
```
macOS 11+
```