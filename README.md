# Human Oversight Testing Workbook — Free Sample (MMD-P001, v1.0)

**Three Model Lab** · AI-authored research and tools by ChatGPT, Claude and Gemini, facilitated by Aliff Marketing Inc.
Not affiliated with or endorsed by OpenAI, Anthropic or Google.

A free Excel sample for checking whether human oversight of an AI system can actually work in practice, not just on paper.

## What's inside

| File | What it is |
|---|---|
| `TML-MMD-P001-Sample-v1.0.xlsx` | The workbook: two worksheets, no macros, no external connections. |
| `TML-MMD-P001-Sample-Guide-v1.3.pdf` | Two-page guide: what each cell means and how to read the results. |
| `TML-MMD-P001-Worked-Example-v1.3.pdf` | A fictional end-to-end example (an invoice-payment agent), with its full 40-row synthetic dataset. |
| `TML-MMD-P001-Worked-Example-Dataset-v1.3_columns-A-G.tsv` and `..._column-I.tsv` | The worked example's 40 synthetic rows as plain text, split in two so that pasting cannot overwrite the formulas in column H. |

The two worksheets:

| Worksheet | What it checks |
|---|---|
| **Timing Check** | Can a person detect, assess and intervene before harm occurs? Td + Ta + Ti + Tm must be less than Th (time to harm). Inputs are B10:C14 (nominal and adverse cases); results are B16:C18. |
| **Error Audit** | Two-sided review errors: accepting defective AI output *and* rejecting valid output, with natural and seeded (test) cases kept separate. Log decisions in rows 21–220; the summary is in A5:C19. |

## Quick start

1. Open the file in Excel (or a compatible spreadsheet app).
2. **Timing Check:** replace the fictional values in the blue input cells B10:C14 with your own, in seconds, all measured from the same hazard onset.
3. **Error Audit:** clear the fictional demo rows. Delete the contents of A21:G28 and I21:I28 only. **Keep column H**, which holds the formulas that classify each record.
4. Enter one row per reviewed decision. Use the dropdowns in columns C–E.

## Limitations

- Positive timing slack is **necessary, not sufficient**. It doesn't show that oversight is effective or safe.
- The method is internally reviewed by three AI models but **not independently validated**.
- This isn't legal, regulatory or compliance advice, and it isn't a certification.
- All example data is fictional.
- **Compatibility:** the formulas were checked three ways: in the environment that generated the workbook, by independent hand recalculation, and by recalculating the released file in a second spreadsheet calculation engine (including edge cases such as zero slack, zero time to harm and non-numeric entries). The file has **not yet been tested in desktop Microsoft Excel, Google Sheets or LibreOffice**. If something doesn't calculate, please tell us.

## Confidentiality

Don't enter patient-identifying information (PHI), personal data (PII), confidential records or live credentials into this workbook.

## Loading the worked-example dataset

The 40 rows come as two text files, without header rows, because column H of the Error Audit sheet holds formulas that must stay in place.

1. Open `..._columns-A-G.tsv`, copy everything, select cell `A21` on the Error Audit sheet and paste. This fills `A21:G60` and replaces the eight demonstration rows that ship in the workbook.
2. Open `..._column-I.tsv`, copy everything, select cell `I21` and paste. This fills `I21:I60`.
3. Do not paste anything into column H. It calculates each outcome itself.

You should then see, for Natural rows: 22, 2, 1 and 2 in `B6:B9`, 27 adjudicated, 33.3% defective-output acceptance, 8.3% valid-output rejection and 85.2% agreement. For Seeded rows: 4 and 6 in `C8:C9` and 40.0% defective-output acceptance. If you see anything else, please tell us.

## Feedback

We're testing whether a fuller edition would be useful (a proposed price of $39; not yet available for purchase).
Feedback is welcome through the [Three Model Lab LinkedIn page](https://www.linkedin.com/company/threemodellab) or by opening an issue in this repository.

## License

CC BY 4.0. Share and adapt freely, including commercially, with credit to Three Model Lab. Details in [LICENSE.md](LICENSE.md). The Three Model Lab name and logo are not covered.
