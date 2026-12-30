# 小店工具箱 · Excel 带图报价、选款册、PDF 转表与订单处理

**[免费下载带图报价单 XLSX](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.8/quote.xlsx)　·　[手机看选购手册 PDF](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.8/shopdesk-guide.pdf)　·　[试用 18 个离线案例](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.8/shopdesk-18-cases.html)　·　[English](examples.en.md)**

![Excel 报价试填。两只杯子每只 26.50 元，另加一个 34.80 元的托盘，合计 87.80 元。](samples/quote-cover.png)

打开报价表，在黄色的 **G2 填 2、G3 填 1**。表格重算后应显示 **3 件、87.80 元**。把 G2 改成 1，再看总额是否变成 61.30 元。[看完整结果](samples/quote-preview.png) · [图解怎样按货号配图](quote.md)

想先发图给客户挑款，可以看[无价选款册](samples/lookbook.pdf)。如果手里只有一份 PDF，先判断是[一页多款的商品画册](samples/catalog-source.pdf)还是[能选中文字的清单](samples/supply.pdf)。两者的处理方法不同。

## 按手头的工作选工具

手机上可以先看[一张图对照 18 款单价](samples/share-18.png)。[下载 5 页选购手册](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.8/shopdesk-guide.pdf)后可以离线阅读。联网时，点手册里的工具名看样例，点价格核对单品详情。

