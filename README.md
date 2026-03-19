# Sportsipy

**A free sports API written for Python -- pull stats from Sports Reference sites into your applications.**

[![Status: Maintained](https://img.shields.io/badge/status-maintained-blue.svg)]()
[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)]()
[![Version](https://img.shields.io/badge/version-0.6.0-blue.svg)]()

---

## What It Does

Sportsipy scrapes stats from www.sports-reference.com and exposes them through a clean Python API. Built for data analytics and machine learning workflows, it covers major North American sports leagues and international soccer with thousands of queryable metrics -- team records, game results, player stats, scheduling data, and more.

This is an active fork of [roclark/sportsipy](https://github.com/roclark/sportsipy), fixing site layout changes, dependency issues, and failing test cases.

---

## Features

- **Multi-Sport Coverage** -- MLB, NBA, NCAAB, NCAAF, NFL, NHL, and international Football (Soccer)
- **Clean Python API** -- Access team rosters, schedules, box scores, and standings programmatically
- **Data Analytics Ready** -- Returns pandas DataFrames for easy analysis and ML integration
- **Thousands of Metrics** -- Season records, game-level stats, player performance, and more
- **Active Maintenance** -- Ongoing fixes for Sports Reference layout changes

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.7+ |
| Scraping | pyquery, requests, lxml |
| Data | pandas, numpy |
| Parsing | cssselect |

---

## Quick Start

### Installation

This fork is not published on PyPI. Install directly from GitHub:

```bash
pip install git+https://github.com/seang1121/sportsipy.git
```

Or clone and install locally:

```bash
git clone git@github.com:seang1121/sportsipy.git
cd sportsipy
pip install -r requirements.txt
python setup.py sdist bdist_wheel
```

### Usage

```python
from sportsipy.nba.teams import Teams

teams = Teams()
for team in teams:
    print(team.name, team.wins, team.losses)
```

```python
from sportsipy.nba.boxscore import Boxscores

games = Boxscores(1, 2025)  # Week 1 of 2025 season
```

---

## Supported Sports

| Sport | Module | Source |
|-------|--------|--------|
| MLB | `sportsipy.mlb` | baseball-reference.com |
| NBA | `sportsipy.nba` | basketball-reference.com |
| NCAAB | `sportsipy.ncaab` | sports-reference.com/cbb |
| NCAAF | `sportsipy.ncaaf` | sports-reference.com/cfb |
| NFL | `sportsipy.nfl` | pro-football-reference.com |
| NHL | `sportsipy.nhl` | hockey-reference.com |
| Football | `sportsipy.fb` | fbref.com |

---

## Project Structure

```
sportsipy/
├── sportsipy/
│   ├── __init__.py
│   ├── constants.py
│   ├── decorators.py
│   ├── utils.py
│   ├── mlb/
│   ├── nba/
│   ├── ncaab/
│   ├── ncaaf/
│   ├── nfl/
│   ├── nhl/
│   └── fb/
├── setup.py
├── requirements.txt
└── VERSION
```

---

## License

MIT License
