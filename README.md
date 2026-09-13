# lyc-codex-pets

这是一个公开维护的 Codex Pets 仓库，用来收集我为 Codex 创建或改编的数字宠物。

每个宠物使用一个独立子目录维护。一个可安装的宠物目录至少包含两个必要文件：

- `pet.json`：宠物元信息。
- `spritesheet.webp`：宠物动画精灵图。

部分宠物目录还会包含该宠物自己的 `README.md`、动作预览 GIF 和可选设计图。点击下表中的目录可以查看每个宠物的详细介绍与安装方式。

## 主推宠物（新一代）

以下三只宠物为最新版本，动画经过重新制作，质量与动作完整度更高，推荐优先使用。

| 宠物 | 目录 | 属性 | 说明 |
| --- | --- | --- | --- |
| 回声团子 v3 | [`echo-dumpling-v3/`](./echo-dumpling-v3/) | 原创 | 奶油云羽与冰蓝眼睛的小猫头鹰，带回声触角和卷云尾巴；重制全套动作并含 16 向环视，目录内有 GIF 预览。 |
| 鹈骑骑 | [`pelican-cyclist/`](./pelican-cyclist/) | 原创 | 骑着复古小单车的鹈鹕，会单翼招手、连车小跳和认真检查车把。 |
| 流萤·跃动新章 | [`living-liuying-motion-remix/`](./living-liuying-motion-remix/) | 改编 | 流萤系列最新动作重制版，重制挥手、跳跃与审阅动作，并加入 16 向环视的跃动动作分支。 |

![回声团子 v3 预览](./echo-dumpling-v3/previews/idle.gif)

## 全部宠物（v1 存档）

以下为 v1 版宠物，仍可正常安装使用，但版本较旧、质量不及主推款。

| 宠物 | 目录 | 属性 | 说明 |
| --- | --- | --- | --- |
| 回声团子 | [`echo-dumpling/`](./echo-dumpling/) | 原创 | 安静、柔软的云朵猫头鹰风格 Codex 小宠物（v1 版，推荐使用 v3）。 |
| 码爪 | [`mazhua/`](./mazhua/) | 原创 | 敏捷、冷静、会发光的机械狐狸代码宠物。 |
| white-moon-light | [`white-moon-light/`](./white-moon-light/) | 原创 | 樱花动漫少女印象宠物，薰衣草灰发与淡紫瞳。 |
| 春日流萤 | [`spring-liuying/`](./spring-liuying/) | 改编 | 春日手信装扮的流萤，化作小巧的 Codex 数字宠物。 |
| Robin | [`robin/`](./robin/) | 改编 | 蓝白羽翼风格的小型 Codex 数字宠物。 |
| 流萤·点燃星海 | [`full-state-liuying/`](./full-state-liuying/) | 改编 | 点燃星海状态的流萤，包含 SAM 装甲、能量翼和特殊动作印象。 |
| 流萤·日常生活 | [`living-liuying/`](./living-liuying/) | 改编 | 运动风常服的 Q 版流萤（推荐使用跃动新章版）。 |
| 流萤·平凡即是喜乐 | [`living-liuying-2/`](./living-liuying-2/) | 改编 | 派生自 living-liuying 的日常工作与休息动作分支。 |
| 红蒂 | [`red-skadi/`](./red-skadi/) | 改编 | 银发、红眼、青绿色巫师帽与礼仪杖造型的红色斯卡蒂印象宠物。 |

## 使用方法

### 方式一：直接命令

在终端执行以下命令即可安装，无需克隆整个仓库。以回声团子 v3 为例：

```bash
PET_ID=echo-dumpling-v3
DEST="${CODEX_HOME:-$HOME/.codex}/pets/$PET_ID"
mkdir -p "$DEST"
curl -fsSL "https://raw.githubusercontent.com/liuyinchu/lyc-codex-pets/main/$PET_ID/pet.json" -o "$DEST/pet.json"
curl -fsSL "https://raw.githubusercontent.com/liuyinchu/lyc-codex-pets/main/$PET_ID/spritesheet.webp" -o "$DEST/spritesheet.webp"
```

然后重启或刷新 Codex，让新的宠物资源被加载。

安装其他宠物只需把 `PET_ID` 改成对应的目录名，例如 `pelican-cyclist`、`living-liuying-motion-remix`、`mazhua` 等，与上表目录一一对应。

### 方式二：让 Codex 帮你安装

把下面这段提示词发给 Codex，并把宠物目录名替换成你想安装的那一个：

```text
请帮我安装一个 Codex Pet。

仓库地址：https://github.com/liuyinchu/lyc-codex-pets
宠物目录：echo-dumpling-v3

请只复制该宠物目录下的 pet.json 和 spritesheet.webp 到：
${CODEX_HOME:-$HOME/.codex}/pets/echo-dumpling-v3/

不要安装依赖，不要改动其他宠物目录。完成后请检查目标目录里这两个文件是否存在。
```

每个宠物目录下的 README 也附有该宠物专属的安装命令和提示词，可以直接复制使用。

## 说明

本仓库中的部分宠物改编自一些二次元游戏或动漫角色，仅作为个人兴趣创作和 Codex 宠物展示使用。如涉及权利问题，请联系我删除。

除明确标注为「改编」的宠物之外，我完全原创的素材可自由使用，并遵循本仓库的 MIT 协议。
