# XMART Stock & Promo Dashboard 庫存與促銷儀表板

Part of the XMART dashboards. Go back to the main page with the **🏠 Home** button (top-right), or open https://angelinaputri23.github.io/XMART_Dashboard/.

| Dashboard | Data source |
|---|---|
| 📈 Sales 門市業績 | Sales Google Sheet |
| 📦 **Stock & Promo 庫存與促銷 (this one)** | **Stock & Promo Google Sheet** |
| ⭐ Loyalty Points & LELE 點數與 LELE | Member Google Sheet |

## What's inside 內容

- **Stock & Promo 庫存與促銷**: stock per branch from NEC, the list of products that are empty at every branch and not being ordered, and the "Last synced" light.
- **Promo Calculator 促銷試算**: test a promo price before you run it.
- **Promo Tracker 促銷追蹤**: sets sold per promo code (BOGO, 39, combos…), by day and by branch, with a calendar picker for week, 2 weeks, month or custom dates.

## Files 檔案

| File | What it is |
|---|---|
| `index.html` | The dashboard (one file) |
| `data/snapshot.json` | Backup copy of the data. Only used if the Google Sheet can't be reached. |
| `README.md` | This guide |

## Where the data comes from 資料來源

The dashboard reads the **Stock & Promo Google Sheet** live every time you open or refresh it (only `Paste_CMS` is read from the Sales Sheet, to know which products are still selling):
`https://docs.google.com/spreadsheets/d/1bsk-Sb8VyR0VYLqbPejX6ydis6rjDJI27eA4DKYAu5M/edit`

Tabs it reads:

| Tab | Used for |
|---|---|
| `Stock_Report` | Stock per branch (from NEC) |
| `Paste_Promo` | Promo sales export |
| `Promo_Watch` | Promo codes you want to follow |
| `Category_Map` | Product categories |
| `Paste_CMS` (Sales Sheet) | CMS sales, to know which products are still selling |

The Sheet must be shared as **Anyone with the link → Viewer**, or the dashboard can't read it.

## Updating 更新資料

1. Paste the new NEC stock export into `Stock_Report` (and promo data into `Paste_Promo`).
2. Open the dashboard and click **Refresh**. The "Last synced" light turns green when the new data is loaded.

Nothing on GitHub needs to change when you update data.

## Changing the Sheet 更換試算表

If you ever move the data to a different Google Sheet, open `index.html`, search for `STOCK_SHEET_ID`, and replace the ID between the quotes with the new one (the part between `/d/` and `/edit` in the Sheet link).

## Publishing on GitHub Pages

Settings → Pages → Source: **Deploy from a branch**, Branch: **main** / **(root)** → Save. After 1–2 minutes the site is live at `https://angelinaputri23.github.io/<repo-name>/`.
