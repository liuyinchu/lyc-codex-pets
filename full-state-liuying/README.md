# 流萤·点燃星海

## 介绍

流萤·点燃星海是一个改编 Codex 数字宠物，将流萤的完整战斗状态整理成小型 Q 版宠物形态。平时是统一的 Q 版流萤待机姿态，特殊动作里包含 SAM 装甲、流动能量翼、陨星降下和双刃等完整状态的演出印象，适合喜欢战斗气氛的陪伴场景。

## 属性

改编。

## 安装

### 方式一：直接命令

在终端执行（无需克隆仓库）：

```bash
PET_ID=full-state-liuying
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
宠物目录：full-state-liuying

请只复制该宠物目录下的 pet.json 和 spritesheet.webp 到：
${CODEX_HOME:-$HOME/.codex}/pets/full-state-liuying/

不要安装依赖，不要改动其他宠物目录。完成后请检查目标目录里这两个文件是否存在。
```

## 文件

- `pet.json`：宠物元信息。
- `spritesheet.webp`：宠物动画精灵图。
