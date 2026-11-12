# Sherlock 安装与使用

Sherlock 用于根据用户名查找社交网站上的公开账号。本仓库通过 Git 子模块
将官方源码保存在 `third_party/sherlock`，固定到提交
`c588d7c8b476df9f9c84912a05d1430fb8cdcdae`，包版本为 `0.16.2`。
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

本次在 Linux / Python 3.12.14 下完成安装验证：`sherlock --version` 返回
`Sherlock v0.16.2`，`--help` 正常，`pip check` 无依赖冲突，并成功加载已安装
包中的 481 个站点记录（包含 GitHub）。Windows/macOS 命令未在本次环境实测；
实际网站查询、命中准确性和 CSV/Excel 导出不在本次安装验证范围内。
