# TEMP-OIL｜福岡 最高気温 ＆ 世界・北米 原油リグ・WTI 観測データ

- **最終自動更新**: `2026-12-19 15:11 JST`
- **出典**: 気象データ (Open-Meteo / 福岡・博多区) ／ 原油・リグデータ (U.S. EIA / Baker Hughes)
- **更新方式**: 自動同期により常に最新データのみを保持しています。

## 1. 原油リグ稼働数 ＆ WTI・在庫（最新スナップショット）

**最新観測日**: `2026-12-11`

| 指標 | 最新値 | 前週値 / 最新年月 | 前週差 | 単位 |
| --- | --- | --- | --- | --- |
| 米国 総リグ稼働数 | 608 | 607 | +1 | 基 |
| 米国 原油リグ稼働数 | 472 | 470 | +2 | 基 |
| 米国 天然ガスリグ稼働数 | 126 | 127 | -1 | 基 |
| WTI 原油スポット価格 | $82.89 | $85.35 | -$2.46 | $/bbl |
| Brent 原油スポット価格 | $93.49 | $99.13 | -$5.64 | $/bbl |
| クッシング 原油ターミナル在庫 | 24,234 | 24,491 | -257 | 千bbl |
| 全米 商業原油在庫 | 422,481 | 424,555 | -2,074 | 千bbl |
| 世界 合計リグ稼働数 | 1,965 | 2026-11 | 31.55 | 基 |

### 原油・リグデータ一覧 (`oil/`)

| ファイル | 元シート | 内容 | 行数 |
| :--- | :--- | :--- | ---: |
| [`oil/01_dashboard.csv`](./oil/01_dashboard.csv) | ダッシュボード | 最新スナップショット・年次推移サマリー | 32 |
| [`oil/02_na_weekly_summary.csv`](./oil/02_na_weekly_summary.csv) | 北米週次_推移 | 主要シェール鉱区別・週次季節性マトリクス | 74 |
| [`oil/03_world_monthly_summary.csv`](./oil/03_world_monthly_summary.csv) | 世界地域・国別_月次 | 世界地域別・主要産油国別 年平均推移 | 36 |
| [`oil/04_log_us_weekly.csv`](./oil/04_log_us_weekly.csv) | Log_US_Weekly | 米国週次ローデータ（リグ・WTI・Brent・在庫） | 2,308 |
| [`oil/05_log_na_basin_weekly.csv`](./oil/05_log_na_basin_weekly.csv) | Log_NA_Basin_Weekly | 北米シェール鉱区別 週次ローデータ | 13,241 |
| [`oil/06_log_world_monthly.csv`](./oil/06_log_world_monthly.csv) | Log_World_Monthly | 世界地域・国別 月次ローデータ | 8,449 |

## 2. 福岡（博多区）最高気温データ一覧 (`temp/`)

| ファイル | 元シート | 内容 | 行数 |
| :--- | :--- | :--- | ---: |
| [`temp/01_summary.csv`](./temp/01_summary.csv) | サマリー | 四半期別・年間・月別 最高気温サマリー | 30 |
| [`temp/02_daily_matrix.csv`](./temp/02_daily_matrix.csv) | 日別マトリクス | 日別最高気温マトリクス（2017年〜） | 367 |
| [`temp/03_log_daily.csv`](./temp/03_log_daily.csv) | Log | 日次最高気温ローデータ | 3,640 |
