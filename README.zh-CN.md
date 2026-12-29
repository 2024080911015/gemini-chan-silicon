# Gemini · Silicon — Antigravity 硅元素主题 & 桌宠皮肤

非官方第四元素主题：**Silicon（`14 Si`，深色）**。深石油青底色 + 薄荷绿电路 + 青色强调 + 淡紫高光。配套 **正常二次元比例**（非 Q 版）Gemini-chan 桌宠皮肤，含 4 个硅元素状态。

角色形象参考 [OrangeOrcaDraws](https://github.com/OrangeOrcaDraws) 的 Gemini-chan；本仓库为 Silicon 主题再创作。实现方案与 GPT **6.3 Astra** 协作完成。

## 效果预览

### Home
![Home](previews/01_silicon_home.png)

### Chat + 桌宠
![Chat](previews/02_silicon_chat_pet.png)

### 桌宠四状态
![Pet states](previews/03_pet_states.png)

## 主题安装

主题插件格式对齐 [gemini-chan-theme](https://github.com/OrangeOrcaDraws/gemini-chan-theme)：把本仓库放到 Antigravity 全局插件目录，确保 `plugin.json` 直接位于该文件夹内。

### Windows（PowerShell）

```powershell
$plugins = Join-Path $env:USERPROFILE '.gemini\config\plugins'
New-Item -ItemType Directory -Force -Path $plugins | Out-Null
git clone https://github.com/2024080911015/gemini-chan-silicon.git (Join-Path $plugins 'gemini-chan-silicon')
```

### Windows（CMD）

```bat
set "PLUGINS=%USERPROFILE%\.gemini\config\plugins"
if not exist "%PLUGINS%" mkdir "%PLUGINS%"
git clone https://github.com/2024080911015/gemini-chan-silicon.git "%PLUGINS%\gemini-chan-silicon"
```

### Windows（无 Git，ZIP）

1. 在 GitHub 点 **Code → Download ZIP**（或使用成品 zip）。
2. 解压后把包含 `plugin.json` 的文件夹放到 `%USERPROFILE%\.gemini\config\plugins\gemini-chan-silicon\`.
3. **不要**出现双层目录。
4. 重启 Antigravity，选择主题 **Gemini · Silicon**。

### macOS / Linux

```bash
mkdir -p "$HOME/.gemini/config/plugins"
git clone https://github.com/2024080911015/gemini-chan-silicon.git "$HOME/.gemini/config/plugins/gemini-chan-silicon"
```

## 桌宠皮肤安装

本皮肤遵循 [gemini-chan-antigravity-pet](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet) 的 `assets/skins/<id>/pack.json` 机制。

1. 先安装原版桌宠插件。
2. 将本仓库 `assets/skins/gemini-silicon/` 复制到桌宠插件的 `assets/skins/gemini-silicon/`。
3. 保持扁平结构：`pack.json` 与 8 张 PNG 同级。
4. 重启后选择皮肤 **Gemini · Silicon**。

### 四个状态（正常比例）

| 状态 | 动作 | 说明 |
|------|------|------|
| Wafer Spin | idle | 指尖托着旋转的硅晶圆 |
| Crystal Compiler | coding | 双手操控青色硅晶体 |
| Circuit Debugger | error | 检修断裂电路 |
| Low-Power Mode | sleeping | 低功耗休眠 |

> 皮肤以 PNG 双帧切换为主；其余动作回退原版素材。

## 动态效果（主题）

纯 CSS / SVG，**零 Token**：Home 轨道流动、晶圆旋转、电路虚线、元素卡片、闪烁星点、上升晶格；Chat 仅淡轨道；支持 `prefers-reduced-motion`。

## 已知限制

- 未在真实 Antigravity 客户端内安装验证。
- 桌宠皮肤需手动复制到桌宠插件 `assets/skins/`。
- 仅覆盖 idle / coding / error / sleeping。

### 桌宠说明

皮肤包含 4 个状态、每个状态 2 帧，共 8 张透明 RGBA PNG，保持正常角色比例。

待机（Wafer Spin）的两帧都是指尖托着硅晶圆的同一姿态；第二帧只改变晶圆内部纹路和反光，人物姿态不变。

其余状态是成对的表现性插画，不是逐帧平滑插值动画。

预览图是按主题壁纸和界面排版渲染的设计预览，不是在真实 Antigravity 客户端里截取的截图。
