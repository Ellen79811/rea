# Sherlock 安装与使用

Sherlock 用于根据用户名查找社交网站上的公开账号。本仓库通过 Git 子模块
将官方源码保存在 `third_party/sherlock`，固定到提交
`97c7350a360388f30a75506467831a562e27309c`，包版本为 `0.16.2`。
源码保留上游 MIT 许可证。

## 获取源码

首次下载本仓库：

```sh
git clone https://github.com/Ellen79811/rea.git
cd rea
git submodule update --init third_party/sherlock
```

如果已有本仓库，在仓库根目录执行最后一条命令即可。普通 GitHub ZIP 下载
不包含子模块源码，请使用以上 Git 命令获取。

## Windows 安装（PowerShell）

准备好 Git 和 Python，建议使用 Python 3.12。以下命令均在仓库根目录执行：

```powershell
py -3.12 -m venv _reference/sherlock-venv
& .\_reference\sherlock-venv\Scripts\python.exe -m pip install .\third_party\sherlock
& .\_reference\sherlock-venv\Scripts\sherlock.exe --version
& .\_reference\sherlock-venv\Scripts\sherlock.exe --help
```

如果没有 Python 3.12，请先安装该版本，或使用已安装的兼容 Python 版本
创建虚拟环境。这些命令直接调用虚拟环境，无需修改 PowerShell 执行策略。

## macOS / Linux 安装

准备好 Git 和 Python，建议使用 Python 3.12。以下命令均在仓库根目录执行：

```sh
python3 -m venv _reference/sherlock-venv
_reference/sherlock-venv/bin/python -m pip install ./third_party/sherlock
_reference/sherlock-venv/bin/sherlock --version
_reference/sherlock-venv/bin/sherlock --help
```

安装时需要联网下载 Python 依赖。Linux 如提示缺少 `venv`，请安装与当前
Python 版本对应的系统虚拟环境组件后重试。

## 查询与导出

将 `YOUR_USERNAME` 替换为要查询的用户名。以下示例仅查询 GitHub，使用本地
站点清单，并将 CSV 保存到本仓库已忽略的 `_reference/sherlock-results` 目录：

Windows PowerShell：

```powershell
& .\_reference\sherlock-venv\Scripts\sherlock.exe YOUR_USERNAME --site GitHub --local --timeout 15 --csv --folderoutput _reference/sherlock-results
```

macOS / Linux：

```sh
_reference/sherlock-venv/bin/sherlock YOUR_USERNAME --site GitHub --local --timeout 15 --csv --folderoutput _reference/sherlock-results
```

- 删除 `--site GitHub` 可查询默认站点列表；重复添加 `--site` 可指定多个站点。
- 将 `--csv` 替换为 `--xlsx` 可导出 Excel。
- `--local` 使用随源码提供的站点清单；查询仍需联网，也可能访问上游版本
  和排除清单服务。它不是离线查询开关。
- 命中代表检测到相同用户名，不能单独据此认定不同平台账号属于同一人。

## 版本与验证

Git 子模块记录的是固定提交，不会自动跟随上游分支更新。重新安装相同源码时，
运行对应平台的 `pip install ./third_party/sherlock` 命令即可。Python 依赖按
上游声明的版本范围解析，未锁定完整依赖树。

本工具使用独立虚拟环境运行。安装环境和查询输出均位于 `_reference/`，
不会随 Git 提交；源码版本通过子模块记录保留。

在 Linux / Python 3.12.16 下，使用现有虚拟环境对固定提交的源码进行离线验证。
`python -m sherlock_project --version` 返回 `Sherlock v0.16.2`，
`--help` 正常，`pip check` 无依赖冲突。站点清单通过 JSON Schema 校验，
加载时关闭远程排除规则，读取到 583 个站点记录（包含 GitHub、Instagram 和 TikTok）。
站点记录数只反映清单规模，实际可用性取决于网络和站点响应。
