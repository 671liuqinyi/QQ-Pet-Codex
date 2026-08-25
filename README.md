# QQ Pet for Codex

经典 QQ 企鹅风格的 Codex 桌面宠物，提供 MM、GG 两个版本。两套宠物均按 Codex v2 精灵图规范制作，动作切换时保持统一的身体比例和脚底基线，避免宠物忽大忽小。

## 动作预览

### QQ MM v2

![QQ MM v2 动作预览](previews/qq-mm-v2-actions.png)

### QQ GG v2

![QQ GG v2 动作预览](previews/qq-gg-v2-actions.png)

## 动作列表

每个单元格为 `192 × 208` 像素，完整图集为 `1536 × 2288` 像素（8 列 × 11 行）。

| 行 | 动作 | 帧数 | 用途 |
| --- | --- | ---: | --- |
| 0 | `idle` | 6 | 待机、呼吸和眨眼 |
| 1 | `running-right` | 8 | 向右移动 |
| 2 | `running-left` | 8 | 向左移动 |
| 3 | `waving` | 4 | 挥手 |
| 4 | `jumping` | 5 | 跳跃 |
| 5 | `failed` | 8 | 失败或出错反馈 |
| 6 | `waiting` | 6 | 等待用户输入或确认 |
| 7 | `running` | 6 | Codex 正在处理任务 |
| 8 | `review` | 6 | Codex 正在检查结果 |
| 9–10 | `look directions` | 16 | 顺时针 16 个观察方向 |

## 安装

先克隆仓库：

```bash
git clone https://github.com/671liuqinyi/QQ-Pet-Codex.git
cd QQ-Pet-Codex
```

### Windows PowerShell

```powershell
$petRoot = Join-Path $env:USERPROFILE ".codex\pets"
New-Item -ItemType Directory -Force -Path $petRoot | Out-Null
Copy-Item -Recurse -Force -Path '.\pets\qq-mm-v2', '.\pets\qq-gg-v2' -Destination $petRoot
```

### macOS / Linux

```bash
mkdir -p ~/.codex/pets
cp -R pets/qq-mm-v2 pets/qq-gg-v2 ~/.codex/pets/
```

也可以只复制喜欢的一个版本。安装目录结构应为：

```text
~/.codex/pets/qq-mm-v2/
├── pet.json
└── spritesheet.webp
```

复制完成后重新启动或重新打开 Codex，在支持自定义宠物的版本中选择 `QQ MM v2` 或 `QQ GG v2`。

## 版本与验证

- `spriteVersionNumber: 2`
- RGBA 透明背景，无隐藏 RGB 残留
- 16 向观察动作的四个主方向已通过方向检查
- MM、GG 的身体比例、基线和实际显示尺度分别保持一致

详细的动作和尺寸约束见 [ANIMATION_DESIGN.md](ANIMATION_DESIGN.md)。

## 版权说明

本项目是面向 Codex 宠物功能的个人学习与非商业同人项目，与腾讯或 QQ 官方无关联。QQ、腾讯及相关角色形象的商标和著作权归其权利人所有；请勿将本项目素材用于误导性宣传、冒充官方产品或未经授权的商业用途。
