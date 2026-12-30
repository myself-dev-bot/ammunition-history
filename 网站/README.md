# 枪械弹药发展史 · 静态网站

**入口：** `index.html`（双击即可离线打开，不依赖后端/外部字体）

## 页面结构

```
网站/
├── index.html                 # 首页
├── overview.html              # 发展史总览（可打印）
├── eras/                      # 8 个时代页
├── countries/                 # 8 个国家/文明页
├── types/                     # 5 类弹药页
├── ammo/<id>/                 # 30 个弹药：index.html + gallery.html
├── compare.html               # 对比系统
├── methodology.html           # 研究方法与口径
├── references.html            # 参考资料
├── gallery/index.html         # 总图包
└── assets/
    ├── css/style.css
    ├── js/site.js             # 导航、灯箱
    ├── js/compare.js          # 对比系统
    ├── data/ammo.json|js|csv
    └── images/plates/         # 30 张 SVG 结构示意
```

## 如何扩展

1. 在 `工作文件/data/ammo_items.py` 追加一条弹药，字段参照现有条目。
2. 在 `工作文件/data/ammo_data.py` 补国家/时代/类型（如需要）。
3. 运行 `python3 工作文件/make_ammo_plates.py` 生成结构示意。
4. 运行 `python3 工作文件/build_site.py` 重新生成全部页面。
5. 图片放到 `网站/assets/images/`，在条目里填 `image="文件名"`；没有可靠照片就用结构示意。
6. 运行链接检查与浏览器抽检。

## 图片与数据

- 图片规则：弹种/口径/年代必须对；首版用高清 SVG 结构示意，明确标注“非历史照片”；后续补照片按“来源可查、无水印、不用替代图”。
- 数据口径与缺口见 `methodology.html` 与 `references.html`。
