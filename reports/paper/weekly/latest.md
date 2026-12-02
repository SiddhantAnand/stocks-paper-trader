# Weekly paper-trading review - 2026-W49 (week of 2026-11-30)

Config version 1 | hold 1 | target +4.0% | stop -3.0% | threshold now 1.8 | risk x0.5 | shadow: {'policy': 'h1', 'hold': 1, 'tp': 4.0, 'sl': 3.0, 'thr': 0.4, 'slots': 2, 'started': '2026-10-16', 'evidence': {'oos': '2025-11..2026-10', 'trades': 252, 'avg_net': 0.6, 'win': 51.6, 'pf': 1.46, 'total': 101.5, 'wk8_median': 7.8, 'wk8_worst': -9.1, 'maxdd': -14.3}, 'name': 'score bar 0.4, up to 2 stocks, hold 1 day(s), target +4.0%, stop-loss -3.0%'}

## This week vs whole run
| book | week trades | week win% | week avg % | week P&L | total trades | total win% | total avg % | PF | equity |
|---|---|---|---|---|---|---|---|---|---|
| main | 0 | - | - | - | 28 | 53.6 | 0.29 | 1.21 | 102,171 |
| lookalike | 0 | - | - | - | 28 | 42.9 | -0.72 | 0.66 | 93,280 |
| shadow | 2 | 50.0 | 0.52 | 239 | 34 | 32.4 | -0.54 | 0.66 | 94,077 |

Research expectation: avg 0.85% / trade, win 55.6%, PF 1.73. Evidence: 28 main trades of ~80 needed for a confident verdict.

## Trades closed this week
| book   | sym     | entry_date   | exit_date   |   entry_px |   exit_px | reason   |   ret_net |     pnl |   pred |   analog_avg |   cfg_ver | lesson                                                                            |
|:-------|:--------|:-------------|:------------|-----------:|----------:|:---------|----------:|--------:|-------:|-------------:|----------:|:----------------------------------------------------------------------------------|
| shadow | TECHM   | 2026-11-30   | 2026-12-01  |      923   |    920.75 | time     |     -0.59 | -137.01 |  1.034 |       -2.751 |         1 | no follow-through, small time-exit loss (costs); historical analogs were negative |
| shadow | KTKBANK | 2026-11-30   | 2026-12-01  |      321.8 |    328.15 | time     |      1.62 |  376.11 |  0.477 |       -0.595 |         1 | worked: time; entered on -4.0% day, close-in-range 0.01, pred +0.48               |

## Learning log this week
| date       |   train_rows |   thr |   risk_mult |   labelled |   corr |   above_thr |   above_thr_avg |   below_thr_avg |
|:-----------|-------------:|------:|------------:|-----------:|-------:|------------:|----------------:|----------------:|
| 2026-11-30 |        55735 |   1.4 |         0.5 |       3928 |  0.124 |          50 |           -0.11 |           -0.49 |
| 2026-12-01 |        55903 |   1.6 |         0.5 |       4022 |  0.124 |          50 |           -0.11 |           -0.47 |
| 2026-12-02 |        55913 |   1.8 |         0.5 |       4113 |  0.126 |          50 |           -0.11 |           -0.49 |

## Equity this week
| date       |   lookalike |   main |   shadow |
|:-----------|------------:|-------:|---------:|
| 2026-11-30 |     93280.3 | 102171 |  94633   |
| 2026-12-01 |     93280.3 | 102171 |  94076.6 |
| 2026-12-02 |     93280.3 | 102171 |  94076.6 |

## Review checklist (/weekly-review)
- Data problems: missing bars, odd prices, failed runs in data/paper/log.txt
- News or results around each losing trade (was it predictable?)
- Live results vs research expectation; do not change settings on fewer than ~20 trades
- Any change must pass research.py walk-forward, or run as a shadow book first
