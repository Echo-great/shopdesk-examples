# 小店实操手册 · 从订单到发货

客户说 100 元已经付清，收款表里却只有 60 元的一行。先按订单号把同一单的收款加起来，再看明细里有没有另一笔 40 元。这个例子可以用下面的两张小表自己算一遍。

**[核对收款](#reconcile)　·　[汇总拣货](#pick)　·　[A4 送货单](#print)　·　[商品方图](#image)**

所有例子都用模拟数据。可以只看文中的方法，也可以[下载四个固定案例的离线演示](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.1/shopdesk-demo.html)。不要把客户文件传到公开仓库。

<a id="reconcile"></a>
## Excel 对账时，怎样区分少收和分两笔付清？

把[订单表](samples/orders.csv)和[收款表](samples/payments.csv)放进同一个工作簿，工作表分别命名为「订单」和「收款」。两张表的 A 列都是订单号，B 列是金额，第一行是表头。

在「订单」里补三列，把第 2 行公式向下填充到第 5 行。这些范围按示例的行数设置。

| 位置 | 要回答的问题 | 公式 |
| --- | --- | --- |
| C2 | 同一订单一共收了多少？ | `=SUMIF(收款!$A$2:$A$6,A2,收款!$B$2:$B$6)` |
| D2 | 出现了几笔收款？ | `=COUNTIFS(收款!$A$2:$A$6,A2)` |
| E2 | 实收比应收多或少多少？ | `=ROUND(C2-B2,2)` |

- **A002** 应收 19.90，实收 18.90，差额为 −1.00 元。
- **A003** 的两笔收款分别是 60 和 40 元。金额已齐，仍可根据笔数回查流水。
- **A004** 收款笔数为 0，要先查这笔订单的付款状态。
- **A005** 只在收款表里出现。只从订单表向右查会漏掉它。回到「收款」，在 C2 填入 `=COUNTIFS(订单!$A$2:$A$5,A2)`，向下填充到 C6，筛选结果为 0 的记录。

这些公式适合示例中每个订单只占一行、编号为普通字母数字的情况。换成自己的数据，先统一币种、退款正负号和账期。两边的编号都按文本导入，避免前导零丢失。订单号如果有星号或问号，公式可能按通配符匹配。请先在副本核对。

可对照微软的 [SUMIF](https://support.microsoft.com/zh-cn/excel/functions/sumif-function) 和 [COUNTIFS](https://support.microsoft.com/zh-cn/excel/functions/countifs-function) 说明。要直接拿到[两边都核对过的差异表](samples/check.csv)，可看[订单对账助手 · ¥12.90](https://ifdian.net/item/e908d33601d711f28474525400c8052f)。

<a id="pick"></a>
## 多单同款，如何按货位和规格汇总拣货？

先从原表复制出这次确实要发的明细。去掉已发货、已取消、退款和重复导入的记录。再用[这 6 行模拟订单](samples/pick-orders.csv)练习。

1. 选中含表头的明细，在 Excel 中插入数据透视表。
2. 依次把「货位」「商品」「规格」放入行区域。「数量」放入值区域，汇总方式选「求和」。
3. A01 的米白帆布袋应当是 **5 个**。如果看到 **2**，很可能数成了明细行数。检查数量是不是文本，以及值字段的汇总方式。
4. 备齐 A01 的 5 件、A02 的 2 件和 B03 的 3 件，再用原订单号分装。0001 装 3 件、0002 装 4 件、0003 装 3 件，合计都是 10 件。

[微软的数据透视表说明](https://support.microsoft.com/zh-cn/excel/get-started/create-a-pivottable-to-analyze-worksheet-data)介绍了字段放置方法。[汇总方式说明](https://support.microsoft.com/zh-cn/excel/change-the-summary-function-or-custom-calculation-for-a-field-in-a-pivottable)解释了如何切换计数和求和。

对照[汇总备货单](samples/pick-total.csv)和[按单分装单](samples/pick-per-order.csv)。需要分开勾选、筛选未完成项或打印时，可看[批量拣货与分装 · ¥9.90](https://ifdian.net/item/480b1cb601df11f2a25552540083324c)。

<a id="print"></a>
## A4 送货单打印到第二页，怎样保留表头？

在[25 行明细](samples/delivery-25.csv)上方加一行「品名、单位、数量、单价」，E 列命名为「小计」。E2 填入 `=ROUND(C2*D2,2)`，向下复制到 E26。合计 `=SUM(E2:E26)` 应为 **294 元**。

在桌面 Excel 里进入「页面布局 → 打印标题」，把顶部重复行设为 `$1:$1`。选 A4 纸，缩放设置为 1 页宽，高度自动。预览时翻到第二页检查列名，再看末页的合计和签收位置。实际分页随字号、边距和打印机变化。

参见微软的[每页顶部重复表头](https://support.microsoft.com/zh-cn/excel/print-rows-with-column-headers-on-top-of-every-page)和[页面设置](https://support.microsoft.com/zh-cn/excel/page-setup)。想固定每页 12 项并带签收栏，可看 [A4 送货单生成器 · ¥9.90](https://ifdian.net/item/135cca0c01d811f2abe852540083324c) 的[三页样例](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.1/shopdesk-demo.html)，各页金额为 144、144 和 6 元。

<a id="image"></a>
## 商品图改成 800 × 800，怎样保住边上的字？

先看靠近四边有没有文字或商品细节。需要保留完整画面时，在图片编辑器中按比例缩放，使长边为 800 像素，再把画布扩成 800 × 800，居中补齐两侧或上下空白。

| 竖图 560 × 800 | 方图 800 × 800 | 横图 1040 × 800 |
| :---: | :---: | :---: |
| ![竖图](samples/notebook-1.jpg) | ![方图](samples/notebook-2.jpg) | ![横图](samples/notebook-3.jpg) |
| 左右各补 120 像素 | 无需补边 | 宽缩至 800，高约 615，上下各补约 92 至 93 像素 |

如果画面周围都是空背景，想让商品尽量铺满方图，可以改为居中裁剪。先查一张横图和一张竖图，尤其要看四角小字有没有被切掉。要批量处理并打包下载 JPEG，可看[商品图批量改尺寸 · ¥6.90](https://ifdian.net/item/2cf2119801d811f2ab6952540083324c)。

---

[返回四款对照页](README.md) · [查看分享图](samples/share.png) · [爱发电店铺](https://ifdian.net/a/shopdesktools)

正式版按款购买，使用电脑新版 Chrome 或 Edge，在本机处理文件。请确认商品名和价格后再付款。付款后用下单账号私信店主商品名，人工核单后确认 ZIP 接收方式。
