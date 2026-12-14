# Chinese Handwriting · 简体中文手写排版

将简体中文摘录排成 A4 四格阅读页，输出可打印的矢量 PDF 和 600 DPI PNG。默认采用 ChillZhuo 寒蝉手拙体，保留较大的字面和紧凑的行距，并对收笔做细微调整。

## 使用 Skill

把包含 `SKILL.md` 的目录放入支持 Skills 的客户端，按客户端说明启用。字体需单独[从原作者下载](https://github.com/Warren2060/ChillShouZhuo/releases)，解压后把 `ChillZhuo.ttf` 放在项目根目录。提供一篇或两篇文章，说明页数和是否允许摘录。例如：

> 用 $chinese-handwriting 把这两篇文章各摘录约 1600 字，排成三页。每篇书名写一次，导出 PDF 和 PNG。

## 直接运行

准备 Python 3.12、[ChillZhuo.ttf v2.500](https://github.com/Warren2060/ChillShouZhuo/releases) 和支持中文的印刷字体。生成 PNG 还需要在 PATH 中提供 Poppler 的 `pdftoppm`。

```sh
python -m pip install Pillow numpy reportlab pypdf
python scripts/render.py input.json output --font ChillZhuo.ttf
```

默认用 Windows 宋体绘制表头。在其他系统上用 `--song` 指定支持中文的 TrueType 文件。只需要 PDF 时加 `--pdf-only`。

## 输入

将以下示意结构保存为 UTF-8 的 `input.json`，用足量正文替换示例，每段一个字符串。默认每面约容纳 1000 至 1100 个字符。两篇文章各占一半书写框。

```json
{
  "pages": 3,
  "heading": "实践1：经典著作阅读",
  "seed": 92,
  "articles": [
    {"title": "《第一篇》", "paragraphs": ["第一段原文", "第二段原文"]},
    {"title": "《第二篇》", "paragraphs": ["第一段原文", "第二段原文"]}
  ]
}
```

脚本会检查缺字、文字边界和 PDF 文本。固定模板不自动识别任意 Word 表格。建议按实际大小打印 `Pen.pdf`。

字体由原作者发布，使用条件以[寒蝉手拙体项目](https://github.com/Warren2060/ChillShouZhuo)的说明为准。

