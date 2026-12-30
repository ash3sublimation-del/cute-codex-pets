# 美萌 Codex宠物

奶嘉祺、安迪、小孩、桂花肠和旺仔，五个陪你写代码的桌面伙伴。试试让它们一起打招呼，再看看谁先眨眼。

[下载全部宠物和离线预览页（ZIP）](https://github.com/ash3sublimation-del/cute-codex-pets/archive/refs/heads/main.zip)

| 奶嘉祺 | 安迪 | 小孩 |
| :---: | :---: | :---: |
| [<img src="pets/naijiaqi/preview.gif" width="172" alt="奶嘉祺的动作预览">](pets/naijiaqi/) | [<img src="pets/andy/preview.gif" width="154" alt="安迪的动作预览">](pets/andy/) | [<img src="pets/xiaohai/preview.gif" width="154" alt="小孩的动作预览">](pets/xiaohai/) |
| 喜欢托腮想事情，一挥手就笑弯了眼。 | 一颗绿眼睛的奶蛋，受了委屈也会含着泪笑。 | 开工拿小毛巾擦汗，收工眨眨眼、嘟嘟嘴。 |
| [精灵图](pets/naijiaqi/spritesheet.png) · [动作配置](pets/naijiaqi/pet.json) | [精灵图](pets/andy/spritesheet.png) · [动作配置](pets/andy/pet.json) | [精灵图](pets/xiaohai/spritesheet.png) · [动作配置](pets/xiaohai/pet.json) |

| 桂花肠 | 旺仔 |
| :---: | :---: |
| [<img src="pets/guihuachang/preview.gif" width="154" alt="桂花肠啾咪版的动作预览">](pets/guihuachang/) | [<img src="pets/wangzai/preview.gif" width="154" alt="旺仔抱膝眨眼等动作预览">](pets/wangzai/) |
| 爱撒娇的白色垂耳小狗，闲下来就抱住黄团子啾咪一口。 | 抱膝蹲坐，额角挂着一滴蓝汗，还在咧嘴笑。 |
| [精灵图](pets/guihuachang/spritesheet.png) · [动作配置](pets/guihuachang/pet.json) | [精灵图](pets/wangzai/spritesheet.png) · [动作配置](pets/wangzai/pet.json) |

## 在浏览器里一起玩

1. 点击上方的下载链接，或在仓库首页选择 **Code → Download ZIP**，解压整个文件夹。
2. 双击解压后的 `index.html`，在浏览器里切换动作。保留旁边的 `pets` 文件夹，断网也能玩。
3. 选择 **看向我**，移动鼠标，或用手指在宠物旁边轻点。五个伙伴会一起看向你指的位置。

## 把一只宠物添加到自己的宠物库

如果你的客户端支持 **Pets** 插件和自定义宠物，可以按下面的步骤操作。

1. 打开解压后的 `pets` 文件夹，选择喜欢的角色。奶嘉祺对应 `naijiaqi`，安迪对应 `andy`，小孩对应 `xiaohai`，桂花肠对应 `guihuachang`，旺仔对应 `wangzai`。
2. 将该目录的 `spritesheet.png` 作为文件附到对话里。请保留原图尺寸和透明背景。
3. 以奶嘉祺为例，发送下面这句话。换成其他宠物时，改成对应的名字即可。

> 请使用 Pets 插件，先校验我上传的 v2 精灵图，再用原图创建名为「奶嘉祺」的自定义宠物。保留原有动作和 16 个注视方向，无需重新绘制。

五张精灵图都已通过 Pets v2 格式校验。是否能添加到宠物库取决于你的客户端和账号功能。只想看动作的话，直接使用离线预览页即可。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `spritesheet.png` | 透明背景的完整动作精灵图，供支持该布局的宠物工具读取 |
| `pet.json` | 中文名称、角色介绍、精灵图路径和注视方向坐标 |
| `preview.gif` | 可直接查看的动画预览 |

小孩使用快速眨眼版，桂花肠使用啾咪版，旺仔待机时会抱膝眨眼。每只宠物的 GIF 都可以单独查看，导入时请使用 PNG。

## 动作布局

每张精灵图均为 1536 × 2288 像素，按 8 列、11 行排列，每格 192 × 208 像素。下表从第 1 行开始计数，配置文件里的行列索引从 0 开始。

| 行 | 动作 | 帧数 |
| :---: | --- | --- |
| 1 | 日常 | 6 帧动画，另有 1 帧平视 |
| 2–3 | 向右跑、向左跑 | 各 8 帧 |
| 4 | 打招呼 | 4 帧 |
| 5 | 跳跃 | 5 帧 |
| 6 | 出错 | 8 帧 |
| 7–9 | 等待、工作、检查 | 各 6 帧 |
| 10–11 | 跟随视线 | 16 个方向，每隔 22.5° 一帧 |

## 许可证

本项目采用 [MIT 许可证](LICENSE)。
