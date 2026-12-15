# To Sleep or Not to Sleep: Latent Factors in Podcasts

**Author:** Martina Gallemí Sánchez  
**Course:** Data Mining — Pompeu Fabra University  
**Project:** Personal Pet Project

## Overview
Every night since 2023, I have listened to podcasts through AirPods to fall asleep without disturbing my family. When I fall asleep, the AirPods fall out and Spotify pauses the playback. This timestamp gives an approximate measure of my sleep latency.

Over 21 nights, I logged my podcast, its genre, its type ("favourite" vs. "filler"), my sleep latency, and my total sleep hours. The goal was to find out whether podcasts I really enjoy keep me awake longer.

## Key Findings
- **Averages can be misleading:** Filler podcasts had a higher mean sleep latency (55.0 min) than favourites (38.9 min), but this was driven by a single 120-minute outlier night.
- **Mann-Whitney U test:** The difference between favourites and fillers was not statistically significant (*p* = 0.557), meaning podcast choice does not reliably change my sleep latency.
- **Z-score outlier detection:** The 120-minute night had a Z-score of 3.55, making it a genuine extreme outlier (not a recording error).
- **Latent Factor Analysis (NMF):** Using Non-negative Matrix Factorization with 2 components, I found two hidden patterns. Factor 1 is driven by sleep latency (weight 2.81). Factor 2 has a strong secondary loading on sleep hours (1.74) with some latency influence (2.22). The "is_favourite" feature had a near-zero weight (0.21), suggesting podcast type has minimal impact on my sleep structure.

## Repository Structure
- `petproject.csv` — the raw 21-night sleep dataset.
- `analysis.ipynb` — the complete Python notebook (data loading, cleaning, Mann-Whitney test, Z-score analysis, NMF, and visualizations).
- `README.md` — this file.

## Dataset Columns
| Column | Description |
|---|---|
| `date` | Night of sleep (ISO date) |
| `day_of_week` | Day of the week |
| `podcast_name` | Podcast show and episode |
| `podcast_genre` | Genre category |
| `podcast_type` | `favourite` or `filler` |
| `start_time` / `stop_time` | Playback start and pause timestamps |
| `sleep_latency_min` | Minutes from start to pause |
| `bedtime` / `wake_time` | Sleep window |
| `total_sleep_hrs` | Approximate hours slept |
| `late_start_flag` | `TRUE` if bedtime was unusually late |

## How to Reproduce
1. Clone this repository.
2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy factor_analyzer
