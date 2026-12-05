# 装备界面亡灵面部建模交接项目

魔兽世界风格衣橱面板「装备界面」的被遗忘者（亡灵）**面部建模**交接仓库。身体建模在关联仓库 [forsaken-wardrobe-body-model](https://github.com/j101311/forsaken-wardrobe-body-model)，本仓库只负责头与脸：头颅、五官、头发、耳朵，以及头颈衔接。

## 背景

当前基线脸的问题：像零件拼出来的「弗兰肯斯坦」，五官位置和头颅曲面过渡都不对。重做目标：**亡灵的身体，本人的样子**——脸按立绘对齐（圆润椭圆脸、黑色锯齿刘海、粗眉、黄绿荧光眼、下巴与脸颊缝线、两颗小尖牙）。立绘图包与做法说明见 [PORTRAIT_GUIDE.md](PORTRAIT_GUIDE.md)，图片在 `reference/portrait/`。

## 目录

- `PORTRAIT_GUIDE.md` — 立绘指导（身份目标图、参考图分工、最终做法与失败点）
- `FACE_SPEC.md` — 面部建模规格（比例、五官、头发、缝线、头颈衔接、验收）
- `REFERENCES.md` — 面部建模参考库（ICT-FaceKit、FLAME、MPFB2、DECA、FaceScape 等）与借鉴方法
- `CONTRIBUTING.md` — 交接与 PR 流程
- `model/` — 交付物目录（建好的头部 GLB 放这里提 PR）
- `renders/` — 交付渲染图（正/侧/45 度）

## 与身体仓库的接口

- 头部与身体同坐标系：Y 轴向上，人物朝向 +Z，原点在地面中心，单位米，身高约 1.7；头高约身高 1/8.4。
- 头低前探的站姿下，头颈衔接点与身体仓库的颈部位置对齐；交付时注明颈部衔接环的坐标与半径。
- 帽子、眼镜槽位锚点由本仓库交付（见 FACE_SPEC.md）。
