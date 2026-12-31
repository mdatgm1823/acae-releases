# ACAE Releases

ACAE SEA 单文件制品的发布仓（install 脚本 + SHA256SUMS + 制品；源仓保持私有）。

## 安装（macOS Apple Silicon）

```sh
curl -fsSL https://github.com/mdatgm1823/acae-releases/releases/latest/download/install-acae.sh | sh -s -- --version <版本>
```

例如安装 0.45.0：`sh -s -- --version 0.45.0`。安装后 `~/.acae/bin/acae version` 应输出对应版本。三步链（下载 → SHA-256 摘要校验 → 首跑落盘）任一失败均拒绝安装零半装态；升级 = 换版本号重跑（整文件替换，新版首跑失败自动回滚旧版）。

各版本资产清单与说明见 [Releases](../../releases)。
