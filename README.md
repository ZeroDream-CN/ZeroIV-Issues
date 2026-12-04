# ZeroIV Issues

这是 **ZeroIV** 的官方公开问题反馈与建议追踪仓库。  
This is the official public issue tracker for **ZeroIV**.

- 🌐 官方网站 / Website: [https://zeroiv.org](https://zeroiv.org)
- ⬇️ 下载中心 / Downloads: [https://zeroiv.org/download](https://zeroiv.org/en/download)
- 🔌 游戏内 RPF 加载器 / In-game RPF Loader: [ZeroDream-CN/ZeroIV-Loader](https://github.com/ZeroDream-CN/ZeroIV-Loader) (`ZeroIV.asi`)

---

## 提交前须知 / Before Submitting

1. **先搜索现有 Issues / Search existing issues first**：请先查看是否已有相同或相似的反馈，避免重复提交。
2. **保护版权与密钥 / Do NOT share game files or keys**：请勿在 Issue 或附件中上传 GTA V 原始游戏文件（`.rpf` 等受版权保护的资产）或加密密钥文件（如 `gtav_aes_key.dat`）。
3. **提供完整环境信息 / Include environment details**：尽量附上 ZeroIV 版本号、操作系统（Windows / Linux）、GTA V 版本（Legacy 传承版 / Enhanced 增强版），以及**调试控制台**日志或截图。
4. **区分加载器问题 / Loader issues**：如果问题发生在游戏运行时的 `ZeroIV.asi`（如游戏内加载失败、`mods/` 或 `unpack-mods/` 覆盖异常），请前往 [ZeroIV-Loader Issues](https://github.com/ZeroDream-CN/ZeroIV-Loader/issues) 提交并附上 `ZeroIV.log`。

---

## 选择合适的模板 / Choosing an Issue Template

点击页面上方的 **Issues → New issue**，根据问题类型选择对应模板：

| 模板 / Template | 适用场景 / When to use |
| --- | --- |
| 🐛 **Bug 报告 / Bug Report** | 程序崩溃、界面显示异常、功能报错、性能问题等 |
| 📦 **资源与归档兼容性 / Asset & RPF Compatibility** | 特定 `.rpf`、`.ytd`、`.ydr/.ydd/.yft`、`.awc`、XML/Meta 文件无法打开、预览异常或写回失败 |
| ✨ **功能建议 / Feature Request** | 希望新增的功能、工作流优化或新格式支持 |
| ❓ **使用咨询 / Question & Help** | 安装配置、密钥加载、Gen9 布局、MCP 服务器连接等使用疑问 |

---

## 常见问题自查 / Quick Troubleshooting

- **导入、重命名、删除等按钮是灰色的？**  
  ZeroIV 默认处于**只读模式**，以防误改游戏文件。请先点击顶栏的 **编辑模式**（开启后高亮显示）。
- **打开加密 `.rpf` 时提示「无密钥」？**  
  前往 **设置 → 加密密钥 → 管理密钥**，选择包含 `gtav_aes_key.dat` 的目录，或直接选择 `GTA5.exe` / `GTA5_Enhanced.exe` 由程序自动提取。
- **GTA V Enhanced（增强版 / Gen9）资源显示或解析异常？**  
  请在 **设置** 中开启 **Gen9 / Enhanced 资源布局**，然后重新打开对应目录或归档。
- **需要修改写入文件时注意备份**  
  写入操作会直接修改磁盘或归档中的原文件，编辑重要文件前请务必提前备份。
