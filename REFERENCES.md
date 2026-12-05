# 面部建模参考库

重做脸时请参考这些成熟库的做法，不要再用球体/盒子拼五官。**只借鉴拓扑与比例方法，不要直接把它们的网格或贴图放进交付模型**（各库授权不同）。

| 库 | 是什么 | 借鉴什么 |
|---|---|---|
| [ICT-FaceKit](https://github.com/USC-ICT/ICT-FaceKit) | 可变形人脸模型与工具包（带表情混合形变） | 头颅拓扑结构、五官比例、表情形变方式 |
| [FLAME](https://github.com/Rubikplayer/flame-fitting) / [FLAME_PyTorch](https://github.com/soubhiksanyal/FLAME_PyTorch) | 参数化头/脸模型（形状+姿态+表情参数） | 用参数控制脸型、颌骨、眉眼位置；头颈衔接 |
| [MPFB2](https://github.com/makehumancommunity/mpfb2) / [MakeHuman](https://github.com/makehumancommunity/makehuman) | Blender 参数化人体生成器 | 真人头颅拓扑打底（眼窝、鼻、唇、耳的布线） |
| [DECA](https://github.com/yfeng95/DECA) / [EMOCA](https://github.com/radekd91/emoca) | 单图人脸重建（输出 FLAME 参数与细节） | 从立绘/照片对齐脸型与五官位置的思路 |
| [FaceScape](https://github.com/zhuhao-nju/facescape) | 高精度人脸数据集 | 面部细节密度、法线/位移细节的参考标准 |
| [eos](https://github.com/patrikhuber/eos) | 轻量 3D 可变形人脸模型库（C++） | 3DMM 的形状/表情参数组织方式 |

身体与衣服的参考（参考图、量测标准、技术路线）在关联仓库 [forsaken-wardrobe-body-model](https://github.com/j101311/forsaken-wardrobe-body-model)。
