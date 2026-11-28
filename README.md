# DAGTutor 发布

这里只放 DAGTutor 的安装包和更新信息，源码不在这个仓库。DAGTutor 是一个在本机保存学习档案的 macOS 辅导应用：对话是一张可以分支和合并的图，知识图谱记录你学过的知识点和掌握程度。

## 安装

1. 打开 [Releases](https://github.com/AceMetric/DAGTutor-releases/releases/latest)，下载 `DAGTutor-版本号-arm64.dmg`（或 `.zip`）。
2. 把 DAGTutor 拖进「应用程序」文件夹。
3. 第一次打开时，macOS 会提示无法验证开发者。到「系统设置 › 隐私与安全性」，在 DAGTutor 一栏点「仍要打开」。

需要 macOS 26 和 Apple 芯片的 Mac。

## 更新

**v0.2.0 用户需要先手动安装 v0.3.0。** 新版会继续使用原学习档案和草稿。

DAGTutor 从 v0.3.0 起会定期检查这里的最新版本，也可以在「DAGTutor › 检查更新…」手动检查。更新包带有 Ed25519 签名，应用只安装签名正确、版本一致的更新包。更新后第一次使用模型时，macOS 可能请你再允许一次 DAGTutor 读取钥匙串里的 API Key，选「始终允许」即可。

## 校验

每个安装包旁边都有同名的 `.sha256` 文件。下载后可以在终端核对：

```bash
shasum -a 256 -c DAGTutor-版本号-arm64.dmg.sha256
```
