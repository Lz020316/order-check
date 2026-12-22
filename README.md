# Order Check

Compare orders with shipments by order number and SKU. See which items were short, which were over, and which appear in only one file.

**[Download Order Check](https://github.com/Lz020316/order-check/releases/latest/download/order-check.zip)** · [Release notes](https://github.com/Lz020316/order-check/releases/latest) · [中文说明](#中文说明)

Extract the ZIP and open `index.html` in a browser. The three tools work offline. Your files stay on your device.

## Both totals are 40. What went wrong?

Select **Try an example** or open the [orders](orders.csv) and [shipments](shipments.csv) files. In this fictional shipment, four lines need a second look.

| Order | Item | Ordered | Shipped | What to check |
| --- | --- | ---: | ---: | --- |
| SO-218 | BOLT | 8 | 6 | Two bolts short |
| SO-219 | RAIL | 6 | 8 | Two extra rails |
| SO-220 | PIN | 4 | — | Missing from shipments |
| SO-222 | PIN | — | 4 | Missing from orders |

The 12 clips on SO-218 arrived in two batches of seven and five. Choose **Lines** beside CLIP to see both shipment rows. Select **To review** and **Export CSV** to save just the four differences.

![Order Check showing six order and SKU pairs, four of which need review](report.png)

## Compare your own files

1. Choose **Clear both**. Copy cells from Excel with the header row, or open one UTF-8 CSV or TSV per side. For an XLSX workbook, copy the cells.
2. Check the columns for order number, SKU and quantity. Keep leading zeros in your source data. Letter case matters.
3. Review missing records and quantity differences. Select a row to see the source line numbers. The export includes all pages matching your filters. Import identifiers as text in Excel.

Each row counts, even an identical row. Remove duplicated exports, returns and cancelled orders first. Use whole units. Each input supports up to 25,000 data rows, 150 columns and 5 MB. Export before reloading.

The **Carton worksheet** prepares a freight inquiry in English and Chinese. **部品照合** checks a Japanese parts list for inconsistent names under one part number.

## 中文说明

解压后用浏览器打开 `index.html`，点击右上角的“中文”。点击“载入示例”可检查一组虚构订单。订购和发货合计都是 40 件，仍有 4 项差异。

核对自己的订单时，先清空两表，再分别粘贴带表头的 Excel 单元格，或打开 UTF-8 编码的 CSV、TSV。确认订单号、商品编码和数量三列。同一订单的同款商品分批发货会累加，重复导入的记录也会计入。点击“行号”查原表，筛选后导出 CSV。刷新前请先保存结果。

## Feedback

[Report a problem or suggest a change](https://github.com/Lz020316/order-check/issues/new). Include a made-up input and the result you expected. Issues are public. Please leave out real orders, private files and contact details.
