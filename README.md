```python
  /000000  /00
 /00__  00|__/
| 00  \__/ /00 /0000000   /000000  /0000000   /0000000  /000000
| 0000    | 00| 00__  00 |____  00| 00__  00 /00_____/ /00__  00
| 00_/    | 00| 00  \ 00  /0000000| 00  \ 00| 00      | 00000000
| 00      | 00| 00  | 00 /00__  00| 00  | 00| 00      | 00_____/
| 00      | 00| 00  | 00|  0000000| 00  | 00|  0000000|  0000000
|__/      |__/|__/  |__/ \_______/|__/  |__/ \_______/ \_______/
```

# About

`finance` is a personal finance management tool for the [Omni framework](https://github.com/omnishell/omni). It tracks income, expenses, recurring transactions, balances, reports, and exports across multiple profiles and categories.

# Install

## Dependencies

- `bash`
- `awk`
- `date`
- `sha256sum` (or `shasum` / `md5sum`)
- Optional: `xdg-open` (for `finance plot html --open`)

## Installation

```bash
omni providers install omni
omni tools use finance --provider omni
```

# Basic Usage

```bash
# Create a profile and categories
finance profile new personal -d "Personal finances"
finance type new salary
finance type new rent
finance type use salary -p personal
finance type use rent -p personal

# Record income and expenses
finance entrada new 5000 -p personal -t salary -m "Monthly salary"
finance saida new 1200 -p personal -t rent -m "Rent"

# Check balance and export data
finance saldo personal
finance export personal -f csv -o report.csv
```

# Docs

For more details, see [docs/](docs/) or execute `omni doc finance`.
