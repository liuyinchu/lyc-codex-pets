# 回声团子

## 介绍

回声团子是一个原创 Codex 数字宠物。它的形象是一只安静、柔软的云朵猫头鹰，由参考设计图简化整理成 Codex 宠物精灵图。整体气质温和不张扬，适合放在工作区里做一个不打扰人的小伙伴，陪你安静地写代码。

## 属性

原创。

## 设计图

![回声团子设计图](./echo-dumpling.png)

## 安装

### 方式一：直接命令

在终端执行（无需克隆仓库）：

```bash
PET_ID=echo-dumpling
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
宠物目录：echo-dumpling

请只复制该宠物目录下的 pet.json 和 spritesheet.webp 到：
${CODEX_HOME:-$HOME/.codex}/pets/echo-dumpling/

不要安装依赖，不要改动其他宠物目录。完成后请检查目标目录里这两个文件是否存在。
```

## 文件

- `pet.json`：宠物元信息。
- `spritesheet.webp`：宠物动画精灵图。
