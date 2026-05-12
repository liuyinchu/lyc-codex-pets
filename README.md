# lyc-codex-pets

这是一个公开维护 Codex Pets 的仓库，用来收集我为 Codex 创建或改编的数字宠物。

每个宠物使用一个独立子目录维护。一个可安装的宠物目录至少包含两个必要文件：

- `pet.json`：宠物元信息。
- `spritesheet.webp`：宠物动画精灵图。

部分宠物目录还会包含该宠物自己的 `README.md` 和可选设计图。

## 宠物目录

持续更新中。

| 宠物 | 目录 | 属性 | 说明 |
| --- | --- | --- | --- |
| 回声团子 | [`echo-dumpling/`](./echo-dumpling/) | 原创 | 安静、柔软的云朵猫头鹰风格 Codex 小宠物。 |
| 春日流萤 | [`spring-liuying/`](./spring-liuying/) | 改编 | 春日手信装扮的流萤，化作小巧的 Codex 数字宠物。 |
| Robin | [`robin/`](./robin/) | 改编 | 蓝白羽翼风格的小型 Codex 数字宠物。 |
| 流萤·点燃星海 | [`full-state-liuying/`](./full-state-liuying/) | 改编 | 点燃星海状态的流萤，包含 SAM 装甲、能量翼和特殊动作印象。 |
| living-liuying | [`living-liuying/`](./living-liuying/) | 改编 | 日常生活风格的 Q 版流萤 Codex 宠物。 |
| 红蒂 | [`red-skadi/`](./red-skadi/) | 改编 | 银发、红眼、青绿色巫师帽与礼仪杖造型的红色斯卡蒂印象宠物。 |

## 使用方法

### 手动安装

1. 克隆或下载本仓库。
2. 选择一个宠物目录，例如 `echo-dumpling`。
3. 将该目录里的 `pet.json` 和 `spritesheet.webp` 复制到本机 Codex 宠物目录：

```bash
PET_ID=echo-dumpling
mkdir -p "${CODEX_HOME:-$HOME/.codex}/pets/$PET_ID"
cp "$PET_ID/pet.json" "$PET_ID/spritesheet.webp" "${CODEX_HOME:-$HOME/.codex}/pets/$PET_ID/"
```

4. 重启或刷新 Codex，让新的宠物资源被加载。

如果要安装其他宠物，只需要把 `PET_ID` 改成对应目录名，例如 `spring-liuying`、`robin`、`full-state-liuying`、`living-liuying` 或 `red-skadi`。

### 让 codex-gpt 帮你安装

可以把下面的提示词发给 codex-gpt，并把仓库地址和宠物目录名替换成你想安装的内容：

```text
请帮我安装一个 Codex Pet。

仓库地址：<这里填 GitHub 仓库 URL>
宠物目录：echo-dumpling

请只复制该宠物目录下的 pet.json 和 spritesheet.webp 到：
${CODEX_HOME:-$HOME/.codex}/pets/echo-dumpling/

不要安装依赖，不要改动其他宠物目录。完成后请检查目标目录里这两个文件是否存在。
```

如果选择其他宠物，请同步替换提示词里的目录名和目标路径。

## 说明

本仓库中的部分宠物改编自一些二次元游戏或动漫角色，仅作为个人兴趣创作和 Codex 宠物展示使用。如涉及权利问题，请联系我删除。

除明确标注为“改编”的宠物之外，我完全原创的素材可自由使用，并遵循本仓库的 MIT 协议。
