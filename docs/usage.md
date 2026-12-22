# Omni Finance (`finance`)

# About

`finance` is a personal finance manager for the [Omni Shell Framework](https://github.com/omnishell/omni). It tracks profiles, transaction types, income entries, expenses, recurring transactions, balances, charts, dashboards, and CSV/JSON exports using plain Bash and `awk`.

## Features

- Multiple independent financial profiles with a default/active profile.
- Global and per-profile categories/types.
- Income (`entrada`) and expense (`saida` / `gasto`) records with date, type, value, and message.
- Recurring transactions with configurable intervals (`dmy`).
- Balance reports by period and type.
- Terminal timeline and category charts, plus an HTML dashboard.
- CSV and JSON export.
- Dynamic tab completion.

# Install

## Via the Official `omni` Provider

```bash
omni providers install omni
omni tools use finance --provider omni
```

## From a Local Directory

```bash
omni tools use -p /path/to/omni/finance
```

## Directly from GitHub

```bash
omni tools use -u https://github.com/omnishell/finance.git
```

# Usage

```bash
finance <command> [subcommand] [args]
```

## Data Storage

Data is stored under `${OMNI:-$HOME/.omni}/tools/finance`:

| Path | Purpose |
| :--- | :--- |
| `profiles.db` | Registered profiles and descriptions |
| `default_profile` | Active default profile |
| `types.db` | Global transaction types |
| `profiles/<profile>/types.db` | Types linked to a profile |
| `profiles/<profile>/entradas.db` | Income records |
| `profiles/<profile>/gastos.db` | Expense records |
| `profiles/<profile>/entradas_rec.db` | Recurring income |
| `profiles/<profile>/gastos_rec.db` | Recurring expenses |

Dates accept `YYYY`, `YYYY-MM`, or `YYYY-MM-DD` with `-d/--date`, or explicit ranges with `--from` / `--to`. Values are positive decimal amounts (up to two decimal places).

## 1. Profiles (`finance profile`)

```bash
finance profile ls
finance profile new <profile> [-d|--desc <description>]
finance profile use <profile>
finance profile rm <profile>
```

The first profile created becomes the default. Operations targeting another profile are selected with `-p/--profile` when needed.

## 2. Types (`finance type`)

```bash
finance type ls [-p|--profile <profile>]
finance type new <type>
finance type use <type> -p|--profile <profile>
finance type rm <type>
```

A type must be linked to a profile before it can be used by that profile's records. Removing a type also unlinks it from all profiles.

## 3. Income and Expenses (`entrada` / `saida`)

`saida` accepts `gasto` as an alias.

```bash
finance entrada new <value> -p <profile> -t <type> [-m <message>] [-d <date>]
finance entrada ls [-p <profile>] [-l <N>] [-d <date>] [--from <date>] [--to <date>] [-t <type>] [-q <text>]
finance entrada rm <id> [-p <profile>]

finance saida new <value> -p <profile> -t <type> [-m <message>] [-d <date>]
finance saida ls [-p <profile>] [-l <N>] [-d <date>] [--from <date>] [--to <date>] [-t <type>] [-q <text>]
finance saida rm <id> [-p <profile>]
```

Listings are sorted newest first, support text search on ID/message (`-q`), and print a total row.

## 4. Recurring Transactions (`rec`)

```bash
finance entrada rec new <name> -p <profile> -v <value> -i <N><d|m|y> \
  [--from <date>] [--to <date>] [-t <type>] [-m <message>]
finance entrada rec ls [-p <profile>]
finance entrada rec rm <name|id> [-p <profile>]

finance saida rec new <name> -p <profile> -v <value> -i <N><d|m|y> \
  [--from <date>] [--to <date>] [-t <type>] [-m <message>]
finance saida rec ls [-p <profile>]
finance saida rec rm <name|id> [-p <profile>]
```

Intervals use a number followed by `d` (days), `m` (months), or `y` (years), for example `15d`, `1m`, `1y`. Recurrences without `--to` continue indefinitely and are expanded when listings, balances, plots, and exports are generated.

## 5. Balance (`finance saldo`)

```bash
finance saldo [<profile>] [-d <date>] [--from <date>] [--to <date>] [-t <type>]
finance balance [<profile>] ...
```

Prints total income, total expenses, net balance, and a breakdown by type.

## 6. Charts and Dashboard (`finance plot`)

```bash
finance plot [timeline|types|html] [<profile>] \
  [-g|--granularity <d|m|y>] \
  [-k|--kind <entrada|saida|all>] \
  [-d|--date <date>] [--from <date>] [--to <date>] \
  [-o|--output <file>] [--open]
finance chart ...   # alias
finance viz ...     # alias
```

- `timeline` renders an ASCII cash-flow timeline by day, month, or year.
- `types` renders category distributions.
- `html` generates an HTML dashboard (default profile output: `profiles/<profile>/dashboard.html`) using Chart.js. `--open` opens it with the `open` tool or `xdg-open`.

## 7. Export (`finance export`)

```bash
finance export [<profile>] [-f|--format <csv|json>] [-o|--output <file>] \
  [--from <date>] [--to <date>]
```

Exports generated income and expense records. Without `-o`, the output is printed to stdout.

## Examples

```bash
finance profile new personal -d "Personal finances"
finance type new salary
finance type new rent
finance type use salary -p personal
finance type use rent -p personal

finance entrada new 5000 -p personal -t salary -m "Monthly salary"
finance saida new 1200 -p personal -t rent -m "Rent"

finance entrada rec new salary -p personal -t salary -v 5000 -i 1m
finance saida rec new rent -p personal -t rent -v 1200 -i 1m

finance saldo personal --from 2026-01 --to 2026-12
finance plot timeline personal -g m
finance plot html personal --open
finance export personal -f json -o finances.json
```
