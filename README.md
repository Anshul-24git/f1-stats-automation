# 🏎️ F1 Stats Automation

[![F1 Stats Automation](https://github.com/Anshul-24git/f1-stats-automation/actions/workflows/f1-daily.yml/badge.svg)](https://github.com/Anshul-24git/f1-stats-automation/actions/workflows/f1-daily.yml)

> **Live Formula 1 standings, race results, and season calendar — auto-updated daily by GitHub Actions.**

This repository tracks the current F1 season with comprehensive data including driver & constructor championships, last race results with podium finishers, and a complete season calendar. Data is fetched from the [Jolpica F1 API](https://github.com/jolpica/jolpica-f1) (successor to the retired Ergast API) and committed automatically.

### ✨ Features

- 🏆 **Championship Battle** — Top 5 title contenders with points gaps
- 🏁 **Last Race Results** — Top 10 finishers with fastest lap indicator
- 🏎️ **Full Driver Standings** — Complete championship table
- 🏗️ **Constructor Standings** — Team championship rankings
- 📅 **Season Calendar** — Every race with completion status
- 📊 **Season Stats** — Races completed, remaining, live update timestamps
- 🤖 **Fully Automated** — Daily updates via GitHub Actions, zero maintenance

### 🔧 How It Works

1. A GitHub Actions workflow runs daily at 07:00 UTC (and can be triggered manually)
2. The Python script fetches live data from the Jolpica F1 API
3. JSON data files in [`data/`](data/) are updated only when standings change
4. This README is regenerated with the latest stats
5. Changes are committed and pushed automatically

---

<!-- F1_AUTO_START -->
Season Status: 2026 in progress

**Last Race:** Qatar Grand Prix (Round 22) - Lusail International Circuit, Qatar (Nov 29)
**Next Race:** Abu Dhabi Grand Prix (Round 23) - Yas Marina Circuit, UAE (Dec 6)

**Drivers' Leader:** Andrea Kimi Antonelli - 427.0 pts (10 wins)
**Constructors' Leader:** Mercedes - 709.0 pts (13 wins)

📊 22 races completed | 1 remaining | Last updated: Dec 06, 2026 16:08 UTC

## 🏆 Championship Battle

| Driver | Team | Points | Gap to Leader |
| --- | --- | ---: | --- |
| 🥇 Andrea Kimi Antonelli | Mercedes | 427 | — |
| 🥈 Max Verstappen | Red Bull | 316 | -111 pts |
| 🥉 George Russell | Mercedes | 282 | -145 pts |
| 4 Lewis Hamilton | Ferrari | 275 | -152 pts |
| 5 Lando Norris | McLaren | 274 | -153 pts |

## 🏁 Last Race: Qatar Grand Prix (Round 22)

| Pos | Driver | Team | Time/Status | Points |
| --- | --- | --- | --- | ---: |
| 🥇 | Andrea Kimi Antonelli ⚡ | Mercedes | 1:23:58.209 | 25 |
| 🥈 | George Russell | Mercedes | +31.476 | 18 |
| 🥉 | Oscar Piastri | McLaren | +33.017 | 15 |
| 4 | Max Verstappen | Red Bull | +34.254 | 12 |
| 5 | Lando Norris | McLaren | +39.131 | 10 |
| 6 | Lewis Hamilton | Ferrari | +57.518 | 8 |
| 7 | Charles Leclerc | Ferrari | +58.001 | 6 |
| 8 | Isack Hadjar | Red Bull | +59.323 | 4 |
| 9 | Liam Lawson | RB F1 Team | +22.479 | 2 |
| 10 | Gabriel Bortoleto | Audi | +27.015 | 1 |

## 🏎️ Drivers' Championship — 2026

| Pos | Driver | Team | Points | Wins |
| ---: | --- | --- | ---: | ---: |
| 1 | Andrea Kimi Antonelli | Mercedes | 427 | 10 |
| 2 | Max Verstappen | Red Bull | 316 | 4 |
| 3 | George Russell | Mercedes | 282 | 3 |
| 4 | Lewis Hamilton | Ferrari | 275 | 1 |
| 5 | Lando Norris | McLaren | 274 | 3 |
| 6 | Charles Leclerc | Ferrari | 256 | 1 |
| 7 | Oscar Piastri | McLaren | 182 | 0 |
| 8 | Isack Hadjar | Red Bull | 126 | 0 |
| 9 | Liam Lawson | RB F1 Team | 91 | 0 |
| 10 | Pierre Gasly | Alpine F1 Team | 52 | 0 |
| 11 | Arvid Lindblad | RB F1 Team | 38 | 0 |
| 12 | Franco Colapinto | Alpine F1 Team | 35 | 0 |
| 13 | Oliver Bearman | Haas F1 Team | 23 | 0 |
| 14 | Gabriel Bortoleto | Audi | 15 | 0 |
| 15 | Nico Hülkenberg | Audi | 14 | 0 |
| 16 | Carlos Sainz | Williams | 11 | 0 |
| 17 | Esteban Ocon | Haas F1 Team | 7 | 0 |
| 18 | Fernando Alonso | Aston Martin | 7 | 0 |
| 19 | Alexander Albon | Williams | 5 | 0 |
| 20 | Yuki Tsunoda | RB F1 Team | 1 | 0 |
| 21 | Ryo Hirakawa | Haas F1 Team | 1 | 0 |
| 22 | Lance Stroll | Aston Martin | 0 | 0 |
| 23 | Valtteri Bottas | Cadillac F1 Team | 0 | 0 |
| 24 | Sergio Pérez | Cadillac F1 Team | 0 | 0 |
| 25 | Rafael Camara | Haas F1 Team | 0 | 0 |

## 🏗️ Constructors' Championship — 2026

| Pos | Team | Points | Wins |
| ---: | --- | ---: | ---: |
| 1 | Mercedes | 709 | 13 |
| 2 | Ferrari | 531 | 2 |
| 3 | Red Bull | 456 | 4 |
| 4 | McLaren | 456 | 3 |
| 5 | RB F1 Team | 116 | 0 |
| 6 | Alpine F1 Team | 87 | 0 |
| 7 | Haas F1 Team | 31 | 0 |
| 8 | Audi | 29 | 0 |
| 9 | Williams | 16 | 0 |
| 10 | Aston Martin | 7 | 0 |
| 11 | Cadillac F1 Team | 0 | 0 |

## 📅 Season Calendar — 2026

| Round | Race | Circuit | Date | Status |
| ---: | --- | --- | --- | --- |
| 1 | Australian Grand Prix | Albert Park Grand Prix Circuit | Mar 8 | ✅ Completed |
| 2 | Chinese Grand Prix | Shanghai International Circuit | Mar 15 | ✅ Completed |
| 3 | Japanese Grand Prix | Suzuka Circuit | Mar 29 | ✅ Completed |
| 4 | Miami Grand Prix | Miami International Autodrome | May 3 | ✅ Completed |
| 5 | Canadian Grand Prix | Circuit Gilles Villeneuve | May 24 | ✅ Completed |
| 6 | Monaco Grand Prix | Circuit de Monaco | Jun 7 | ✅ Completed |
| 7 | Barcelona Grand Prix | Circuit de Barcelona-Catalunya | Jun 14 | ✅ Completed |
| 8 | Austrian Grand Prix | Red Bull Ring | Jun 28 | ✅ Completed |
| 9 | British Grand Prix | Silverstone Circuit | Jul 5 | ✅ Completed |
| 10 | Belgian Grand Prix | Circuit de Spa-Francorchamps | Jul 19 | ✅ Completed |
| 11 | Hungarian Grand Prix | Hungaroring | Jul 26 | ✅ Completed |
| 12 | Dutch Grand Prix | Circuit Park Zandvoort | Aug 23 | ✅ Completed |
| 13 | Italian Grand Prix | Autodromo Nazionale di Monza | Sep 6 | ✅ Completed |
| 14 | Spanish Grand Prix | Madring | Sep 13 | ✅ Completed |
| 15 | Azerbaijan Grand Prix | Baku City Circuit | Sep 26 | ✅ Completed |
| 16 | Bahrain Grand Prix in Malaysia | Sepang International Circuit | Oct 4 | ✅ Completed |
| 17 | Singapore Grand Prix | Marina Bay Street Circuit | Oct 11 | ✅ Completed |
| 18 | United States Grand Prix | Circuit of the Americas | Oct 25 | ✅ Completed |
| 19 | Mexico City Grand Prix | Autódromo Hermanos Rodríguez | Nov 1 | ✅ Completed |
| 20 | Brazilian Grand Prix | Autódromo José Carlos Pace | Nov 8 | ✅ Completed |
| 21 | Las Vegas Grand Prix | Las Vegas Strip Street Circuit | Nov 22 | ✅ Completed |
| 22 | Qatar Grand Prix | Lusail International Circuit | Nov 29 | ✅ Completed |
| 23 | Abu Dhabi Grand Prix | Yas Marina Circuit | Dec 6 | 🔜 Next Race |

---
> 🤖 Auto-updated by [GitHub Actions](../../actions) using the [Jolpica F1 API](https://github.com/jolpica/jolpica-f1) | [View raw data](data/)
<!-- F1_AUTO_END -->


<!-- F1_LEADER -->
🏁 Current F1 leader (2026): Andrea Kimi Antonelli - 427 pts, 10 wins
