# Excel and PDF examples for small shops

[All 14 examples in Chinese](README.md) · [Sample files](samples)

These three examples use fictional records. The desktop tools have a Chinese interface and process files locally. You can inspect the sample outputs here without installing anything.

## Product images to Excel

Three product cards became three catalog rows. The first pass read the color of the storage box as 米日色. A check against the card corrected it to 米白色 (off-white). Compare the first row with the image below.

![Three product cards next to their checked product codes, descriptions, prices, quantities and filenames](samples/sample-catalog.png)

Open the [catalog workbook](samples/items.xlsx). The first sheet lists products. The second maps each source filename to the copy named for its product code. The image files are copies of whole cards. This example uses one product per image.

[Storage box](samples/card-1.png) · [Tote bag](samples/card-2.png) · [Glass](samples/card-3.png)

## Renaming PDFs from a spreadsheet

The [reference sheet](samples/pdf-references.csv) lists three codes, a new filename for each and a destination folder. Two PDFs contain a single matching code in their text. One contains two codes, another contains SD-0081 where the list calls for SD-008, and the last shows SD-033 only in a scanned image.

![Five original filenames with their matching evidence, output names and folders](samples/sample-pdf-check.png)

The [CSV file log](samples/pdf-index.csv) records the original name, decision, reason and destination for all five copies. The originals stay intact. A person still needs to check scans, ambiguous names and missing codes.

## Comparing supplier prices by SKU and printing shelf labels

The supplier sent seven rows for a catalog of six products. SKU 0099 had no match in the catalog. SKU 0016 appeared twice at different prices, so it kept the old price of ¥18.00. The only confirmed change was for SKU 0012, from ¥8.90 to ¥9.50. Import the SKU column as text to preserve leading zeros.

![Six price decisions and a store copy with two coaster labels and one notebook label](samples/sample-price-check.png)

1. Compare the [catalog](samples/branches.csv) with the [supplier quotes](samples/supplier.csv). Check the [updated price list](samples/branches-prices.xlsx) for the one approved change.
2. Open the [East store workbook](samples/east-prices.xlsx). It contains only two products. Internal costs and notes stay out of the file.
3. Inspect the [A4 label PDF](https://github.com/Echo-great/shopdesk-examples/releases/download/v1.4/east-labels-a4.pdf). The print quantities give two labels for the coasters and one for the notebook.

[Price comparison walkthrough in Chinese](pricing.md) · [Splitting an Excel workbook by store](split.md)

The free files show fixed examples. For the Chinese desktop editions, see the [product list and delivery notes](README.md). If the store shows only a payment amount, wait until you can verify the product name, edition and price before ordering. Please keep real customer files out of public discussions.
