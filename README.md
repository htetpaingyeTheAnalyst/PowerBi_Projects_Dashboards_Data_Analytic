# Hotel Booking Analysis: Cancellations, Revenue & Seasonality

An end-to-end data analysis project in **Excel, Power Query and Power BI**: profiling and cleaning 119,390 raw hotel booking records, then building a two-page interactive dashboard that answers where bookings come from, when revenue peaks, and which bookings are most likely to be cancelled.

## Dashboard Preview

### Page 1: Booking Performance
![Booking Performance dashboard](/Images/Page1.png)

### Page 2: Cancellation Analysis
![Cancellation Analysis dashboard](/Images/Page2.png)

---

## Project Overview

| | |
|---|---|
| **Business problem** | Hotels lose revenue when bookings are cancelled. Which bookings are most at risk, and when does demand and pricing peak? |
| **Dataset** | Hotel Booking Demand dataset (Antonio, Almeida & Nunes, 2019), available on Kaggle |
| **Hotels** | City Hotel and Resort Hotel (Portugal) |
| **Period** | July 2015 to August 2017 |
| **Raw size** | 119,390 rows x 32 columns |
| **Clean size** | 86,618 rows x 38 columns |
| **Tools** | Excel, Power Query, DAX, Power BI Desktop |

## Key Findings

**Booking performance**
- **Seasonality:** Bookings and ADR peak in July-August (10-11K bookings, ADR $138-153) and drop in January and November-December (about 5K bookings, ADR $72-85). Summer rates are roughly double winter rates.
- **Hotels:** City Hotel takes 61% of bookings (53K) vs 39% for Resort Hotel (34K).
- **Channels:** Online travel agents bring 59% of bookings; online plus offline agents together bring 75%. Direct bookings are only 13%.
- **Customers:** Transient guests are 82% of bookings, so demand is driven by individual travelers rather than contracts or groups.
- **Markets:** Portugal alone accounts for about 31% of bookings. The top 5 markets (Portugal, UK, France, Spain, Germany) make up about two-thirds of all bookings.

**Cancellations (overall rate: 27.7%)**
- **Lead time is the strongest signal:** cancellation rises from 8.5% for bookings made 0-7 days ahead to 41% for bookings made over a year ahead, nearly 5x higher.
- **Channel:** Online TA cancels 35.5% of bookings, nearly 3x the rate of Corporate (12.2%), Direct (14.8%) and Offline TA/TO (14.9%).
- **Hotel:** City Hotel cancels 30% vs 24% for Resort Hotel, and accounts for about two-thirds of all cancelled bookings.
- **Season:** Cancellations are highest in July-August (about 32%) and lowest in November (21.4%).
- **Customer type:** Transient guests cancel 30.3% of the time vs 7.8% for Group bookings.

## Recommendations

1. **Tighten policies on long lead-time bookings:** stricter cancellation terms or deposits for bookings made more than 90 days ahead, where cancellation exceeds 35%.
2. **Reduce dependence on Online TA:** it is the largest channel but also the least reliable. Incentivize direct booking (14.8% cancellation) to improve revenue certainty.
3. **Plan overbooking and pricing for summer:** July-August has the highest demand, the highest ADR and the highest cancellation risk, so overbooking buffers and dynamic pricing matter most here.
4. **Target City Hotel first** for cancellation-reduction efforts, since it generates about two-thirds of cancelled bookings.

---

## Data Cleaning Process

I profiled the raw data first, then cleaned it in **Power Query**, documenting the reason for each step. The full step-by-step log is in [`Hotel_Bookings_Cleaning_Steps.pdf`](Hotel_Bookings_Cleaning_Steps.pdf).

