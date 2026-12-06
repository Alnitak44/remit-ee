# picora-plugin-remit-ee

[Picora](https://github.com/Alnitak44/Picora) 的 Remit.ee 图床插件源码。

插件教程见 [plugin/readme.md](plugin/readme.md)，接口探测与实测记录见 [TEST_RECORD.md](TEST_RECORD.md)。

## 目录

```text
plugin/
├── plugin.json     插件元信息
├── uploader.json   程序入口
├── readme.md       插件教程
├── LICENSE
├── assets/icon.svg
└── tools/pack.ps1  打包脚本
```

## 打包

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\plugin\tools\pack.ps1 -Force
```

产物：`plugin/releases/remit-ee-<version>.picora-plugin.zip`，该 ZIP 即 Release 附件。

## 许可

MIT，见 [plugin/LICENSE](plugin/LICENSE)。