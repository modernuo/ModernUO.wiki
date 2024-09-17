## Getting Started
- Install prerequisite [requirements](https://github.com/modernuo/ModernUO/wiki/Requirements)
- Clone this repository (or download the [latest](https://github.com/modernuo/ModernUO/archive/refs/heads/main.zip)):
  - `git clone https://github.com/modernuo/ModernUO.git`
- Open `ModernUO.sln` to start developing

## Building/Publishing
- Run `./publish.cmd [release|debug (default: release)] [os] [arch (default: x64)]`
  - `os` - [Supported operating systems](https://github.com/dotnet/core/blob/main/release-notes/7.0/supported-os.md)
    - `win` - Windows 10/11/2019/2022
    - `osx` - MacOS 12/13/14 (Sonoma, Big Sur, Monterey)
    - `linux` - Linux
  - `arch`
    - `x64` - Intel 64-bit
    - `arm64` - ARM 64-bit (Windows Arm64 not supported)

## Linux Prerequisites
### Fedora, CentOS, RHEL, etc
```shell
dnf upgrade --refresh -y
# CentOS does not come with EPEL enabled
dnf install -y epel-release epel-next-release
dnf install -y findutils libicu libdeflate-devel zstd libargon2-devel
```

### Ubuntu, Debian, etc
```shell
apt-get update -y
apt-get install -y libicu-dev libdeflate-dev zstd libargon2-dev
```

## OSX Requirements
```shell
brew install icu4c libdeflate zstd argon2
```

## Running the Server
- Follow the [publish](https://github.com/modernuo/ModernUO#publishing-builds) instructions
- Run `ModernUO.exe` or `dotnet ModernUO.dll` from the `Distribution` directory on the