# 参与贡献

## 许可

本项目以 GNU General Public License v3.0（GPL-3.0）发布，见仓库根目录的 `LICENSE`。

提交 Pull Request 即表示你同意：你贡献的代码同样以 GPL-3.0 授权，并可以被项目维护者以该许可继续分发。

## 提 PR 之前

1. 先在 Issues 里开一个，说清要解决的具体问题，避免白做。
2. 一个 PR 只做一件事，不要把格式改动和功能改动混在同一个提交里。
3. 顺手改的东西（重命名、调整顺序）单独提，方便 review。

## 代码约定

- 包名固定 `com.tongqu.relay`，不要改。
- 不引入第三方依赖和 Gradle。构建走 `build.ps1`（aapt2 → javac → d8 → zipalign → apksigner）。
- 不加 `INTERNET` 权限。这个项目的可信度来自「物理上不能联网」，加了这个权限就没人敢用。
- 源文件头两行统一写：

```
// SPDX-License-Identifier: GPL-3.0-or-later
// Copyright (c) 2027 uom222
```

## 提交信息

`模块: 做了什么`，例如 `RelayService: 增加按渠道过滤`。不要写「修改」「优化」这种空话。

## 不要提交的东西

- `sign/`、`*.jks`、任何 keystore 与口令
- `build/` 产物、APK
- 个人路径、内网地址、设备序列号
