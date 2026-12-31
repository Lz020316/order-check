# Order Check

Compare orders with shipments by order number and SKU. See which items were short, which were over, and which appear in only one file.

**[Try the 40-item example](https://lz020316.github.io/order-check/#sample)** · [Start with empty tables](https://lz020316.github.io/order-check/) · [Custom CSV checks](#custom-csv-checks) · [Repeated shipment lines](#paid-customization) · [中文说明](#中文说明)

Both files total 40 items. Select **To review** to see the four discrepancies. The comparison runs in your browser without uploading your files.

**[Check stock movements](https://lz020316.github.io/order-check/stock.html)** · SKU `001` starts with 8 units, receives 3 and ships 13. The report flags a shortage of 2. SKU `1` has 6 on hand, but 2 are on hold. That leaves 4 available, right at the reorder point. The optional `Reserved` column counts only units still on hold at closing. Omit it to keep the original seven-column export. Open two UTF-8 CSV or TSV files (up to 5 MB and 5,000 rows each) or paste opening balances and signed movements from Excel. Filter for both flags and save all balances as CSV. Duplicate movement IDs stop the calculation. [Save the standalone HTML](docs/stock.html) to work offline.

**[Fill a product template by SKU](https://lz020316.github.io/order-check/template-fill.html)** · In the sample, `001` and `1` get different photos. The vase stays on hold because its two finishes disagree. Paste two tables with the SKU first, map the fields and save a filled CSV and a cell-by-cell audit. Both downloads include held rows. Import the SKU column as text. Works offline with [one HTML file](docs/template-fill.html). No workbook is edited.

**[CSV Key Diff](https://lz020316.github.io/order-check/csv-diff.html)** compares two tables by one or more key columns. For example, match translation files by ID and locale even if the rows move. The report shows edited cells, missing rows and original line numbers. Choose **Order + SKU** to sum split deliveries. [View the standalone source](docs/csv-diff.html).

**[Which store changed its product photo?](https://lz020316.github.io/order-check/csv-diff.html#photos)** In this fictional example, East and West both sell an item with SKU `001`. Choose **Changed** and compare the photo in **E2** before and **E4** after. Expand **All fields** to trace the row even when columns moved. The product and variant IDs (P10 and V31) stayed the same. The filename switched from `tall.jpg` to West’s `striped.jpg`. West’s SKU `002` lost its filename. The check compares the two exports without opening any images.

**[Two $150 totals. Which orders need review?](https://lz020316.github.io/order-check/csv-diff.html#payments)** In this fictional example, order 002 has no payment record and payment 005 has no order. Filter by **Changed** to export the two amounts that differ by $5 in opposite directions. Use one row per order per file, with the same currency and decimal format. Split payments and refunds require separate checks.

**[Were the 12 cups packed in the right boxes?](https://lz020316.github.io/order-check/csv-diff.html#parcels)** Order 001 needs seven in A and five in B. The packing list shows five in A and seven in B. Choose **Same total, different parcels** to isolate this order and export the lines to check. Reordering rows makes no difference. Use just `Order`, `SKU`, `Parcel` and `Qty` with matching parcel IDs and one positive whole quantity per combination. A repeated combination flags both lines for review.

**[Check a colour swap](https://lz020316.github.io/order-check/csv-diff.html#stock)**. Product 001 still has 20 units, but its most stocked colour changed from Plum to Teal. Choose **Same total, new colour** to isolate cases like this. For your own files, use just `Code`, `Colour` and `Qty`. Include size and style in the code. List colours in display order to break ties. Sold-out products get no suggestion. This is a read-only comparison. It does not change your shop.

**[Medusa inventory · seven cups or fourteen?](https://lz020316.github.io/order-check/csv-diff.html#medusa)** Linking a second variant repeats the same seven cups on [two export rows](https://github.com/medusajs/medusa/blob/v2.25.5/integration-tests/http/__tests__/inventory/admin/inventory-export.spec.ts#L362-L384). Choose **Only variant links changed** to isolate the cup. The box count really fell from 12 to 10. Match on `Item Id` and compare only the linked `Variant Id` values and each `Location [name] Stocked Quantity`. Quantities are compared as trimmed text. Conflicting balances flag both source lines and block export.

**[Check a migration with equal row counts](https://lz020316.github.io/order-check/csv-diff.html#migration)** · Both exports have five fictional records. Match by External ID to find the missing ID, the new ID and the program change. CSV Key Diff compares up to 30,000 data rows per file, with a limit of 5 MB and 150 columns. It flags duplicate keys for review and leaves the source files unchanged.

**[Download CSV Key Diff and eight sample CSVs](https://github.com/Lz020316/order-check/releases/download/csv-v1.3.0/csv-key-diff.zip)** · Open `START.txt` for four offline exercises, including a store and photo comparison. Compare two 30,000-row migration files, check the Medusa example, then match stock across two warehouses. Two linked variants share 50 cups. The West warehouse shows two fewer boxes. Try changing a single 50 to 51 to see which rows disagree.

**[Download the six Order Check tools](https://github.com/Lz020316/order-check/releases/latest/download/order-check.zip)** · [Release notes](https://github.com/Lz020316/order-check/releases/latest)

For private records, extract all six files to one folder and open `index.html` offline. From the top of the order comparison, open the carton worksheet, tracking number check, parcel pickup list, CNC bar stock calculator or Japanese parts checker. You can also open the [carton worksheet](https://lz020316.github.io/order-check/cartons.html) and [Japanese parts checker](https://lz020316.github.io/order-check/parts.html) in your browser without downloading the ZIP.

**[Test a mixed-unit shipment in English and Chinese](https://lz020316.github.io/order-check/freight-eval.html)** · Calculate volume and weight, then open the answer to check for rounding errors. The [offline Excel checker](https://lz020316.github.io/order-check/carton-check.xlsx) compares reported totals with two carton types and flags a volume that matches early rounding. You can request a custom batch of fictional test cases on the page.

**Checking Amazon seller-fulfilled orders?** [Open a fictional split shipment](https://lz020316.github.io/order-check/#amazon). Eight ordered, eight shipped. SKU 001 is one short and SKU 002 is one over. Click **Lines** on 001 to see both shipments.

Copy just `order-id`, `sku` and `quantity-purchased` from your [Order Report](https://sellercentral.amazon.com/gp/help/external/G201648780?locale=en-US), including the headers. Compare with `order-id`, `sku` and `quantity-shipped` from your shipping log for the same orders. Leave out customer details, cancellations and returns. [See the sample tables](https://github.com/Lz020316/order-check/releases/tag/v1.4.0).

**Using Shopify?** Copy the `Name`, `Lineitem sku` and `Lineitem quantity` columns into Orders. Keep the `#` in order numbers on both sides. [Try a split shipment with fictional data](https://github.com/Lz020316/order-check/releases/tag/v1.1.0).

**Two orders in one parcel?** [Watch the 45-second walkthrough](https://lz020316.github.io/order-check/walkthrough.html) or [try the same shipment](https://lz020316.github.io/order-check/#combined). The log shows two cups for #1052 and one for #1057. Once the packer confirms the quantities were recorded against the wrong orders, correct them in Shipments. Both totals stay at three while **To review** falls from two to zero. A shared parcel ID alone cannot tell you how to split the contents.

**Is `001` the same SKU as `1`?** [Check order A-27](https://lz020316.github.io/order-check/#sku) or [watch the 24-second clip](https://lz020316.github.io/order-check/eight.mp4). Eight ordered, eight shipped. Two rows list two units of `001` each. That makes four against an order for five. SKU `1` has one extra. Select **Lines** to see why both rows count. Keep the SKU column as text when importing a CSV into a spreadsheet. When a file has both `sku` and `seller_sku`, select the column that your warehouse uses.

**Four orders in, four orders out.** [Find the two substitutions](https://lz020316.github.io/order-check/#swapped). Both lists have four distinct IDs ranging from 100 to 110. Even the ID sums are equal. Filter by **To review** to see which two orders lack shipment records and which two shipments lack orders. All examples use fictional data.

**Importing WooCommerce shipments?** [Check five fictional rows](https://lz020316.github.io/order-check/fulfillments.html#sample). Lines 2 and 3 list different parts under the same order and tracking number. [WooCommerce may skip the later row](https://developer.woocommerce.com/docs/features/fulfillments/csv-import/). Review both lines against the packing slip. The **Tracking numbers** tool checks up to 5,000 rows (5 MB) without connecting to your store.

**Only have warehouse shipment IDs?** Turn on **Match warehouse shipment IDs to order numbers** and add your two-column lookup. [Try one order split across two warehouse IDs](https://github.com/Lz020316/order-check/releases/tag/v1.2.0). If you use Bagisto, keep the store order number (`increment_id`) consistent across the order lines and the lookup.

## Parcel pickup

[Try the six-parcel list](https://lz020316.github.io/order-check/pickup.html#sample). Order SO-218 has two boxes. Mark A as **Collected**, then filter by **To pack**. B should still be on the bench. Mark a box collected only once the carrier takes it.

[Start a list](https://lz020316.github.io/order-check/pickup.html) with one row per parcel and the headers `order,parcel,contents`. Use distinct parcel IDs within an order. Up to 500 rows. **Save all as CSV** includes hidden rows. Pass the latest file to the next shift and reopen it directly in the tool to keep leading zeros. There is no automatic sync, payment update or email. The worksheet runs in one tab. Save before closing it.

## Prepaid support hours

[Check a support ticket before invoicing](https://lz020316.github.io/order-check/hours.html). On Monday a pack has two hours left and expires that evening. The next pack starts Tuesday. If Monday’s three-hour entry is corrected to 90 minutes, what happens to the 30 minutes returned to the first pack?

Compare the original and revised ticket against the same opening balances, oldest purchase first. The work date determines normal eligibility. The review date shows which balances have expired. Extra minutes stay under review unless you allocate them to a later pack or the customer agreed to separate billing. Use one or two packs for a single ticket. Save the page locally to work offline.

[Try a 10-hour top-up](https://lz020316.github.io/order-check/hours.html#next). A three-hour ticket uses the last two hours from A. Choose **Use 60 min** to take the extra hour from B, leaving nine hours. Enter a smaller limit to move only part of the hour. **Undo** puts it back. B must be active on the review date. Its start date stays the same.

## CNC bar stock calculator

[Compare 24 and 25 blanks](https://lz020316.github.io/order-check/bar-stock.html). A shop buys 3,000 mm bars at $96 each and loses 60 mm per bar to trimming and unusable ends. A 240 mm blank plus a 3 mm saw cut takes 243 mm. That leaves room for 12 blanks per bar. The 25th blank requires buying a third bar, with 2,697 mm still usable on that bar.

Edit either quantity, the lengths in millimetres or the price in USD. The sheet recalculates how many whole bars to buy and shows the last bar for each order size. Use **Print sheet** for a paper copy. Each order starts with new bars and uses one saw cut per blank. Offcut credit, setup, machining and tax are excluded. Open `bar-stock.html` for the same calculation offline.

### Blanks in stock

**Can one blank save a $96 purchase?** In the [example](https://lz020316.github.io/order-check/bar-stock.html), you need 25 blanks. If one matching blank is already on the shelf and available for this job, read A for the 24 still to cut. You buy two bars for $192. With none on hand, read B for all 25 and buy three bars for $288. The $96 difference is new spending only. The blank on the shelf still has a cost.

Need your quote sheet to show both the full order and the bars to buy after using stock? [Ask about a paid customization](https://github.com/Lz020316/order-check/issues/new?title=Bar%20stock%20quote%20sheet&body=Public%20request.%20Use%20made-up%20numbers%20only.%20No%20files%2C%20real%20orders%20or%20contact%20details.%0A%0ABlanks%20ordered%20and%20matching%20blanks%20in%20stock%0A%0AWhat%20should%20the%20quote%20sheet%20show%3F%0A%0ABudget%20range%20(optional)) with one fictional example. We can agree on the calculation and price in writing before work starts.

**要交 25 件，库里已有 1 件同规格毛坯可用？** 看示例 A，另切 24 件，买两根花 192 美元。没有库存就看 B，切 25 件，买三根花 288 美元。少花的 96 美元只算本次采购差额，库存毛坯本身也有成本。想让报价表同时列出订单总量和扣除库存后要买的根数，可[用一组虚构数字咨询付费定制](https://github.com/Lz020316/order-check/issues/new?title=%E6%A3%92%E6%96%99%E6%8A%A5%E4%BB%B7%E8%A1%A8%E5%AE%9A%E5%88%B6&body=%E8%BF%99%E9%87%8C%E7%9A%84%E5%86%85%E5%AE%B9%E4%BC%9A%E5%85%AC%E5%BC%80%E3%80%82%E5%8F%AA%E7%94%A8%E8%99%9A%E6%9E%84%E6%95%B0%E6%8D%AE%EF%BC%8C%E8%AF%B7%E5%8B%BF%E4%B8%8A%E4%BC%A0%E6%96%87%E4%BB%B6%E3%80%81%E7%9C%9F%E5%AE%9E%E8%AE%A2%E5%8D%95%E6%88%96%E8%81%94%E7%B3%BB%E6%96%B9%E5%BC%8F%E3%80%82%0A%0A%E8%AE%A2%E8%B4%AD%E4%BB%B6%E6%95%B0%E5%92%8C%E5%8F%AF%E7%94%A8%E5%BA%93%E5%AD%98%E4%BB%B6%E6%95%B0%0A%0A%E5%B8%8C%E6%9C%9B%E6%8A%A5%E4%BB%B7%E8%A1%A8%E6%98%BE%E7%A4%BA%E4%BB%80%E4%B9%88%E7%BB%93%E6%9E%9C%EF%BC%9F%0A%0A%E9%A2%84%E7%AE%97%E8%8C%83%E5%9B%B4%EF%BC%88%E9%80%89%E5%A1%AB%EF%BC%89)，开工前书面确认算法和费用。

GitHub requires sign-in. Requests are public. Leave out files, real orders and contact details. 需登录 GitHub，留言公开。请勿上传文件、真实订单或联系方式。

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

1. Clear the existing tables. Copy cells from Excel with the header row, or open one UTF-8 CSV or TSV per side. For an XLSX workbook, copy the cells.
2. Check the columns for order number, SKU and quantity. Keep leading zeros in your source data. Letter case matters.
3. Review missing records and quantity differences. Select a row to see the source line numbers. The export includes all pages matching your filters. Import identifiers as text in Excel.

Every order and shipment row counts, even an identical row. Remove duplicated exports, returns and cancelled orders first. Use whole units. Each input supports up to 25,000 data rows, 150 columns and 5 MB. Export before reloading.

The **Carton worksheet** prepares a freight inquiry in English and Chinese. **部品照合** checks a Japanese parts list for inconsistent names under one part number.

## Custom CSV checks

A shipment can balance even when the wrong goods go out. Here are two examples from our open-source work.

**Eight units shipped, one short and one extra.** In [our test order A-27](https://lz020316.github.io/order-check/#sku), the warehouse sent four of each product. The order called for five of `001` and three of `1`. Treat both codes as numbers and the shortage disappears. LION OS merged [our test cases](https://github.com/xiaoruo008/LION-OS/pull/11) and [our fix](https://github.com/xiaoruo008/LION-OS/pull/12) to keep seller codes as text when confirming product details.

**Two spare copies, one in the total.** Two print designs shared the label `Front`. Each had one spare, but the summary counted only the second. We [reported the exact command](https://github.com/Rishabh55122/pkgprint/discussions/1#discussioncomment-20772223). The maintainer [released a fix in pkgprint 0.4.2](https://github.com/Rishabh55122/pkgprint/releases/tag/v0.4.2) that asks for distinct labels.

**Which rows do you still check by hand?** [Request a custom check](https://github.com/Lz020316/order-check/issues/new?title=Order%20Check%20%7C%20Custom%20CSV%20check&body=This%20is%20a%20public%20enquiry.%20Use%20invented%20values%20only.%20Leave%20out%20files%2C%20private%20links%2C%20customer%20details%20and%20contact%20information.%0A%0AWhich%20step%20do%20you%20still%20check%20by%20hand%3F%0A%0ATwo%20fictional%20rows%20that%20show%20the%20problem%0A%0AWhat%20should%20pass%20or%20be%20flagged%3F%0A%0ATarget%20date%20or%20approved%20budget%2C%20if%20known%20%28optional%29) with two invented rows and the result you expect. We can discuss scope and pricing in writing. GitHub issues are public. Keep real files and contact details private.

## Paid customization

**Did you ship five mugs twice, or export the same line twice?** Order Check adds both rows either way. For a free check, paste the combined shipment table on both sides of [CSV Key Diff](https://lz020316.github.io/order-check/csv-diff.html). Under **Custom keys**, match order number, SKU and shipment line ID. The tool stops at the first repeated key and shows both line numbers. Use a stable line ID, not a tracking number shared by several items.

[See a six-row example with both CSV reports and screenshots](https://github.com/Lz020316/order-check/releases/tag/shipment-example-v1.0.0). Order 104 has a repeated line ID. Its third row stays on hold too, while order 105 still counts ten mugs. The free sample contains fictional data only.

**US$49 estimate for one CSV layout.** If you need to review every repeat at once, the proposed offline version would list all suspect rows in one CSV and hold back totals for the affected order and SKU. Two five-unit lines with IDs `L7` and `L8` count as ten. With `L7` on both lines, both go to review. No row gets deleted.

**Can two products share a line ID?** Within order 104, five mugs and two mugs both marked `L7` go to review. Five mugs and two plates marked `L7` count separately. If your warehouse treats a change of product as a correction, include that rule in your request.

[Ask about this check](https://github.com/Lz020316/order-check/issues/new?title=Order%20Check%20%7C%20Shipment%20line%20review&body=This%20request%20will%20be%20public.%20Use%20made-up%20examples%20only.%20Leave%20out%20real%20files%20and%20contact%20details.%0A%0AWhich%20step%20takes%20the%20most%20time%3F%0A%0AExample%20input%20%28fictional%20rows%29%3A%0A%0AExpected%20result%3A) with two fictional rows and the result you expect. The estimate includes one retest with agreed examples. Scope and price need written confirmation before work starts. The existing tools stay free.

Need a short video for your own software? [Describe the step you want to show](https://github.com/Lz020316/order-check/issues/new?title=Captioned%20product%20walkthrough&body=Public%20enquiry.%20Please%20omit%20private%20links%2C%20real%20files%2C%20contact%20details%20and%20customer%20data.%0A%0AWhich%20task%20should%20viewers%20be%20able%20to%20finish%3F%0A%0AWho%20is%20watching%3F%0A%0ACaption%20language%20and%20target%20length%0A%0ABudget%20range%20(optional)). Include the audience, language and target length so we can discuss a paid edit in writing.

GitHub requires sign-in. Your request will be public. Leave out real files, order details and contact information.

## 中文说明

[库存收发与补货检查](https://lz020316.github.io/order-check/stock.html)可直接粘贴 Excel 单元格或 CSV。示例中货号 `001` 期初 8 件，入库 3 件，出库 13 件，缺 2 件。货号 `1` 期末有 6 件，其中 2 件已预留，可售 4 件，刚好达到补货线。可选列 `Reserved` 只填期末仍未发货的预留量。已发货的只记出库。省略该列时按期末库存检查，仍导出原来的七列。勾选筛选框只看缺货和待补货项，下载的 CSV 仍保留全部货号。按文本导入货号列可保留前导零。

[Medusa 库存里，杯子是 7 只还是 14 只？](https://lz020316.github.io/order-check/csv-diff.html#medusa) 多关联一个商品规格，导出表里就多了一行相同的 7 只。切换中文，筛选“仅规格关联变化”即可单独看到杯子。箱子库存则确实从 12 个降至 10 个。工具按 `Item Id` 匹配，只核对关联的 `Variant Id` 和各仓的 `Location [name] Stocked Quantity`。数量去除首尾空格后按文本比对。同一库存项在同一仓库的记录冲突时，会提示原始行号并暂停导出。

[核对两张行数一样的迁移表](https://lz020316.github.io/order-check/csv-diff.html#migration) · 两张表各有五条虚构记录。按 External ID 核对，找出消失的编号、新增的编号和发生变化的项目。CSV 关键列比对每份文件最多支持 30,000 行数据、5 MB 和 150 列。重复编号会提示复查，原文件保持不变。

[下载 CSV 比对工具和八张样表](https://github.com/Lz020316/order-check/releases/download/csv-v1.3.0/csv-key-diff.zip)，解压后看 `START.txt`。四个练习涵盖跨店配图、两张各 30,000 行的迁移表、Medusa 规格关联和按两列匹配仓库库存。两个规格共用 50 只杯子，西仓的箱子少了两个。把其中一个 50 改成 51，就能看到哪两行冲突。

[哪家店的商品换了配图？](https://lz020316.github.io/order-check/csv-diff.html#photos) 这组虚构记录中，两家店都有编码 `001`。选择「变更」，对照原表 **E2** 和新表 **E4** 的图片名。即使列顺序变了，展开「全部字段」也能查到两边的单元格位置。东店的商品 P10、规格 V31 没变，文件名却从 `tall.jpg` 换成了西店的 `striped.jpg`。西店 `002` 的文件名被清空。工具只核对表中字段，不读取图片。

[两张表都是 150 美元，哪几单有问题？](https://lz020316.github.io/order-check/csv-diff.html#payments) 这组虚构订单中，002 缺付款记录，005 只有付款。选择“变更”可导出一笔少 5 美元、一笔多 5 美元的金额差异。每张表每个订单一行，币种和小数格式一致。分笔付款和退款须另行核对。

[12 只杯子装对箱了吗？](https://lz020316.github.io/order-check/csv-diff.html#parcels) 订单 001 的 A 箱应装 7 只，B 箱应装 5 只，实际两箱装反了。切换中文，筛选“总数相同，分装不同”即可单独导出这笔订单。两表只保留订单号、商品编码、包裹号和数量，包裹编号须一致。同一订单、商品和包裹只填一行正整数数量。调换行序不影响结果，重复记录会提示两处原始行号。

[预付工时核对](https://lz020316.github.io/order-check/hours.html#zh) 可在开票前试算单张工单更正前后的一到两个工时包余额。按服务日判断资格，按购买顺序扣减。超过余额的工时默认待确认。网页可另存后离线使用。

[试算续购的 10 小时包](https://lz020316.github.io/order-check/hours.html#next-zh)。3 小时工单先用完旧包的 2 小时。点击「补扣 60 分钟」，新包还剩 9 小时。可以只填部分分钟，或撤销补扣。新包须在核对日有效，补扣不改变生效日。

[CSV 关键列比对](https://lz020316.github.io/order-check/csv-diff.html) 可按一列或多列匹配两张表。比如按编号和语言比对翻译表，行序变化也可以找出改动。选“订单号和商品编码”会先合计分批发货的数量。

[按颜色核对库存](https://lz020316.github.io/order-check/csv-diff.html#stock) 示例中，商品 001 总库存仍是 20，库存最多的颜色却从 Plum 变成了 Teal。切换中文后，选“总数相同，建议色改变”即可单独导出这类商品。自有数据只需商品编码、颜色、数量三列，款式和尺码纳入编码。库存并列时取文件中最先出现的颜色，请按店铺展示顺序排列。售罄时无建议。工具不会更改店铺。

**[包裹交接](https://lz020316.github.io/order-check/pickup.html#zh)**　每个包裹一行，表头用 `order,parcel,contents`。同一订单分箱时分别填写包裹号，实际交接后再选择已取件。筛选后仍会保存整张清单，交班时用新导出的 CSV 继续。只在本地操作，不同步店铺。

[CNC 棒料采购试算](https://lz020316.github.io/order-check/bar-stock.html#zh)可比较两种下单数量。示例中每根棒料能切 12 件，订单从 24 件改到 25 件要多买一根，最后一根还剩 2,697 毫米可用。可修改尺寸、锯缝、预留、美元采购价和数量，再打印结果。每件计一次切割，两种方案各自使用新料，不抵扣余料，不含加工、调机或税费。离线版可打开 `bar-stock.html`。

[直接试算一组虚构订单](https://lz020316.github.io/order-check/#sample)，可在右上角切换为中文。订购和发货合计都是 40 件，逐项核对仍有 4 处差异。[从空表开始](https://lz020316.github.io/order-check/)时，表格在当前浏览器中处理，无需上传。涉及内部数据时，建议[下载离线包](https://github.com/Lz020316/order-check/releases/latest/download/order-check.zip)，将六个文件解压到同一文件夹，断网打开 `index.html`。首页顶部可进入装箱询价、发货运单核对、包裹交接、棒料采购和日文部件照合。

[看 45 秒中文字幕实操](https://lz020316.github.io/order-check/walkthrough.html#zh)或[打开两单合箱示例](https://lz020316.github.io/order-check/#combined)。合计 3 只杯子，发货表把两单数量记反了。经打包员确认后，把 #1052 改为 1、#1057 改为 2，待核对项就从 2 条变成 0 条。合箱时保留每行的原订单号和实装数量，仅凭包裹号无法拆出各单件数。

[`001` 和 `1` 是同一件商品吗？](https://lz020316.github.io/order-check/#sku) [看 24 秒英文字幕演示](https://lz020316.github.io/order-check/eight.mp4)。虚构订单 A-27 订购和发货都是 8 件。编码 `001` 分两次各发 2 件，少发 1 件，编码 `1` 多发 1 件。点「行号」能找到两次发货的原始记录。把 CSV 导入电子表格时，商品编码列要选文本格式，保留开头的零。如果文件同时含有 `sku` 和 `seller_sku`，请选择仓库实际使用的编码列。

[四单进、四单出](https://lz020316.github.io/order-check/#swapped)里订单号的去重数、最大值、最小值和总和都相同。筛选「待核对」，能看到两个缺发货记录的订单和两个找不到订单的发货记录。两组示例均为虚构数据。

**核对 Amazon 自配送订单**　[打开虚构拆单示例](https://lz020316.github.io/order-check/#amazon)。订购和发货各 8 件，001 少发 1 件，002 多发 1 件。点 001 的行号可查看两批发货记录。

从[订单报告](https://sellercentral.amazon.com/gp/help/external/G201648780?locale=en-US)中只复制 `order-id`、`sku`、`quantity-purchased` 三列，保留表头。发货表使用同批订单的 `order-id`、`sku`、`quantity-shipped`。请剔除买家资料、取消订单及退货。[查看示例原表](https://github.com/Lz020316/order-check/releases/tag/v1.4.0)。

**使用 Shopify 时**，把 `Name`、`Lineitem sku` 和 `Lineitem quantity` 三列连表头粘贴到订单表。两表订单号的 `#` 等前缀要一致。[试算一张分批发货的订单](https://github.com/Lz020316/order-check/releases/tag/v1.1.0)。

**向 WooCommerce 导入发货单前**，可[试查五行虚构数据](https://lz020316.github.io/order-check/fulfillments.html#sample)。第 2、3 行是不同商品，订单与运单号却相同。[按导入规则](https://developer.woocommerce.com/docs/features/fulfillments/csv-import/)，后一行可能被跳过，请对照装箱单核实两行。这个独立网页只在浏览器中检查文件，最多 5,000 行、5 MB，无需连接店铺。离线版可打开 `fulfillments.html`。

**外仓只回传发货单号时**，勾选“用对照表将仓库发货单号关联到订单号”，再导入发货单号和订单号两列。[试算一张订单分两次发货](https://github.com/Lz020316/order-check/releases/tag/v1.2.0)。使用 Bagisto 时，订单表和对照表应采用相同的订单编号，例如店铺订单号 `increment_id`。

核对自己的订单时，先清空原表，再分别粘贴带表头的 Excel 单元格，或打开 UTF-8 编码的 CSV、TSV。确认订单号、商品编码和数量三列。同一订单的同款商品分批发货会累加，重复导入的记录也会计入。点击“行号”查原表，筛选后导出 CSV。刷新前请先保存结果。

**两次开源协作**　[测试订单 A-27](https://lz020316.github.io/order-check/#sku) 应发五件 `001` 和三件 `1`，实际各发四件。把两个编码当作数字就会漏掉差异。LION OS 已合并我们提交的[测试](https://github.com/xiaoruo008/LION-OS/pull/11)和[修复](https://github.com/xiaoruo008/LION-OS/pull/12)，确认商品资料时将编码保留为文本。另一次，两款印刷品同名，各多印一份，汇总却只有一份。我们[提交了复现命令](https://github.com/Rishabh55122/pkgprint/discussions/1#discussioncomment-20772223)，维护者在 [pkgprint 0.4.2](https://github.com/Rishabh55122/pkgprint/releases/tag/v0.4.2) 加入重名检查。

**你还在手工核对哪些行？** [用两行虚构数据说明核对规则](https://github.com/Lz020316/order-check/issues/new?title=%E8%AE%A2%E5%8D%95%E6%A0%B8%E5%AF%B9%20%7C%20CSV%20%E8%A7%84%E5%88%99%E5%AE%9A%E5%88%B6&body=%E5%86%85%E5%AE%B9%E5%B0%86%E5%85%AC%E5%BC%80%E3%80%82%E8%AF%B7%E5%8F%AA%E5%86%99%E8%99%9A%E6%9E%84%E7%A4%BA%E4%BE%8B%EF%BC%8C%E4%B8%8D%E8%A6%81%E4%B8%8A%E4%BC%A0%E6%96%87%E4%BB%B6%E6%88%96%E5%A1%AB%E5%86%99%E5%86%85%E9%83%A8%E9%93%BE%E6%8E%A5%E3%80%81%E5%AE%A2%E6%88%B7%E8%B5%84%E6%96%99%E5%92%8C%E8%81%94%E7%B3%BB%E6%96%B9%E5%BC%8F%E3%80%82%0A%0A%E5%93%AA%E4%B8%80%E6%AD%A5%E8%BF%98%E8%A6%81%E4%BA%BA%E5%B7%A5%E6%A0%B8%E5%AF%B9%EF%BC%9F%0A%0A%E8%83%BD%E8%AF%B4%E6%98%8E%E9%97%AE%E9%A2%98%E7%9A%84%E4%B8%A4%E8%A1%8C%E8%99%9A%E6%9E%84%E6%95%B0%E6%8D%AE%0A%0A%E5%93%AA%E4%BA%9B%E8%AE%B0%E5%BD%95%E5%BA%94%E8%AF%A5%E9%80%9A%E8%BF%87%EF%BC%8C%E5%93%AA%E4%BA%9B%E9%9C%80%E8%A6%81%E6%A0%87%E5%87%BA%EF%BC%9F%0A%0A%E6%9C%9F%E6%9C%9B%E6%97%A5%E6%9C%9F%E6%88%96%E5%B7%B2%E6%89%B9%E9%A2%84%E7%AE%97%EF%BC%88%E9%80%89%E5%A1%AB%EF%BC%89)，写出希望看到的结果，就能用文字沟通定制范围和费用。内容公开，请勿提交真实文件或联系方式。

**五只杯子发了两次，还是同一行导出了两次？** 订单核对工具都会合计为十只。可先把合并后的发货表粘贴到 [CSV 关键列比对](https://lz020316.github.io/order-check/csv-diff.html) 两侧，选择「自选关键列」，按订单号、商品编码和发货明细编号匹配。遇到第一组重复记录，工具会停下并提示两处行号。明细编号要能稳定标识同一次发货中的每一行，不能用多件商品共用的运单号代替。

[查看六行虚构样表、两份 CSV 结果和操作截图](https://github.com/Lz020316/order-check/releases/tag/shipment-example-v1.0.0)。104 号订单的杯子明细有两行同号，第三行也暂缓合计。105 号订单的杯子仍正常合计十只。样例可免费下载。

**一种 CSV 格式的定制参考价为 49 美元。** 拟提供离线版本，一次导出全部疑似重复行，相关订单下的该商品暂不合计。两行各五只，编号为 `L7` 和 `L8` 时合计十只，两行都是 `L7` 时一起列为待复核，保留原始记录。包含一次按约定样例复测。[用两行虚构数据询价](https://github.com/Lz020316/order-check/issues/new?title=Order%20Check%20%7C%20%E5%8F%91%E8%B4%A7%E6%98%8E%E7%BB%86%E5%A4%8D%E6%A0%B8%E8%AF%A2%E4%BB%B7&body=%E5%86%85%E5%AE%B9%E5%B0%86%E5%85%AC%E5%BC%80%E3%80%82%E8%AF%B7%E5%8F%AA%E7%94%A8%E8%99%9A%E6%9E%84%E6%95%B0%E6%8D%AE%EF%BC%8C%E4%B8%8D%E4%B8%8A%E4%BC%A0%E7%9C%9F%E5%AE%9E%E6%96%87%E4%BB%B6%EF%BC%8C%E4%B8%8D%E7%95%99%E8%81%94%E7%B3%BB%E6%96%B9%E5%BC%8F%E3%80%82%0A%0A%E5%93%AA%E4%B8%80%E6%AD%A5%E6%9C%80%E8%B4%B9%E6%97%B6%E9%97%B4%EF%BC%9F%0A%0A%E7%A4%BA%E4%BE%8B%E8%BE%93%E5%85%A5%EF%BC%88%E8%99%9A%E6%9E%84%E5%87%A0%E8%A1%8C%E5%8D%B3%E5%8F%AF%EF%BC%89%0A%0A%E5%B8%8C%E6%9C%9B%E5%BE%97%E5%88%B0%E7%9A%84%E7%BB%93%E6%9E%9C)，请写明预期结果。开工前另行书面确认范围和费用。现有工具继续免费。

**不同商品可以共用明细编号吗？** 订单 104 里，五只杯子和两只杯子都标成 `L7`，两行都要复核。五只杯子和两个盘子都标成 `L7`，则按商品分别计数。如果仓库换了商品编码代表更正原记录，请在询价时说明。

需要给自己的软件做带字幕的操作短片？[说明要演示的操作](https://github.com/Lz020316/order-check/issues/new?title=%E8%BD%AF%E4%BB%B6%E6%93%8D%E4%BD%9C%E7%9F%AD%E7%89%87%E5%92%A8%E8%AF%A2&body=%E5%85%AC%E5%BC%80%E5%92%A8%E8%AF%A2%E3%80%82%E8%AF%B7%E4%B8%8D%E8%A6%81%E4%B8%8A%E4%BC%A0%E6%96%87%E4%BB%B6%E3%80%81%E5%86%85%E9%83%A8%E7%BD%91%E5%9D%80%E3%80%81%E8%81%94%E7%B3%BB%E6%96%B9%E5%BC%8F%E6%88%96%E7%9C%9F%E5%AE%9E%E5%AE%A2%E6%88%B7%E8%B5%84%E6%96%99%E3%80%82%0A%0A%E8%A7%82%E4%BC%97%E7%9C%8B%E5%AE%8C%E5%90%8E%E8%A6%81%E5%AD%A6%E4%BC%9A%E4%BB%80%E4%B9%88%EF%BC%9F%0A%0A%E7%9B%AE%E6%A0%87%E8%A7%82%E4%BC%97%0A%0A%E5%AD%97%E5%B9%95%E8%AF%AD%E8%A8%80%E5%92%8C%E7%89%87%E9%95%BF%0A%0A%E9%A2%84%E7%AE%97%E8%8C%83%E5%9B%B4%EF%BC%88%E5%8F%AF%E9%80%89%EF%BC%89)，可以全程用文字沟通剪辑需求和费用。

需要登录 GitHub。内容将公开，请只用虚构的几行数据说明预期结果，不上传真实文件，不留订单信息或联系方式。

## Feedback

[Report a problem or suggest a change](https://github.com/Lz020316/order-check/issues/new). Include a made-up input and the result you expected. Issues are public. Please leave out real orders, private files and contact details.
