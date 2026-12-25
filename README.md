# WOL Manager for Synology DSM

DSM 7 native SPK package for waking devices on the local network. No Docker, no extra runtime on the NAS.

## Language / 语言

- [中文文档](docs/README.md)
- [English documentation](docs/README.en.md)

## Documentation

Documents are organized by feature:

- [套件使用](docs/套件使用/README.md) / [Package Usage](docs/套件使用/README.en.md)
- [DSM 集成与安装](docs/DSM集成与安装/README.md) / [DSM Integration and Installation](docs/DSM集成与安装/README.en.md)
- [设备管理](docs/设备管理/README.md) / [Device Management](docs/设备管理/README.en.md)
- [开发与打包](docs/开发与打包/README.md) / [Development and Packaging](docs/开发与打包/README.en.md)
- [故障排查](docs/故障排查/README.md) / [Troubleshooting](docs/故障排查/README.en.md)

## Build

```sh
./build.sh
```

Each build produces three packages. For DS218j (Armada 38x), use the ARMv7 package.

```text
build/<package>-<version>-x86_64.spk
build/<package>-<version>-aarch64.spk
build/<package>-<version>-armv7.spk
```

`<package>` 和 `<version>` 均从 [`synology/INFO`](synology/INFO) 读取。Windows 可在 PowerShell 中运行 `./build.ps1`。
