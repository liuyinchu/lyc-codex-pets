# 流萤·跃动新章

## 介绍

流萤·跃动新章是流萤系列宠物的最新动作重制版（living-liuying motion remix），是本仓库主推的新一代宠物之一。

它保留了重新设计的挥手、跳跃与审阅动作，并加入了一套独立的 16 方向环视跃动动作分支——流萤会朝向各个方向做出连贯的注视与转身动作。相比 v1 版的 living-liuying，动作更流畅、方向表现更完整。

如果你已经在使用 living-liuying 或 living-liuying-2，推荐换装到这一版。

## 属性

改编（流萤印象）。

## 安装

### 方式一：直接命令

在终端执行（无需克隆仓库）：

```bash
PET_ID=living-liuying-motion-remix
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
宠物目录：living-liuying-motion-remix

请只复制该宠物目录下的 pet.json 和 spritesheet.webp 到：
${CODEX_HOME:-$HOME/.codex}/pets/living-liuying-motion-remix/

不要安装依赖，不要改动其他宠物目录。完成后请检查目标目录里这两个文件是否存在。
```

## 文件

- `pet.json`：宠物元信息。
- `spritesheet.webp`：宠物动画精灵图。
