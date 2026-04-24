# 徐晟达学术主页使用文档

这份文档面向你自己后续维护网站使用，尽量写成“拿来就能更新”的版本。

## 1. 网站现在是怎么组织的

- 站点源码目录：`E:\online-cv\PRISM`
- GitHub 仓库：`Auxotaku/Auxotaku.github.io`
- 默认中文主页内容目录：`content_zh/`
- 英文内容目录：`content/`
- 静态资源目录：`public/`
- 论文 BibTeX 列表：`content/publications.bib`

## 2. 最常改的文件

### 首页与个人信息

- 英文站点总配置：`content/config.toml`
- 中文站点总配置：`content_zh/config.toml`
- 英文个人简介：`content/bio.md`
- 中文个人简介：`content_zh/bio.md`
- 头像：`public/avatar.svg`

### 简历和获奖

- 英文 CV 页面：`content/cv.md`
- 中文 CV 页面：`content_zh/cv.md`
- 英文奖项页：`content/awards.toml`
- 中文奖项页：`content_zh/awards.toml`

### 动态和论文

- 英文动态：`content/news.toml`
- 中文动态：`content_zh/news.toml`
- 论文页配置：`content/publications.toml`、`content_zh/publications.toml`
- 论文列表：`content/publications.bib`
- 论文 PDF：`public/papers/`

## 3. 以后怎么更新

### 场景 A：只改文字内容

适合更新简介、学校、研究方向、奖项、新闻。

1. 打开对应文件编辑内容。
2. 保存后在项目根目录运行：

```bash
npm install
npm run build
```

3. 如果构建成功，提交并推送：

```bash
git add .
git commit -m "update homepage content"
git push origin main
```

4. GitHub Actions 会自动重新部署。

### 场景 B：新增一篇论文

1. 把论文 PDF 放到：

```text
public/papers/
```

建议命名成英文小写，例如：

```text
public/papers/my_paper_cvpr2026.pdf
```

2. 在 `content/publications.bib` 末尾新增一个 BibTeX 条目，例如：

```bibtex
@inproceedings{xu2026example,
  title = {Your Paper Title},
  author = {Xu, Shengda and Coauthor, One and Coauthor, Two},
  booktitle = {Conference Name},
  year = {2026},
  month = jun,
  code = {/papers/my_paper_cvpr2026.pdf},
  selected = {true},
  description = {One-sentence summary of the work.},
  abstract = {Abstract text here.}
}
```

3. 如果你不想让它出现在首页“精选论文”，把 `selected = {true}` 改成 `selected = {false}` 或直接删掉。

### 场景 C：新增一条最近动态

分别编辑：

- `content/news.toml`
- `content_zh/news.toml`

格式示例：

```toml
[[news]]
date = "2026-07"
content = "Our new paper is accepted by ICCV 2026."
```

## 4. 本地预览

在 `E:\online-cv\PRISM` 目录运行：

```bash
npm install
npm run dev
```

然后打开：

```text
http://localhost:3000
```

## 5. 部署机制

仓库里已经配置了自动部署文件：

```text
.github/workflows/deploy.yml
```

当前策略是：

- 你只要把更新推送到 `main`
- GitHub Actions 会自动构建
- 构建产物会自动部署到 GitHub Pages

## 6. 建议你的日常更新流程

每次只记住下面 5 步就够了：

1. 改 `content/`、`content_zh/` 或 `public/` 里的内容
2. 本地运行 `npm run build`
3. 检查页面是否正常
4. 运行 `git add . && git commit -m "..." && git push origin main`
5. 等 GitHub Actions 自动发布

## 7. 常见问题

### 论文不显示

优先检查：

- `content/publications.bib` 语法是否正确
- BibTeX 花括号是否配对
- `year` 是否填写

### 图片或 PDF 打不开

优先检查：

- 文件是否真的放在 `public/` 目录里
- 链接是否写成了以 `/` 开头的路径
- 文件名是否和实际文件完全一致

### 推送后页面没更新

优先检查：

- GitHub 仓库的 **Pages** 是否使用 **GitHub Actions**
- 仓库 **Actions** 页里的部署任务是否成功

## 8. 我建议你以后优先这样维护

如果只是日常更新，优先改下面这几个文件：

- `content_zh/bio.md`
- `content_zh/cv.md`
- `content_zh/news.toml`
- `content_zh/awards.toml`
- `content/publications.bib`

这样改动最直接，也最不容易出错。
