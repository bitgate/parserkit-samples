# parserkit samples

Fictional documents for trying the [parserkit](https://parserkit.com) document parsing API. Every company, person and number in them is made up.

| File | What it is |
|---|---|
| [`invoice-fernhill-1004.pdf`](invoice-fernhill-1004.pdf) | US invoice, 4 lines, 10.35% sales tax, $1,743.53 due |
| [`invoice-fernhill-1007.pdf`](invoice-fernhill-1007.pdf) | US invoice, 2 lines, 10.35% sales tax, $780.17 due |
| [`invoice-fernhill-1008.pdf`](invoice-fernhill-1008.pdf) | US invoice, 3 lines, 10.35% sales tax, $1,473.17 due |
| [`invoice-fernhill-1011.pdf`](invoice-fernhill-1011.pdf) | US invoice, 3 lines, 10.35% sales tax, $833.14 due |
| [`rent-roll-larkspur-commons.pdf`](rent-roll-larkspur-commons.pdf) | Apartment rent roll, 24 units (2 vacant, 2 on notice), $36,325 monthly rent |
| [`rent-roll-westgate-plaza.pdf`](rent-roll-westgate-plaza.pdf) | Retail and office rent roll, 12 suites, 52,000 SF, $75,831.26 monthly base rent |
| [`rent-roll-alder-street-scan.pdf`](rent-roll-alder-street-scan.pdf) | Scanned apartment rent roll, 10 units, $11,450 monthly rent |
| [`t12-larkspur-commons.pdf`](t12-larkspur-commons.pdf) | T12 operating statement, whole dollars, $184,839 NOI |
| [`t12-westgate-plaza.pdf`](t12-westgate-plaza.pdf) | T12 operating statement with cents, $836,715.06 NOI |
| [`t12-alder-street-scan.pdf`](t12-alder-street-scan.pdf) | Scanned T12 operating statement, $90,526 NOI |
| [`w2-harbor-point-2026.pdf`](w2-harbor-point-2026.pdf) | W-2, $68,412.50 wages, box 12 codes D, DD and W |
| [`w2-harbor-point-2026-scan.pdf`](w2-harbor-point-2026-scan.pdf) | The same W-2, scanned |
| [`1099-nec-brightline-2026.pdf`](1099-nec-brightline-2026.pdf) | 1099-NEC, $48,250 nonemployee compensation |
| [`1099-misc-copperleaf-2026.pdf`](1099-misc-copperleaf-2026.pdf) | 1099-MISC, $26,400 rents and $1,250 other income |
| [`1099-int-northfield-2026.pdf`](1099-int-northfield-2026.pdf) | 1099-INT, $1,842.37 interest |
| [`1099-div-cascade-2026.pdf`](1099-div-cascade-2026.pdf) | 1099-DIV, $3,915.62 ordinary dividends |
| [`k1-1065-saltmarsh-ridge-2026.pdf`](k1-1065-saltmarsh-ridge-2026.pdf) | Schedule K-1 (Form 1065), capital account $184,250 to $223,112 |
| [`bill-of-lading-haiwen-outdoor.pdf`](bill-of-lading-haiwen-outdoor.pdf) | Ocean bill of lading, Ningbo to Long Beach, 3 containers with valid ISO 6346 numbers, 310 cartons, 13,210.10 kg |
| [`purchase-order-kittery-point.pdf`](purchase-order-kittery-point.pdf) | US purchase order, 5 lines, freight and 5.5% sales tax, $8,245.91 total |
| [`resume-marisol-quennell.pdf`](resume-marisol-quennell.pdf) | Resume, senior data engineer, 3 jobs |
| [`count-sheet-cedar-hollow-scan.pdf`](count-sheet-cedar-hollow-scan.pdf) | Scanned stockroom count sheet, 20 items |

## Parse one

```bash
curl https://api.parserkit.com/v1/parse \
  -H "Authorization: Bearer $PARSERKIT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"file_url": "https://raw.githubusercontent.com/bitgate/parserkit-samples/master/invoice-fernhill-1004.pdf", "preset": "invoice"}'
```

Docs: https://parserkit.com/docs
