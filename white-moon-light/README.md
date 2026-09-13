# white-moon-light

## 介绍

white-moon-light 是一个原创 Codex 数字宠物，灵感来自一位原创的樱花动漫少女，有着薰衣草灰色的头发和淡紫色的眼眸，并简化成小巧的 Q 版形态。整体气质柔和梦幻，适合作为工作区里安静温柔的陪伴角色。

## 属性

原创。

## 安装

### 方式一：直接命令

在终端执行（无需克隆仓库）：

```bash
PET_ID=white-moon-light
DEST="${CODEX_HOME:-$HOME/.codex}/pets/$PET_ID"
mkdir -p "$DEST"
curl -fsSL "https://raw.githubusercontent.com/liuyinchu/lyc-codex-pets/main/$PET_ID/pet.json" -o "$DEST/pet.json"
curl -fsSL "https://raw.githubusercontent.com/liuyinchu/lyc-codex-pets/main/$PET_ID/spritesheet.webp" -o "$DEST/spritesheet.webp"
```

然后重启或刷新 Codex 即可加载。

### 方式二：让 Codex 帮你安装

把下面这段提示词发给 Codex 即可：

```text
请帮我安装一个 Codex Pet。

仓库地址：https://github.com/liuyinchu/lyc-codex-pets
宠物目录：white-moon-light

请只复制该宠物目录下的 pet.json 和 spritesheet.webp 到：
${CODEX_HOME:-$HOME/.codex}/pets/white-moon-light/

不要安装依赖，不要改动其他宠物目录。完成后请检查目标目录里这两个文件是否存在。
```

## 文件

- `pet.json`：宠物元信息。
- `spritesheet.webp`：宠物动画精灵图。
