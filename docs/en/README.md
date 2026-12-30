<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# xlsx

**Read and write Excel workbooks**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Reading and writing .xlsx files (ECMA-376): cells, formulas, styles and sheets, right-to-left sheets included.

## Features

- Text, numbers, booleans, errors and dates
- Formulas with their saved values; shared formulas are given to each cell when a file is read
- Fonts, fills, borders, alignment, reading order and number formats
- Right-to-left sheets, hidden sheets, frozen rows and columns
- Merged cells, links, filters, defined names and file properties
- A workbook is checked before it is written, so that nothing the format does not allow is written

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add xlsx
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `xlsx.workbook` | `مصنفات_إكسل.مصنف` | The workbook, its sheets, styles and names |
| `xlsx.worksheet` | `مصنفات_إكسل.ورقة` | A sheet, its rows and columns |
| `xlsx.cell` | `مصنفات_إكسل.خلية` | Cells, their values and names, and ranges |
| `xlsx.style` | `مصنفات_إكسل.نمط` | How cells look |
| `xlsx.dates` | `مصنفات_إكسل.تواريخ` | Dates and the numbers that keep them |
| `xlsx.formula` | `مصنفات_إكسل.صيغة` | Moving the references of a formula |
| `xlsx.reader.workbook` | `مصنفات_إكسل.قارئ.مصنف` | Reading |
| `xlsx.writer.workbook` | `مصنفات_إكسل.كاتب.مصنف` | Writing |
| `xlsx.error` | `مصنفات_إكسل.أخطاء` | Errors |

## Notes

- Formulas are not calculated; the program that opens the file does it.
- Text never becomes a formula, even when it starts with an equals sign. That does not protect someone who exports the sheet to CSV and opens it again.
- Charts, images, comments, tables, conditional formats, data validation, page setup, chart sheets, macros and fonts inside a text are not modelled. A file that is read and written again keeps them as they were.
- They stay with their file: a sheet added to another workbook goes without them, and a second copy of a sheet in its own workbook goes without its images, comments and tables.
- A digital signature is not kept, for the file is no longer the one that was signed. Of a file of the strict edition of the standard, only what the package models is kept.
- Dates in a workbook have no time zone.

## License

[MIT](../../LICENSE)
