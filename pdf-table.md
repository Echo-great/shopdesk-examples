# PDF 转 Excel，怎么保住货号 0021、空规格和库存 0？

[下载原始供货清单](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.8/supply.pdf) · [一页一张工作表](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.8/supply-pages.xlsx) · [带原页码的汇总表](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.8/supply-merged.xlsx) · [全部案例](README.md)

**先试着在 PDF 中选中一行并复制到记事本。** 如果一段文字都选不中，或粘贴后只有乱码，请先解决文字层问题。纯扫描件和照片不适用。若目的是把画册拆成一张张商品图，请看[拆图示例](quote.md#catalog)。

## 把同一页里的标题、表格和页脚分开

这份两页清单使用虚构资料。先框住表头和明细，避开页眉、页脚与页码。再沿列间空白分列。如果品名很长，把分界线调到文字之间。第二页版式相同时可以沿用分列线，随后检查第二页第一行。

![模拟供货清单的选区与分列示意图](samples/supply-columns.png)

## 转完先看三行

| 位置 | 应当看到 | 如果出错 |
| --- | --- | --- |
| 原第 1 页，0021 | 货号是四个字符 0021 | 先把货号当文本导出，避免变成 21。 |
| 原第 1 页，0024 | 规格空白，单价 89.00 元，库存 6 | 检查是否把后面各列往前挪了一格。 |
| 原第 2 页，0028 | 库存为 0 | 对照原文。空值与 0 的含义不同。 |

![带原页码的工作簿，保留空规格、前导零和零库存](samples/supply-merged.png)

需要逐页对照时，用「第001页」和「第002页」两张工作表。确认两页的表头和列格式一致后，才适合合并到一张表。示例每页 4 行，汇总表有 8 行，每行保留原页码。可以[试着按页切换](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.8/shopdesk-18-cases.html)，下载后在案例目录选择「PDF 转 Excel」。

## 使用范围

[PDF 逐页转表助手 ¥12.90](https://ifdian.net/item/e8269864043d11f29d0552540083324c) 适合有文字层的横排规则表格。一批一份无密码 PDF，最多 36 页、36 MB。每页一个区域，最多 24 列、300 行数据。总计最多 5000 行、75000 个单元格。换行、特殊字体、跨列内容和复杂合并需要人工核对。输出数据，不保留原 PDF 的图片、版式、公式或合并单元格。

电脑版在本机处理文件，无 OCR。请勿在公开页面上传自己的供货记录。如爱发电只显示金额或提示未认证，请等完整商品名、型号和价格可核对后再下单。人工发货，请用下单账号站内私信商品名，核单后确认 ZIP 接收方式。
