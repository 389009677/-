# 夺回美梦 · Web 版

Godot 4.6.2 标准 Web 导出（单线程，Compatibility 渲染）。

## 下载

最新版本：**v1.0.22**（构建 `5a97d0d86f`，2026-12-07）

👉 **[前往 Releases 下载](https://github.com/389009677/-/releases/tag/v1.0.22)**

| 文件 | 说明 |
|---|---|
| `TakeBackTheDream-web.zip` | 完整 Web 包，解压后打开 `index.html` |
| `index.pck` / `index.wasm` | 单文件，供自行托管 |
| `SHA256SUMS.txt` | 校验值 |

## 自建托管

1. 解压 `TakeBackTheDream-web.zip`，保持目录结构，不要只上传 `index.html`。
2. `.wasm` 必须以 `Content-Type: application/wasm` 返回，否则会一直停在加载界面。
3. 不需要 COOP / COEP 响应头（单线程导出）。
4. `index.html` 与 `version.json` 建议不缓存；带构建哈希的资源可以长期缓存。

本地试玩：解压后运行 `local/StartGame.bat`，不要直接双击 `index.html`。

## 校验

```text
7d3d961b7e1b7b39a3152f46e491dd4033837bb980b6801e9c40f2aca9462c01  TakeBackTheDream-web.zip
```