| # | Issue found | Action | Reason | Rows affected |
|---|---|---|---|---|
| 1 | Hidden spaces in text columns | Trimmed text | Prevents identical categories from splitting in group-bys | 0 found |
| 2 | Exact duplicate rows | Removed | Duplicates double-count bookings and cancellations | 31,994 |
| 3 | Missing `children` | Filled with 0, set to whole number | Only 4 rows; 0 is the most common value | 4 |
| 4 | Missing `country` | Filled with "Unknown" | Keeps the rows without guessing nationality | 452 |
| 5 | Missing `agent` | Filled with 0 (no agent) | Blank means the booking did not use an agent | 12,193 |
| 6 | `company` 94% empty | Replaced with flag `booked_via_company` | Too sparse to use as an ID, but the flag keeps the signal | 82,137 |
| 7 | "Undefined" labels | `meal` to SC; segment and channel to Unknown | Documentation defines Undefined meal as SC | 499 |
| 8 | Date split over 3 columns | Built `arrival_date` and `arrival_month_num` | Enables time analysis and correct month sorting | all |
| 9 | Bookings with 0 guests | Removed | Not valid bookings | 166 |
| 10 | Bookings with 0 nights | Removed | No stay took place | 591 |
| 11 | Impossible ADR (negative, and 5,400) | Removed | Errors or extreme outliers that distort averages | 2 |
| 12 | Implausible party sizes (up to 55 adults) | Removed | Likely entry errors | 15 |
| 13 | ADR = 0 bookings | Kept and flagged (`adr_zero_flag`) | Real bookings (likely complimentary) but should be excluded from revenue metrics | 1,040 |
| 14 | Duplicates created after dropping `company` | Re-ran duplicate removal | Ensures zero duplicates in the final table | 4 |

**Result:** 0 missing values, 0 duplicates, correct data types.

**Columns added:** `arrival_date`, `arrival_month_num`, `total_nights`, `total_guests`, `total_revenue` (ADR x nights), `adr_zero_flag`, `booked_via_company`, and a lead-time bucket (0-7, 8-30, 31-90, 91-180, 181-365, 365+).

## DAX Measures

```DAX
Total Bookings = COUNTROWS(Hotel_Bookings)

Cancelled Bookings = SUM(Hotel_Bookings[is_canceled])

Cancellation Rate = DIVIDE([Cancelled Bookings], [Total Bookings])

Avg ADR =
CALCULATE(
    AVERAGE(Hotel_Bookings[adr]),
    Hotel_Bookings[adr_zero_flag] = 0
)

Revenue =
CALCULATE(
    SUM(Hotel_Bookings[total_revenue]),
    Hotel_Bookings[is_canceled] = 0,
    Hotel_Bookings[adr_zero_flag] = 0
)

Average Lead Time = AVERAGE(Hotel_Bookings[lead_time])
```

## Dashboard Design

- **Page 1, Booking Performance:** KPI cards, seasonality (bookings and ADR by month), top countries, bookings by hotel, customer segment and customer type.
- **Page 2, Cancellation Analysis:** cancellation rate by month, hotel, lead-time bucket, market segment and customer type.
- **Interactivity:** slicers for Year, Month and Hotel, plus a "Clear all slicers" button.
- **Design choices:** question-style chart titles, one color palette, and a short insight under every chart.

## Limitations and Notes

- **Duplicates:** the dataset has no booking ID, so a few genuine identical bookings may have been removed. Removing exact duplicates is the standard approach for this dataset.
- **Partial years:** 2015 covers July-December and 2017 covers January-August, so compare months rather than full years.
- **Zero-price bookings** were kept for booking and cancellation counts but excluded from revenue and ADR.
- **Revenue** is calculated as ADR x total nights for non-cancelled bookings. It is an estimate, not accounting revenue.
- **Small categories:** the "Unknown" market segment (2 bookings) was excluded from the segment chart because its 100% cancellation rate is not meaningful.
- **Data leakage:** `reservation_status` and `reservation_status_date` reveal the cancellation outcome. They should be excluded if this data is used to predict cancellations.
- **Non-refundable deposits** show a very high cancellation rate in this dataset. This is a known quirk and should not be read as "deposits cause cancellations".

## Repository Structure

```
.
├── README.md
├── Hotel_Booking_Analysis.pbix            # Power BI report
├── Hotel_Bookings_Cleaning_Steps.pdf      # Cleaning steps with reasons
├── data/
│   ├── Hotel_Bookings.xlsx                # Raw dataset
│   └── Hotel_Bookings_Clean.xlsx          # Cleaned dataset + cleaning log sheet
└── images/
    ├── dashboard_page1_booking_performance.png
    └── dashboard_page2_cancellation_analysis.png
```

## Skills Demonstrated

Data profiling · Data cleaning (Power Query) · Handling missing values, duplicates and outliers · Feature engineering · DAX measures · Dashboard design and storytelling · Business insight and recommendations

## Author

**Htet Paing Ye**, Data Science student at Saigon Business School, Ho Chi Minh City, Vietnam.
Connect with me on [LinkedIn](#) · [GitHub](#)
