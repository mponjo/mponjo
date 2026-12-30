# Mponjo

**Software, intelligent agents and trading research, built in Python.**

I design programs that observe, decide and act: agents that play games on a real phone, market-analysis systems that explain their reasoning, and desktop tools that work offline. I test what I build and publish the results, including the ones that did not work.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

## Focus

| Area | What I work on |
|---|---|
| Artificial intelligence and agents | Agents that perceive, decide, act and verify; computer vision; self-play training; game search |
| Intelligent automation | Android control over ADB, real-time control loops, safety limits |
| Algorithm development | Chess engine, constraint solving, rule engines, backtesting without look-ahead |
| Systems architecture | Local-first services, read-only gateways, shared logic for live use and testing |
| Desktop and web applications | tkinter dashboards, local web interfaces, English and Swahili |

## Artificial Intelligence & Intelligent Agents

| Project | Description | Technology | Status |
|---|---|---|---|
| [**Chess AI Bot**](https://github.com/mponjo/chess-ai-bot) | A chess engine written in C, joined to an agent that sees the board on a phone and improves through self-play | C, Python, OpenCV | Active experiment |
| [**Sudoku AI Player**](https://github.com/mponjo/sudoku-ai-player) | Reads a Sudoku from a phone screen, solves it, enters it and checks every digit | Python, NumPy, OpenCV | Working prototype |

## Trading & Financial Technology

| Project | Description | Technology | Status |
|---|---|---|---|
| [**MPONJOLI AI Market Intelligence**](https://github.com/mponjo/mponjoli-ai-market-intelligence) | Read-only market analysis with three explainable engines and optional, validated reasoning by Claude | Python, FastAPI, JavaScript | Working application |
| [**MPONJOLI AI Live Analyst**](https://github.com/mponjo/mponjoli-ai-live-analyst) | Live market-structure analysis on MetaTrader 5 and TradingView | Python, MQL5, Pine Script | Working analysis tool |
| [**Dino Trading Bot**](https://github.com/mponjo/dino-trading-bot) | Trend-following bot with a backtester, a paper account and a desktop panel | Python, tkinter | Experimental |
| [**ISC Trading Bot**](https://github.com/mponjo/isc-trading-bot) | Turns a discretionary trading method into testable rules, with demo auto-trading | Python, JavaScript | Prototype, demo only |
| [**SR Trading Bot**](https://github.com/mponjo/sr-trading-bot) | Support and resistance scanner with a Swahili dashboard | Python, JavaScript | Prototype, demo only |

These projects are for research and education. They are not financial advice, and none of them claims a proven edge.

## Automation & Software Systems

| Project | Description | Technology | Status |
|---|---|---|---|
| [**OpenChart Studio**](https://github.com/mponjo/openchart-studio) | Free charting platform with its own canvas engine, drawing tools, alerts and paper trading | Python standard library, JavaScript, SQLite | Working application |

## Desktop Applications

| Project | Description | Technology | Status |
|---|---|---|---|
| [**Simulia Studio**](https://github.com/mponjo/simulia-studio) | Turns documents into narrated videos in Swahili or English, offline; runs locally with a browser interface | Python, Flask, FFmpeg, Piper | Version 1.0.0 |

## Research & Experimental Projects

| Project | Description | Technology | Status |
|---|---|---|---|
| [**Pure S&R Trading System**](https://github.com/mponjo/pure-sr-trading-system) | A strategy audited by an independent second implementation; the study reports that no edge was found | Python, FastAPI | Research complete |
| [**Football Autonomous Player**](https://github.com/mponjo/football-autonomous-player) | Study of real-time vision and decisions in a football game. NB: the game pictures are not included, so it cannot play straight after a download | Python, OpenCV | Experimental |

## How I Work

- **Evidence first.** Results are measured, and limits are written in each README.
- **Safety by default.** Trading tools start in read-only, signal, paper or demo mode.
- **Private by design.** Applications run locally, and credentials stay out of the code.
