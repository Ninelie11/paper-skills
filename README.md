# Paper Skill Hub · 论文技能库

6 个与论文全流程相关的 Skill，覆盖 **调研 → 取全文 → 拆图表 → 截图引证 → 投稿评估**。
打开 [`index.html`](./index.html) 可以看可视化总表（支持搜索、分类筛选、表格/卡片切换、一键复制话术与命令）。

**在线版**：[ninelie11.github.io/paper-skills](https://ninelie11.github.io/paper-skills/)　·　**仓库**：[github.com/Ninelie11/paper-skills](https://github.com/Ninelie11/paper-skills)

---

## 技能总表

| # | 技能 | 分类 | 核心功能 | 典型触发 | 主要产出 |
|---|------|------|----------|----------|----------|
| 1 | `doubao-academic-researcher`<br>方向调研与证据支撑 | 文献调研 | 系统检索 + 引用核验 + 证据分级 + 主题聚类，摸清一个方向的研究现状、争议与空白 | 调研某方向、梳理研究现状、related work、选题依据 | 结构化调研结论（核心结论 / 维度分析 / 争议 / 空白 / 参考文献） |
| 2 | `paper-downloader`<br>论文批量下载 | 文献获取 | 按 DOI 下载 OA 论文，或借校园网 / 机构权限下载订阅论文，并按方向自动归档 | 下载论文、批量下载、DOI 下载、校园网下载 | 分类目录下的 PDF + 下载报告 + 失败清单 |
| 3 | `pdf-image-extractor`<br>PDF 图表批量提取 | 素材拆解 | 提取 PDF 嵌入图或整页转图，自动分类 figures / schemes / tables，并抽图注 | 提取图片、论文图片、Figure 提取 | `extracted_images/` 分类图片 + `captions.txt` |
| 4 | `paper-capture-annotate`<br>整页截图与出处标注 | 截图引用 | 整篇论文逐屏滚动截图 → 拼接长图 → 每张图底部压完整出处 | 把论文截下来、截图标注出处 | `paper_full_src.png` 等带出处栏长图 |
| 5 | `paper-lookup-screenshot-cite`<br>定位、元素截图与规范引用 | 截图引用 | 精确截取指定 Figure / Table / 页面，附半透明出处条，并生成 GB/T 7714、APA、BibTeX 引用 | 找论文并截图、截取 Figure、给出引用 | 命名规范的截图 + `citation.md` |
| 6 | `doubao-academic-evaluator`<br>想法评估与投稿前审稿 | 科研评估 | 审稿人视角「只看不改」：想法值不值得做、稿子能不能投，硬伤分级 | 帮我看看这个想法、投稿前审一遍、能不能投 | 诊断结论 + 硬伤清单 + 修改方向 |

---

## 本地目录结构

```
skill/
├── index.html                       # 可视化总表（双击打开，无需服务器）
├── README.md
├── doubao-academic-researcher/      # 调研
│   ├── SKILL.md
│   ├── references/
│   └── sub-skills/
├── paper-downloader/                # 下载
│   ├── SKILL.md
│   ├── scripts/{download_papers.py, check_campus_access.py}
│   └── references/
├── pdf-image-extractor/             # 拆图
│   ├── SKILL.md
│   └── scripts/extract_images.py
├── paper-capture-annotate/          # 整页截图标出处
│   ├── SKILL.md
│   └── scripts/{stitch_captures.py, annotate_source.py}
├── paper-lookup-screenshot-cite/    # 元素截图 + 引用
│   ├── SKILL.md
│   └── scripts/{annotate_source.py, generate_citation.py, stitch_captures.py}
└── doubao-academic-evaluator/       # 评估
    ├── SKILL.md
    └── sub-skills/
```

---

## 推荐使用链路

1. **定方向**：`doubao-academic-researcher` 把方向的研究脉络、争议、空白摸清，拿到一批可核验的参考文献。
2. **取全文**：把文献清单里的 DOI 交给 `paper-downloader`，批量下载并按分类归档。
3. **拆素材**：`pdf-image-extractor` 把 PDF 里的 Figure / Scheme / Table 成批拆出来，附图注索引。
4. **做引证**：`paper-lookup-screenshot-cite` 截取指定图/表，附 GB/T 7714 / APA 引用；需要整篇留档时用 `paper-capture-annotate`。
5. **投稿自查**：`doubao-academic-evaluator` 以审稿人视角挑硬伤，判断能不能投。

---

## 使用方式

这些目录符合通用 Skill 规范（`SKILL.md` + `scripts/` + `references/`），挂载方式：

- **豆包 / 支持 Skill 的 Agent**：把技能目录放进对应的 skills 目录（如 `~/.doubao/.../skills` 或工作区 `.skills/`），重启会话后生效。
- **命令行**：脚本均为 Python，可直接跑，例如：

```powershell
python .\paper-downloader\scripts\download_papers.py --input .\doi_list.txt --output .\论文PDF --auto-categorize
python .\pdf-image-extractor\scripts\extract_images.py --input .\papers\ --output .\extracted_images --mode both --classify --captions
```

> 部分脚本依赖第三方库（如 `PyMuPDF` 用于嵌入图提取），首次运行按报错提示安装即可。

---

## 部署到 GitHub

仓库已建好：<https://github.com/Ninelie11/paper-skills>（public）。

- `main` 分支托管本 README 与 `index.html`，仓库首页直接渲染技能总表。
- `gh-pages` 分支托管总表页，访问 <https://ninelie11.github.io/paper-skills/> 即为在线版。

后续更新（在装有 Git、已登录 GitHub 的机器上执行）：

```powershell
Set-Location "C:\Users\啦啦啦\Desktop\skill"
git add .
git commit -m "update: 论文技能库"
git push origin main
```

首次需要把本目录与远端建立关联：

```powershell
git init
git branch -M main
git remote add origin https://github.com/Ninelie11/paper-skills.git
git push -u origin main
```

> 本机尚未安装 Git，且终端直连 `github.com` 不稳定，因此六个技能目录（`SKILL.md` + `scripts/`）暂留在本地工作目录，按上面的命令即可整包推上去；总表页与说明已通过 API 上线。

---

## 说明

- 所有技能均遵守开放获取与版权边界：不绕过付费墙、不访问盗版站点，下载内容仅供个人学习研究。
- 引用与出处信息只取已核验的元数据，缺失字段留空，不编造。
- 预览图 / 出处栏 / 引用文件由脚本生成，最终交付前会回读校验。
