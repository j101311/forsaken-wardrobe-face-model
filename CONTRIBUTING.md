# 交接与 PR 流程

目标：建好的头部可以直接以 PR 形式合进这个仓库，所有者验收后与身体仓库的模型拼接。

## 开工前

1. 读 [FACE_SPEC.md](FACE_SPEC.md) 和 [REFERENCES.md](REFERENCES.md)。
2. 身份目标看 PORTRAIT_GUIDE.md 与 `reference/portrait/` 图包。
3. 身体比例与站姿见关联仓库 [forsaken-wardrobe-body-model](https://github.com/j101311/forsaken-wardrobe-body-model)。

## 交付物放哪

- `model/head.glb` — 头部模型（含颈部衔接环）
- `model/anchors.md` — 帽子、眼镜锚点表
- `renders/` — 正/侧/45 度渲染图

坐标系：Y 轴向上，人物朝向 +Z，原点在地面中心，单位米，身高约 1.7，头高约 1/8.4。

## PR 要求

- 从 `main` 切分支，分支名用 `face/<你的名字或主题>`。
- PR 标题：`[face] <一句话说明>`。
- 按 PR 模板逐项勾选自检；PR 描述贴正/侧/45 度渲染图。
- 不要提交参考库的网格/贴图资产；模型须为原创建模。

## 验收

所有者按 FACE_SPEC.md 第 5 节验收：三视图同一人、对得上立绘、无拼零件感、与身体拼接无断裂。未达标会在 PR 里指出具体部位，改完再推同一分支即可。
