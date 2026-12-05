# Marketing Campaign Performance Analysis

**Fictional PH food delivery brand | Jan–Jun 2026 | Excel + Power BI**

![Dashboard preview](dashboard/dashboard_preview.png)

## Business problem
Ad spend is high across five channels, but it's unclear which channels,
campaigns, segments and cities earn their budget. This project finds where
spend is efficient, where it isn't, and what to change.

## Key findings
- Influencer and TikTok take 44% of spend but return only 1.3x–1.5x ROAS
  (overall 4.00x).
- Email (~19.6x) and Google Ads (~8.1x) are the most efficient channels.
- Returning customers are the most efficient segment (4.49x).
- Cebu's strong ROAS is largely a channel-mix effect (49% of spend on Google).

## Recommendations
1. Cut Influencer and TikTok spend in phases (start with 25%) and shift it
   to Google Ads and Email.
2. Test more Google Ads spend in Cebu City for 4 weeks.
3. Gradually trim Desserts and Beverages spend toward Rice Meals and Combo Meals.

## What I did
- Cleaned the data: removed 6 duplicates (260 → 254 rows), standardized channel
  names, labeled blanks as "Unknown", and logged every change.
- Calculated CTR, conversion rate, CPC, CPA, AOV and ROAS with SUMIFS and
  pivot tables; tied summary tables back to the cleaned data.
- Ran an IQR outlier check on ROAS (23 high-ROAS rows, none errors).
- Built a Power BI dashboard with KPI cards and ROAS views by channel,
  campaign, city, segment, category and month.

## Files
| Folder | Contents |
|---|---|
| `data/` | Raw fictional dataset (CSV) |
| `analysis/` | Excel workbook: cleaning log, KPIs, pivots, insights |
| `dashboard/` | Power BI file, PDF and preview image |
| `case_study/` | One-page case study (PDF) |

## Limitations
Fictional data, six months only. ROAS is revenue per peso of ad spend, not
profit. Impact estimates are directional and should be validated by a
4-week test.

## Tools
Excel (SUMIFS, pivot tables), Power BI

## Author
Andrew Mark Guirao | [LinkedIn](https://www.linkedin.com/in/andrew-mark-guirao-aa9389381/) | [Email](guirao.andrew@gmail.com)