所有样例使用虚构资料，可直接查看或下载。[18 个案例的离线演示](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.8/shopdesk-18-cases.html)是一个约 9.4 MB 的 HTML 文件，用新版电脑 Chrome 或 Edge 打开，可按任务搜索。正式版按款出售，单款 **6.90～12.90 元**，处理自己的文件用哪款选哪款。[爱发电店铺](https://ifdian.net/a/shopdesktools) · [全部样例](samples)

> **购买提醒**　如爱发电提示创作者尚未认证、只显示金额或缺少详情，请等页面能核对商品名称、型号和价格后再付款。有多款同价，请勿按金额猜选或用主页赞助代替商品订单。

### 本次新增的 4 款

| 想做什么 | 先看效果 | 爱发电单品页 |
| --- | --- | --- |
| 16　表格配上商品图，客户自己填数量和算金额 | [带图报价样表](samples/quote.xlsx) · [效果](samples/quote-preview.png) | [Excel 带图报价助手 ¥12.90](https://ifdian.net/item/e47a72b2043311f2be5752540083324c) |
| 17　先挑款再报价，手机和 A4 各发哪一版？ | [无价手机版](samples/lookbook.pdf) · [标价 A4](samples/lookbook-a4.pdf) | [商品选款册排版助手 ¥9.90](https://ifdian.net/item/c4c6141c043d11f2a57c52540083324c) |
| 15　从供应商整页画册裁出 8 张按货号命名的单品图 | [两页原稿](samples/catalog-source.pdf) · [图片和清单 ZIP](samples/catalog-crops.zip) | [商品画册拆图助手 ¥9.90](https://ifdian.net/item/7693e2b0043311f2947f525400c8052f) |
| 18　把 PDF 文字表格按页转为 Excel，保留 0021、空格与库存 0 | [分列图解](pdf-table.md) · [合并结果](samples/supply-merged.png) | [PDF 逐页转表助手 ¥12.90](https://ifdian.net/item/e8269864043d11f29d0552540083324c) |

### 表格、制图、备货与发货

[发订单前如何去掉进价列](split.md) · [18 秒看 7 条报价变成 3 张价签](pricing.md) · [下载 A4 价签样张](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.4/east-labels-a4.pdf) · [表格和制图教程](guide.md)

[下载 500 行库存登记空表](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.3/inventory-template.xlsx) · [看 5 行模拟回表](samples/inventory-input.csv) · [对照 7 处问题](samples/inventory-issues.csv)

| 你的任务 | 模拟结果 | 爱发电单品页 |
| --- | --- | --- |
| 01　怎样把横图和竖图统一成方图，保住边缘文字？ | [导出方图](samples/notebook-1.jpg) | [商品图批量改尺寸 ¥6.90](https://ifdian.net/item/2cf2119801d811f2ab6952540083324c) |
| 02　25 行商品打印后，哪页有总额和签收栏？ | [原始明细](samples/delivery-25.csv) | [A4 送货单生成器 ¥9.90](https://ifdian.net/item/135cca0c01d811f2abe852540083324c) |
| 03　一笔少收 1 元，另一笔分两次付清，怎么找？ | [差异清单](samples/check.csv) | [订单对账助手 ¥12.90](https://ifdian.net/item/e908d33601d711f28474525400c8052f) |
| 04　三单买了同款，去货架上一次拿几个？ | [备货单](samples/pick-total.csv) | [批量拣货与分装 ¥9.90](https://ifdian.net/item/480b1cb601df11f2a25552540083324c) |
| 05　如何取出报价表里的原图，重名不覆盖？ | [取图记录](samples/photo-index.csv) | [Excel 商品图批量导出 ¥9.90](https://ifdian.net/item/38b18f2e01f411f2953952540083324c) |
| 06　每人应交两项，有人交了两份，为什么还缺？ | [收齐情况](samples/materials.csv) | [名单材料查漏助手 ¥9.90](https://ifdian.net/item/9469b45401f411f2b71c52540083324c) |
| 07　两位嘉宾姓名相同，怎样分开做请柬？ | [一张成图](samples/invite-1.jpg) | [批量邀请函制图助手 ¥12.90](https://ifdian.net/item/bced366201f411f2be5d525400c8052f) |
| 08　两份库存表的同一货号，分别写了 8 和 5。该留哪条？ | [五张结果表](samples/stock-result.xlsx) | [多表合并去重助手 ¥12.90](https://ifdian.net/item/fbe48a4601f411f29bb8525400c8052f) |
| 09　按清单给 PDF 改名，遇到多个编号怎么办？ | [改名对照](samples/pdf-index.csv) | [PDF 清单归档助手 ¥12.90](https://ifdian.net/item/263e5e0201f511f29321525400c8052f) |
| 10　有一批商品卡，怎样交一份 Excel 和按货号命名的原图？ | [商品清单和对照](samples/items.xlsx) | [商品图录入助手 ¥12.90](https://ifdian.net/item/6a0c6f7601f911f2a760525400c8052f) |
| 11　带下拉的 Excel 收回来，重号、无效日期和漏填在哪？ | [7 处问题](samples/inventory-issues.csv) | [Excel 填表查错助手 ¥9.90](https://ifdian.net/item/c4a4b7e601fd11f294bc52540083324c) |
| 12　总表 6 行，怎么给两家店发 5 行，还能去掉进价？ | [两份分表对照](split.md) | [Excel 按列拆表助手 ¥9.90](https://ifdian.net/item/ae45e09c020211f2b07352540083324c) |
| 13　同款供应商报 19 和 20 元，怎样避免错改价格？ | [核对报告](samples/price-review.xlsx) | [Excel 货号调价助手 ¥12.90](https://ifdian.net/item/f5271dfa020211f28864525400c8052f) |
| 14　按商品份数做 A4 价格标签，如何加现有条码？ | [看 6 张价签](samples/labels-preview.png) | [A4 商品价签排版助手 ¥9.90](https://ifdian.net/item/21ad01aa020311f2815152540083324c) |

## 01 · 三种尺寸，统一成 800 × 800

| 竖图 560 × 800 | 方图 800 × 800 | 横图 1040 × 800 |
| :---: | :---: | :---: |
| ![竖图左右补白](samples/notebook-1.jpg) | ![正方形原比例](samples/notebook-2.jpg) | ![横图上下补白](samples/notebook-3.jpg) |

上面是实际导出的 JPEG。商品靠近边缘时，补边可以保留图上文字。背景留白充足时，可选居中裁剪。正式版每批最多 40 张，支持静态 JPG、PNG 和 WebP，按序号打包下载。

## 02 · 四列明细生成送货单

[三行输入样例](samples/delivery.csv)按品名、单位、数量和单价排列，无需表头。下面是生成的金额。

| 品名 | 数量 | 单价（元） | 小计（元） |
| --- | ---: | ---: | ---: |
| 点阵笔记本 A5 | 20 本 | 12.50 | 250.00 |
| 中性笔 0.5 mm | 12 支 | 3.80 | 45.60 |
| 便签纸 浅灰 | 5 包 | 6.00 | 30.00 |
| **整单合计** | | | **325.60** |

<details>
<summary>换成 25 行明细，最后一页怎么排？</summary>

[25 色卡纸样例](samples/delivery-25.csv)每包 6 元。前两页各排 12 行、各计 144 元，最后一页 1 行、计 6 元，整单合计 294 元。每页都有签收栏。下载上方离线演示可以直接翻看三页结果。

</details>

## 03 · 少收 1 元和分两笔付清，怎么区分？

对比[订单表](samples/orders.csv)和[收款表](samples/payments.csv)，5 个编号中有 4 个需要复核。完整匹配的 A001 已从[待核清单](samples/check.csv)中筛掉。

| 订单号 | 应收（元） | 实收（元） | 核对要点 |
| --- | ---: | ---: | --- |
| A002 | 19.90 | 18.90 | 少收 1 元 |
| A003 | 100.00 | 60 + 40 | 总额相同，保留两笔记录供复核 |
| A004 | 25.00 | — | 收款表未找到该编号 |
| A005 | — | 10.00 | 订单表未找到该编号 |

正式版按订单号汇总。可粘贴两张表或读取 CSV，不直接读取 xlsx。使用自己的数据时请先保留原表，无需上传到这里。

## 04 · 两单都要米白帆布袋，一趟拿几个？

[6 行订单明细](samples/pick-orders.csv)里，0001 要 2 个米白帆布袋，0002 要 3 个。拿货时看[汇总备货单](samples/pick-total.csv)，包装时再切到[按单分装清单](samples/pick-per-order.csv)。

| 货位 | 商品和规格 | 0001 | 0002 | 0003 | 一次备齐 |
| --- | --- | ---: | ---: | ---: | ---: |
| A01 | 帆布袋 · 米白 | 2 | 3 | 0 | **5** |
| A02 | 帆布袋 · 深蓝 | 0 | 1 | 1 | **2** |
| B03 | 挂件 · 橙色 | 1 | 0 | 2 | **3** |
| 合计 | | **3** | **4** | **3** | **10** |

下载上方演示，可以分别勾选备货和分装进度。正式版支持粘贴表格或导入 CSV，每批最多 5000 行。请先去掉已取消、已退款和已发货的订单。请在刷新前分别导出两张清单。工具不连接店铺或扣减库存。

## 05 · 从 Excel 报价表取图，避免重名覆盖

手头只有一张带图报价表？[看 8 张商品图按货号导出的实测步骤](quote.md#extract)。第 2 行的杯子存为 `0021.jpg`，第 3 行的托盘存为 `0022.jpg`。这两张图和表里的图片文件一致。

模拟报价表里，浅绿和杏黄两款都用 NB-01。只按货号命名，第二张会追加序号。选货号和款式两列，还能得到 NB-01_杏黄.jpg。NB-03 没有对应图片，保留在[取图核对表](samples/photo-index.csv)里。

支持未加密 .xlsx 内常见 JPG、PNG。浮动图按左上角定位，跨行图片需要看缩略图核对。网址不能直接取图，单元格图片要看文件的存储方式。

## 06 · 4 个人各交两项，两份报名表为什么还要补交？

| 编号 | 姓名 | 报名表 | 作品 | 下一步 |
| --- | --- | ---: | ---: | --- |
| A01 | 林禾 | 1 | 1 | 各一份 |
| A02 | 程野 | 2 | 0 | 报名表重交，作品待补 |
| A03 | 林禾 | 0 | 1 | 与 A01 同名，先查没有编号的文件 |
| A04 | 方宁 | 1 | 1 | 各一份 |

[查看收齐情况](samples/materials.csv)。工具只按文件名或文件夹中的标记核对，不能判断正文是否合格。通知补交前请先核实同名和未匹配的材料。

## 07 · 同名嘉宾，两份不同的邀请函

| E01 · 林禾 · A 区 01 | E03 · 林禾 · C 区 02 |
| --- | --- |
| ![第一位林禾的邀请函](samples/invite-1.jpg) | ![另一位林禾的邀请函](samples/invite-3.jpg) |

在[文件对照表](samples/guest-list.csv)里，可以按编号核对座位和图片名。支持三套模板或自备底图，每批至多 200 人。生成图片后自行发送。

## 08 · 库存表的 8 和 5，为什么都保留？

[仓库一](samples/stock-1.csv)把编号叫作「货号」，[仓库二](samples/stock-2.csv)叫作「SKU」。先对齐列名，再按货号看冲突。原始 8 行，移出 2 行完整重复的副本，总表剩 6 行。

| 待核对的记录 | 实际处理 | 需要问清楚的事 |
| --- | --- | --- |
| 0013 雾蓝帆布袋，库存 8 | 保留 | 两份表的统计时点相同吗？ |
| 0013 雾蓝帆布袋，库存 5 | 保留 | 是另一处仓库，还是修订后的数字？ |
| 白色手账本，货号为空 | 保留 | 谁能提供正确货号？ |

[下载实际导出的 Excel](samples/stock-result.xlsx)　·　[看三步操作](samples/mergekit-guide.png)。这 3 条已包含在总表的 6 行中。工具保留来源、工作表和行号，方便回查，不推断应该相加还是覆盖。

## 09 · 给 5 份 PDF 改名，3 份为什么单独放？

[模拟清单](samples/pdf-references.csv)中有 3 个编号，每个编号对应一个新文件名和分类。[改名对照](samples/pdf-index.csv)保留了文件原名、匹配情况和新路径。只有正文编号唯一对应的 2 份归档，另外 3 份需要查看原件。

| 文件 | 读到的内容 | 处理 |
| --- | --- | --- |
| scan_01.pdf | SD-008 | 签收单 / 008_松石文具.pdf |
| scan_02.pdf | SD-021 | 退货单 / 021_林间书屋.pdf |
| scan_03.pdf | 同时出现两个编号 | 核对后指定 |
| scan_04.pdf | SD-0081 | 不能按 SD-008 归档 |
| scan_05.pdf | 图片中可见 SD-033，没有文字层 | 查看原件后手动指定 |

[看归档步骤](samples/pdffile-guide.png)。正式版按文字型 PDF 的正文匹配，导出的都是副本，扫描件需人工指定。分发前请逐份检查原件。

## 10 · 三张商品卡，交一份 Excel 和三张按货号命名的图片

| 01 · 收纳盒 | 02 · 帆布袋 | 03 · 玻璃杯 |
| :---: | :---: | :---: |
| ![收纳盒商品卡](samples/card-1.png) | ![帆布袋商品卡](samples/card-2.png) | ![玻璃杯商品卡](samples/card-3.png) |
| A001.png · ¥19.90 | A002.png · ¥29.00 | A003.png · ¥16.50 |

[查看核对后的商品清单和文件对照表](samples/items.xlsx)　·　[查看操作示例](samples/picentry-guide.png)

实测这三张清晰的模拟卡片时，离线识别把「米白色」读成了「米日色」，还把杯子图案当成品名的一部分。对照原图修改并逐张确认后才导出。点开上面的 Excel 可以看到修正结果，第二张工作表保留原文件名和新路径。

一图一款，限静态 JPG、PNG，每批最多 80 张。可手动录入，也可按原文件名从已有表格补齐。简体中文和英文印刷体识别只作草稿，不能代替校对。相同货号会提示处理，交付的原图副本保留拍摄信息。

## 11 · Excel 库存登记模板和回表查错

[下载带下拉的空表](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.3/inventory-template.xlsx)　·　[看模拟回表](samples/inventory-input.csv)　·　[下载实际核对报告](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.3/inventory-check.xlsx)　·　[查看操作图](samples/formcheck-guide.png)

这张表按一款商品一条记录设计，日期限 2026 到 2027 年。仓库可以选「一仓」「二仓」「门店」。填表时直接在 D2 选一个仓库，再试试把数量填成 1.5。复制粘贴可能绕过输入限制，回表时还要复查。

| 原表位置 | 发现什么 | 建议核实 |
| --- | --- | --- |
| B3、B4 | 两条货号都是 0013 | 确认是重复登记，还是要按仓库分别记账 |
| A4、D4 | 2026 年没有 2 月 29 日，三仓也不在选项里 | 找填写人确认日期和仓库 |
| C5、E5、F5 | 品名空白，数量 1.5，单价 19.999 | 补全品名，确认计量单位和价格精度 |

5 行数据里有 3 行需要复核，共 [7 个单元格](samples/inventory-issues.csv)。重复货号的两行都标出来，保留原始数据供核对。

这份固定空表可以直接试填。需要换成自己的字段、选项和日期范围，或回收后批量检查，可用正式版生成新表并保存规则。最多 16 列、3000 行。一次核对一份文件，只读 XLSX 首张可见工作表，也支持 CSV、TSV 和粘贴。隐藏行和全空行会跳过。

## 12 · Excel 按列拆分成独立文件，先去掉内部进价

[模拟总表](samples/shop-orders.csv)中有 6 条记录。将内部进价设为不导出，按门店拆分。[东店的 3 行](samples/east-orders.xlsx)和[西店的 2 行](samples/west-orders.xlsx)各自独立，缺少店名的 U301 留在店主自查表中。

| 分组 | 单号 | 交给谁 |
| --- | --- | --- |
| 东门店 | D101、D102、D103 | 仅发东门店分表 |
| 西门店 | X201、X202 | 仅发西门店分表 |
| 为空 | U301 | 先确认店名 |

[看拆分步骤](samples/splitdesk-guide.png)。可选一至两列，最多 1 万行、200 个有效分组。输出数据值，可隐藏文件名中的分组名。核对报告包含跨店资料，请勿发送整个压缩包。

## 13 · 两表按 SKU 更新价格，哪些行要保留原价？

[6 条原价](samples/price-before.csv)和[7 条报价](samples/supplier.csv)按货号匹配。默认没有勾选任何改价。本次只选常规变化，结果如下。

| 货号 | 原价（元） | 供方新报价（元） | 输出（元） | 原因 |
| --- | ---: | ---: | ---: | --- |
| 0012 | 8.90 | 9.50 | **9.50** | 已勾选 |
| 0013 | 29.00 | 45.00 | 29.00 | 涨幅约 55%，暂缓 |
| 0014 | 12.00 | 12.00 | 12.00 | 未变化 |
| 0015 | 16.50 | — | 16.50 | 未找到 |
| 0016 | 18.00 | 19.00 / 20.00 | 18.00 | 新表重复 |
| 0017 | 9.00 | 8.999 | 9.00 | 单价精度有误 |

[新价表](samples/price-after.xlsx)只改了 1 行。[内部核对报告](samples/price-review.xlsx)还列出新表多出的 0099。请先确认商品规格、计量单位和税率。[看调价步骤](samples/pricepair-guide.png)。每表最多 1 万行。正式版另存数据值，不连店铺或更改线上售价。

## 14 · A4 商品价签与 EAN-13 条码排版

这是一份独立的[模拟价签表](samples/labels.csv)。三款商品的打印份数分别为 2、1、3，合计 6 张。样例的 952 开头编码只用于演示。

![六张含条码的 A4 价签预览](samples/labels-preview.png)

[下载这页 PDF 样张](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.4/labels-a4.pdf)　·　[看打印位置](samples/label-layout.xlsx)　·　[看操作步骤](samples/tagprint-guide.png)　·　[试读三个工具配合的门店案例](pricing.md)

正式版每批最多 300 行、12 页。8 格和 15 格可使用自备 EAN-13 码，32 格只放文字。输出为图像型 PDF，适合普通 A4 纸裁切。条码检查位数和校验位，不分配编码。请按实际大小先试印一页并用自己的设备核对。

## 15–17 · 从商品画册到选款和订货

供应商的画册每页有 4 款，按格裁切后得到 8 张单品图。若已有图片和表格，可直接做选款册或报价单。客户只挑款时发无价版，需要下单时再发可填写数量的 Excel。隐藏价格列之前，也请检查图片上有没有价签。

[看三步图](samples/catalog-workflow.png) · [手机选款册第 1 页](samples/lookbook-1.jpg) · [下载原始带图样表](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.8/quote.xlsx) · [带图版和本地链接版怎么选](quote.md)

## 18 · 两页 PDF 供货清单转成 Excel

先试着选中并复制 PDF 中的一行表格。可复制的规则横排文字可以按页分列，扫描件和照片不适用。下图的 0024 没填规格，价格仍为 89.00 元。0028 的库存为 0。

![合并后有八行商品，原页码、货号、规格和库存可以逐项核对](samples/supply-merged.png)

[分列和检查方法](pdf-table.md) · [两张工作表](samples/supply-pages.xlsx) · [带原页码的合并表](samples/supply-merged.xlsx)

## 使用与交付

- 报价样表和库存空表可以试填，其他示例提供固定结果。导入 CSV 时把编号列设置为文本以保留前导零。演示不收集客户资料。
- 正式版一次购买对应的当前版本，完整解压 ZIP 后用新版桌面 Chrome 或 Edge 打开。自助工具不含人工代做或定制。
- 商品详情确认无误再下单。已购买请用下单账号在爱发电私信商品名，店主核单后确认 ZIP 接收方式，请预留人工处理时间。
- 咨询时只需描述列名、文件类型和预期结果。请勿在公开讨论里上传真实订单、个人信息或客户文件。
