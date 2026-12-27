# Day 10 — Power BI Learning: Advanced DAX Completed

Today I completed the remaining Advanced DAX topics and practice from my Power BI learning sessions. This marks the completion of my **Power BI learning phase**. Next, I will begin learning **Tableau**.

## 1. Time Intelligence Functions — `DATEADD()`

`DATEADD()` shifts the dates in the current context by a specified number of intervals. It can be used to analyse profit for previous or future days, months, and years.

```dax
3daysbackProfit =
    CALCULATE(
        SUM(Orders[Profit]),
        DATEADD(Orders[Order Date].[Date], -3, DAY)
    )

3daysaheadProfit =
    CALCULATE(
        SUM(Orders[Profit]),
        DATEADD(Orders[Order Date].[Date], 3, DAY)
    )

3monthsbackProfit =
    CALCULATE(
        SUM(Orders[Profit]),
        DATEADD(Orders[Order Date].[Date], -3, MONTH)
    )
```

## 2. Table Functions

### `FILTER()`
Applies a condition to an existing table and returns a filtered table.

```dax
CaliforniaTable =
    FILTER(Orders, Orders[State] = "California")

SouthRegion =
    FILTER(Orders, Orders[Region] = "South")
```

### `ALL()`
Returns all values from specified columns, removing filters in the relevant DAX context. It can also be used with multiple columns.

```dax
RegionsTable = ALL(Orders[Region])

SegmentTable = ALL(Orders[Segment])

RegionSegment = ALL(Orders[Region], Orders[Segment])
```

### `SUMMARIZE()`
Creates a summary table by grouping data using specified columns, similar to a PivotTable summary in Excel.

```dax
CategorySales =
    SUMMARIZE(
        Orders,
        Orders[Category],
        "Total Sales", SUM(Orders[Sales])
    )

RegionProfit =
    SUMMARIZE(
        Orders,
        Orders[Region],
        "Total Profit", SUM(Orders[Profit])
    )
```

### `TOPN()`
Returns the top N rows of a table based on an expression.

```dax
TopN10 = TOPN(10, Orders, Orders[Profit])

Top10Records = TOPN(10, Orders, Orders[Sales])
```

### `CALENDARAUTO()`
Creates a calendar table based on the date range in the model. An optional month argument can specify the fiscal year-end month.

```dax
Calendar = CALENDARAUTO()

Calendar = CALENDARAUTO(3)

Calendar = CALENDARAUTO(5)
```

Additional calendar columns:

```dax
Day = 'Calendar'[Date].[Day]

MonthNo = 'Calendar'[Date].[MonthNo]

QuarterNo = 'Calendar'[Date].[QuarterNo]

YearNo = 'Calendar'[Date].[Year]
```

## 3. Quick Measures

Quick Measures provide ready-made DAX calculations through Power BI's interface. Instead of manually writing the complete DAX formula, fields and values can be selected to generate a calculation.

### Quick Measure examples covered
- **MTD (Month-to-Date)**
- **QTD (Quarter-to-Date)**
- **YTD (Year-to-Date)**
- Concatenated List of Values
- Star Rating

Quick Measures help speed up common calculations and reduce the need to write formulas manually.

## 4. Revision of Advanced DAX Topics

### Measures
- Implicit Measures
- Explicit Measures

### `CALCULATE()`
Used to evaluate an expression under specified filter conditions.

Examples practised:
- Profit for the Technology category.
- Profit for a selected year.
- Profit for the Corporate segment.
- Technology sales count.
- Technology profit for a selected year.
- Average profit for Technology.

### Time Intelligence Functions

| Function | Purpose covered |
|---|---|
| `PREVIOUSDAY()` | Previous day's calculation |
| `PREVIOUSMONTH()` | Previous month's calculation |
| `PREVIOUSYEAR()` | Previous year's calculation |
| `NEXTDAY()` | Next day's calculation |
| `NEXTMONTH()` | Next month's calculation |
| `SAMEPERIODLASTYEAR()` | Compare with the same period in the previous year |
| `DATEADD()` | Shift dates by a specified interval |

### Aggregate and Iterator Functions
- `SUM()` — aggregates values from a column.
- `SUMX()` — evaluates an expression row by row and aggregates the results.
- `RELATED()` — retrieves a related value from another table.

## 5. Key Takeaways

- Advanced DAX makes it possible to perform calculations with filter context and time-based comparisons.
- Table functions help filter, group, summarise, and rank data.
- Calendar tables support date-based analysis.
- Quick Measures provide ready-made calculations for common reporting needs.
- `CALCULATE()` is an important function for applying filter conditions to DAX expressions.

## Learning Milestone

**Power BI Learning Completed**

- **Day:** 10
- **Topics:** Advanced DAX, Time Intelligence, Table Functions, and Quick Measures
- **Status:** Completed the planned Power BI learning sessions.
- **Next learning phase:** Tableau

---

*Day 10 of my daily learning journey and GitHub push practice. Power BI completed — moving on to Tableau!*
