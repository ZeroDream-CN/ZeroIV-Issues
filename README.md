# ZeroIV Issues

[English](README.md) · [简体中文](README.zh-CN.md)

This is the official public issue tracker for **ZeroIV**.

- 🌐 Official Website: [https://zeroiv.org](https://zeroiv.org)
- ⬇️ Downloads: [https://zeroiv.org/download](https://zeroiv.org/download)
- 🔌 In-game RPF Loader: [ZeroDream-CN/ZeroIV-Loader](https://github.com/ZeroDream-CN/ZeroIV-Loader) (`ZeroIV.asi`)

---

## Before Submitting

1. **Search existing issues first**: Check whether the same or a similar issue has already been reported to avoid duplicates.
2. **Do NOT share game files or keys**: Never upload copyrighted GTA V game files (such as `.rpf` archives or extracted assets) or encryption key files (such as `gtav_aes_key.dat`).
3. **Include environment details**: Provide your ZeroIV version, operating system (Windows / Linux), GTA V edition (Legacy / Enhanced), and any **Debug Console** logs or screenshots.
4. **Separate loader issues**: If the issue occurs in-game with `ZeroIV.asi` (e.g. game crash on load, `mods/` or `unpack-mods/` override issues), please report it in [ZeroIV-Loader Issues](https://github.com/ZeroDream-CN/ZeroIV-Loader/issues) and attach `ZeroIV.log`.

---

## Choosing an Issue Template

Go to **Issues → New issue** and pick the template that best fits your report:

| Template | When to use |
| --- | --- |
| 🐛 **Bug Report** | Crashes, UI glitches, functional errors, or performance issues |
| 📦 **Asset & RPF Compatibility** | Specific `.rpf`, `.ytd`, `.ydr/.ydd/.yft`, `.awc`, or XML/Meta files that fail to open, preview, or round-trip |
| ✨ **Feature Request** | New feature ideas, workflow improvements, or additional format support |
| ❓ **Question & Help** | Questions about installation, key setup, Gen9 layout, or MCP server configuration |

---

## Quick Troubleshooting

- **Import, rename, or delete buttons are disabled?**  
  ZeroIV starts in **Read-only mode** by default to prevent accidental modifications. Enable **Edit Mode** in the top bar first.
- **"No keys" error when opening encrypted `.rpf` archives?**  
  Go to **Settings → Encryption Keys → Manage Keys**, select the folder containing `gtav_aes_key.dat`, or select `GTA5.exe` / `GTA5_Enhanced.exe` to extract keys automatically.
- **Issues with GTA V Enhanced (Gen9) assets?**  
  Enable **Gen9 / Enhanced asset layout** in **Settings**, then reopen the folder or archive.
- **Back up important files before editing**  
  Write operations modify files on disk or inside archives directly. Always back up important files beforehand.
