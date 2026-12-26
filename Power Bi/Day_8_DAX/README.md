# Day 08 — Power BI Learning: Introduction to DAX

Today I learned the basics of **DAX (Data Analysis Expressions)** and practiced commonly used text, date, and logical functions in Power BI.

## 1. What is DAX?

DAX is a formula language used in:
- Power BI
- Excel Power Pivot
- SQL Server Analysis Services (SSAS) Tabular

It is used to create calculated columns and measures and perform data analysis. DAX is a function-based language, so functions can be nested inside other functions.

### DAX data types
- **Numeric:** Integer, Decimal, Currency
- **Other:** String (Text), Boolean (`TRUE` / `FALSE`), DateTime

DAX formulas can contain functions, conditional statements, and column or table references.

## 2. Main Categories of DAX Functions

| Category | Examples |
|---|---|
| Aggregate | `SUM`, `AVERAGE`, `MIN`, `MAX` |
| Text | `LEFT`, `RIGHT`, `CONCATENATE` |
| Date & Time | `TODAY`, `NOW`, `DATE` |
| Logical | `IF`, `AND`, `OR` |
| Iterator | `SUMX`, `AVERAGEX`, `COUNTX` |
| Time Intelligence | `TOTALYTD`, `SAMEPERIODLASTYEAR`, `DATEADD` |
| Table | `FILTER`, `ALL`, `VALUES` |
| Information | `ISBLANK`, `ISNUMBER` |
| Statistical | `MEDIAN`, `STDEV`, `VAR` |

Iterator functions operate row by row.

## 3. Calculated Columns vs Measures

### Calculated Column
- Created inside a table.
- Computed row by row.
- Stored in the data model.

### Measure
- Used for dynamic calculations.
- Calculated at runtime rather than stored as a column.
- Depends on filters and report visuals.

## 4. Excel Functions vs DAX

| Excel | DAX |
|---|---|
| Written inside a cell, for example `=UPPER(A1)` | Applied to columns or entire tables |
| Works on individual cells or cell ranges | Used in calculated columns and measures |
| Mainly used for spreadsheet calculations | Designed for data modelling and analysis in Power BI |

## 5. Text Functions

Functions covered: `UPPER`, `LOWER`, `CONCATENATE`, `LEN`, `TRIM`, `LTRIM`, `RTRIM`, `LEFT`, `MID`, and `RIGHT`.

```dax
UpperCase = UPPER(Text1Data[Customer Name])

LowerCase = LOWER(Text1Data[Ship Mode])

LenName = LEN(Text1Data[Customer Name])

LeftChar = LEFT(Text1Data[Product ID], 3)

MidChar = MID(Text1Data[Product ID], 5, 2)

RightChar = RIGHT(Text1Data[Product ID], 8)
```

### Combining text

```dax
Concat1 = CONCATENATE(Text2Data[Category], Text2Data[Sub-Category])

Concat2 = Text2Data[Category] & Text2Data[Sub-Category] & Text2Data[Product ID]

Concat3 =
    Text2Data[Category]
    & "-"
    & Text2Data[Sub-Category]
    & "-"
    & Text2Data[Product ID]
```

The `&` operator can be used to join text values, including literal separators such as hyphens.

## 6. Date Functions

Two approaches were covered.

### Method 1: Using date properties

```dax
Day = Orders[Order Date].[Day]

MonthName = Orders[Order Date].[Month]

MonthNo = Orders[Order Date].[MonthNo]

Year = Orders[Order Date].[Year]
```

### Method 2: Using DAX functions

```dax
Day2 = DAY(Orders[Order Date])

Month2 = MONTH(Orders[Order Date])

Year1 = YEAR(Orders[Order Date])
```

## 7. Logical Functions

Functions covered: `IF`, `IFERROR`, `AND`, and `OR`.

### IF — classify profit or loss

```dax
Status =
    IF(
        Logical1Data[Profit] > 0,
        "Profit",
        "Loss"
    )
```

### IFERROR — handle errors

A division expression can be wrapped in `IFERROR` to return a fallback value when it produces an error.

```dax
Output1 = Logical1Data[Quantity] / Logical1Data[Discount]

Output2 =
    IFERROR(
        Logical1Data[Quantity] / Logical1Data[Discount],
        0
    )
```

### AND — check multiple conditions

```dax
Result1 =
    AND(
        Logical2Data[Maths] > 50,
        Logical2Data[Physics] > 50
    )

Result2 =
    IF(
        AND(
            Logical2Data[Maths] > 50,
            Logical2Data[Physics] > 50
        ),
        "Pass",
        "Fail"
    )
```

### IF — create a prefix and combine names

```dax
Prefix =
    IF(
        Logical3Data[Gender] = "M",
        "Mr.",
        "Mrs."
    )

Name = Logical3Data[Prefix] & Logical3Data[FirstName]
```

## 8. Key Takeaways

- DAX is used to create calculations and analyse data in Power BI.
- Calculated columns are stored in the model, while measures are evaluated dynamically.
- Text functions help clean, extract, and combine text.
- Date functions help extract date parts such as day, month, and year.
- Logical functions help apply conditions and handle errors.

## Learning Progress

**Day:** 08  
**Topic:** Introduction to DAX — Text, Date, and Logical Functions  
**Focus:** Understanding DAX basics and practising commonly used functions.

---

*Part of my daily Power BI learning journey and GitHub push practice.*
