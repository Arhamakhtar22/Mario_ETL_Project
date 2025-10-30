This project demonstrates a complete ETL pipeline built using the Medallion Architecture (Bronze → Silver → Gold) to clean, transform, and analyze data from multiple CSV and JSONL sources.

The dataset is inspired by Mario Kart–style gameplay metrics, containing details about players, teams, power-ups, lives, levels, and performance across different worlds.

Bronze Layer — Data Ingestion

- Combines all CSV and JSONL files into a single unified DataFrame.
- Adds metadata columns (file_name, loadDatetimeStamp) for traceability.
- Saves

Silver Layer — Data Cleaning & Standardization

- Fills missing values with smart defaults.
- Fixes punctuation and case issues.
- Uses Jaccard similarity to identify and correct misspelled player names.
- Normalizes data types (string, int32, bool).
- Applies consistent formatting (e.g. title case, stripped spaces).

  Gold Layer — Analytics & Reporting

The Gold layer creates aggregated reports for insights and dashboards.

| Report                        | Description                                            |
| ----------------------------- | ------------------------------------------------------ |
| `gold_team_summary`           | Total team points, average rank, and total coins spent |
| `gold_player_points`          | Total team points earned by each player                |
| `gold_player_powerups`        | Count and average power-ups used per player            |
| `gold_world_lives_lost`       | Average lives lost per world                           |
| `gold_top_player_per_team`    | Highest-scoring player per team                        |
| `gold_vehicle_popularity`     | Popularity (usage count & %) of each vehicle type      |
| `gold_player_risk_report`     | Total lives lost per player (risk ranking)             |
| `gold_world_levels_completed` | Total & average levels completed per world             |
| `gold_team_hits_by_enemies`   | Total & average hits per team                          |
| `gold_team_coins_spent`       | Total coins spent in Toad Town by team                 |

