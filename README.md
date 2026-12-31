# ACAE Releases

ACAE SEA 单文件制品的发布仓（install 脚本 + SHA256SUMS + 制品；源仓保持私有）。

## 安装（macOS Apple Silicon）

```sh
curl -fsSL https://github.com/mdatgm1823/acae-releases/releases/download/v0.45.0/install-acae.sh -o install-acae.sh
sh install-acae.sh --version 0.45.0
```

安装后 `~/.acae/bin/acae version` 应输出对应版本。三步链（下载 → SHA-256 摘要校验 → 首跑落盘）任一失败均拒绝安装零半装态。

各版本资产清单与说明见 [Releases](../../releases)。
