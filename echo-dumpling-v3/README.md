# 回声团子 v3

## 介绍

回声团子 v3 是原创宠物「回声团子」的最新重做版本，也是本仓库当前的旗舰宠物。

它是一只奶油云羽、冰蓝眼睛的小猫头鹰，长着回声触角和一条卷卷的卷云尾巴。v3 版本对整套动画进行了重新制作：更安静的呼吸待机和眨眼、更有弹性的跳跃、更有节奏感的跑步，以及一套完整的 16 方向环视（look）动画——它会真的抬起头、转过脸去看向对应方向，而不是简单平移眼睛。

适合想要一只安静、柔软、不打扰人但又「活着」的工作区小伙伴的用户。

## 动作预览

| 待机 idle | 等待 waiting | 挥手 waving |
| --- | --- | --- |
| ![idle](./previews/idle.gif) | ![waiting](./previews/waiting.gif) | ![waving](./previews/waving.gif) |

| 跳跃 jumping | 跑步 running | 审阅 review |
| --- | --- | --- |
| ![jumping](./previews/jumping.gif) | ![running](./previews/running.gif) | ![review](./previews/review.gif) |

| 向左跑 running-left | 向右跑 running-right | 失败 failed |
| --- | --- | --- |
| ![running-left](./previews/running-left.gif) | ![running-right](./previews/running-right.gif) | ![failed](./previews/failed.gif) |

| 16 向环视 look-clockwise | | |
| --- | --- | --- |
| ![look-clockwise](./previews/look-clockwise.gif) | | |

## 属性

原创。

## 安装

### 方式一：直接命令

在终端执行（无需克隆仓库）：

```bash
PET_ID=echo-dumpling-v3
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
宠物目录：echo-dumpling-v3

请只复制该宠物目录下的 pet.json 和 spritesheet.webp 到：
${CODEX_HOME:-$HOME/.codex}/pets/echo-dumpling-v3/

不要安装依赖，不要改动其他宠物目录。完成后请检查目标目录里这两个文件是否存在。
```

## 文件

- `pet.json`：宠物元信息。
- `spritesheet.webp`：宠物动画精灵图。
- `previews/`：各动作的 GIF 预览，仅供查看效果，安装时不需要。
