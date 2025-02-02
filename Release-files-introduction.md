## 发布文件介绍 (v7.x)


### Windows

1. `Windows` 发布包中含部分 Core 文件（`Xray`，`sing-box`, `mihomo`）
2. `zip`格式包为便携版，解压缩到文件夹后直接可以运行，存储文件位置为本文件夹；可以复制多份互相独立
3. 支持的系统版本 
   ``` 
   Windows 10+ 
   ```

#### Windows x64

- `v2rayN-windows-64.zip`  需要安装 [Microsoft .NET 8.0 Desktop Runtime] 
- `v2rayN-windows-64-SelfContained.zip`  
- 其他 Core 你可以从[这里](https://github.com/2dust/v2rayN-core-bin/blob/master/v2rayN-windows-64-other-bins.zip)下载后放入 bin 文件夹

#### Windows arm64

- `v2rayN-windows-arm64.zip` 需要安装 [Microsoft .NET 8.0 Desktop Runtime]


### Linux

1. `Linux` 发布包中含部分 Core 文件（`Xray`，`sing-box`, `mihomo`）
1. `zip`格式包为便携版，解压缩到文件夹后直接可以运行，存储文件位置为本文件夹；可以复制多份互相独立
1. 非`zip`格式包为安装版，存储文件位置为系统规定的用户文件中
2. 支持的发行版
    ```
    Debian 9+
    Ubuntu 16.04+
    Fedora 30+
    ```

#### Linux x64

- `v2rayN-linux-64.zip`  执行： `chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-linux-64.deb`  安装：`sudo dpkg -i v2rayN-linux-64.deb`

#### Linux arm64

- `v2rayN-linux-arm64.zip`  执行： `chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-linux-arm64.deb`  安装：`sudo dpkg -i v2rayN-linux-arm64.deb`


### macOS

1. `macOS` 发布包中含部分 Core 文件（`Xray`，`sing-box`, `mihomo`）
1. `zip`格式包为便携版，解压缩到文件夹后直接可以运行，存储文件位置为本文件夹；可以复制多份互相独立
1. 非`zip`格式包为安装版，存储文件位置为系统规定的用户文件中
2. 支持的系统版本
    ```
    macOS 11+
    ```

#### macOS x64

- `v2rayN-macos-64.zip`  执行：`chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-macos-64.dmg`  安装后需要运行：`xattr -cr /Applications/v2rayN.app`

#### macOS arm64

- `v2rayN-macos-arm64.zip`  执行：`chmod +x v2rayN` 普通用户运行 `./v2rayN` 
- `v2rayN-macos-arm64.dmg`  安装后需要运行：`xattr -cr /Applications/v2rayN.app`