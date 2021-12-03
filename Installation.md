# Installation

## Server Package
 `nboot-<edition>-<version>-<arch>-<buildno>.run`
  - edition: "rpi" for Raspberry Pi clients
  - version: current release
  - arch   : server architecture: x86_64 or aarch64

## Boot Package
  `<distro>,<version>,<arch>,<kernel-version>.tar`

  This info was extract from /etc/os-release when build boot package.
  Uploader will check package matching also.

## Install server
  `[~]# sh nboot-<edition>-<version>-<arch>-<buildno>.run`

  after install success, use `nboot` command to check status and run manager.
  
  | Command         | Description  |
  |-----------------|------------- |
  | `nboot status`  | check status |
  | `nboot start`   | start server |
  | `nboot stop`    | stop server  |
  | `nboot manager` | run manager  |

## Initialization wizard
Login local server without password, or remote server with default password `nboot`

### Select Path

### Create or Open Disk Image

### Config Auto-Add
 