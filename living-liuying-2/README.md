# 流萤·平凡即是喜乐

## 介绍

流萤·平凡即是喜乐是一个改编 Codex 数字宠物，从 living-liuying 派生而来，聚焦日常工作与休息的动作分支。延续 Q 版流萤的日常气质，画面围绕平凡的工作与休息时刻展开，适合想要一只安静陪你上班、摸鱼、休息的小宠物的场景。

## 属性

改编。派生自本仓库的 living-liuying（流萤·日常生活），是其日常工作与休息动作的分支版本。

## 安装

### 方式一：直接命令

在终端执行（无需克隆仓库）：

```bash
PET_ID=living-liuying-2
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
宠物目录：living-liuying-2

请只复制该宠物目录下的 pet.json 和 spritesheet.webp 到：
${CODEX_HOME:-$HOME/.codex}/pets/living-liuying-2/

不要安装依赖，不要改动其他宠物目录。完成后请检查目标目录里这两个文件是否存在。
```

## 文件

- `pet.json`：宠物元信息。
- `spritesheet.webp`：宠物动画精灵图。
