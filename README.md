# ffos_apps

FFOS 应用集合的父仓库（Git submodules）。父仓库不保存各应用的源码，只记录每个应用对应的独立仓库地址及其被锁定的提交版本（gitlink）；每个应用仍是独立的 Git 仓库，有自己的历史、分支和远端。

## 目录结构

| 子模块（目录） | 独立仓库地址 |
| --- | --- |
| `ffos_comtocom` | https://github.com/wangwrvip/ffos_app_comtocom.git |
| `ffos_ddns-go` | https://github.com/wangwrvip/ffos_ddns-go.git |
| `ffos_docker` | https://github.com/wangwrvip/ffos_docker.git |
| `ffos_frpc` | https://github.com/wangwrvip/ffos_app_frpc.git |
| `ffos_ioteg_hpm` | https://github.com/wangwrvip/ffos_ioteg_hpm.git（私有仓库） |
| `ffos_modbus_slave` | https://github.com/wangwrvip/ffos_app_modbus_tool.git |
| `ffos_tailscale` | https://github.com/wangwrvip/ffos_app_tailscale.git |
| `ffos_tshark` | https://github.com/wangwrvip/ffos_tshark.git |

父仓库远端：https://github.com/wangwrvip/ffos_apps.git

## 首次获取

```bash
# 克隆父仓库并连同全部子模块
git clone --recurse-submodules https://github.com/wangwrvip/ffos_apps.git

# 已克隆父仓库但子模块为空时
git submodule update --init --recursive
```

## 日常开发

每个应用在自己的目录内独立操作，和普通 Git 仓库完全一样：

```bash
cd ffos_ddns-go
git checkout master          # submodule update 后可能处于 detached HEAD
git add .
git commit -m "fix: ..."
git push origin master
```

在应用中完成修改并提交后，如需让父仓库记录该版本：

```bash
cd /path/to/app
git add ffos_ddns-go
git commit -m "chore: 更新 ddns-go 到 <提交说明>"
git push
```

## 更新子模块到指定的父仓库版本

```bash
git submodule update --init --recursive
```

`git submodule update` 默认以 detached HEAD 检出父仓库记录的版本；要继续在应用里开发，先切回对应分支（各应用当前分支：`main` 为 comtocom、frpc、tailscale，`master` 为 ddns-go、docker、ioteg_hpm、modbus_slave、tshark）。

## 常用检查

```bash
git submodule status              # 查看各应用当前检出的提交
git submodule foreach git status  # 查看各应用工作区状态
```

## 注意事项

- 子模块目录内不要执行 `git add`/`git commit` 提交到父仓库，只在应用自己的仓库里提交后再回到父仓库提交版本指针。
- `ffos_ioteg_hpm` 是私有仓库，需要使用有权限的 GitHub 账号（HTTPS 凭证或 token）才能拉取/推送。
- 父仓库只记录已提交的提交号；应用目录中未提交的改动不会随父仓库同步。
