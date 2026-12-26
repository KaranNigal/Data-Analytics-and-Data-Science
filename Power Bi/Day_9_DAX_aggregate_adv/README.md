# Day 09 — Power BI Learning: Aggregate & Advanced DAX

Today I learned **aggregate DAX functions** and started practising **Advanced DAX**. I completed the first two `CALCULATE()` practice questions. The remaining questions are pending and will be continued in the next session.

## 1. Aggregate DAX Functions

### `SUM()`

- Adds values from a single specified column.
- Evaluates the column after the filters affecting the calculation are applied.
- Does not perform a row-by-row calculation.

```dax
Total Sales = SUM(Data1[Sales Price])
Total Cost = SUM(Data1[Cost Price])
Total Profit = [Total Sales] - [Total Cost]

Total Num =
    SUM(Data2[val1])
    + SUM(Data2[val2])
    + SUM(Data2[val3])
```

### `SUMX()`

- An iterator function that evaluates an expression row by row over a table.
- Takes two arguments: a table and an expression.
- Can perform calculations using multiple columns in each row.

```dax
Total Adds =
    SUMX(
        Data2,
        Data2[val1] + Data2[val2] + Data2[val3]
    )
```

### Practical example using Sales and Products tables

The practice notes used `RELATED()` to retrieve product details from the related Products table.

```dax
Total Sales =
    Sales[OrderQuantity] * RELATED(Products[ProductPrice])

Total Cost =
    Sales[OrderQuantity] * RELATED(Products[ProductCost])

Total Profit =
    Sales[Total Sales] - Sales[Total Cost]
```

The same calculations were practised with `SUMX()`:

```dax
Total Sales2 =
    SUMX(
        Sales,
        Sales[OrderQuantity] * RELATED(Products[ProductPrice])
    )

Total Cost2 =
    SUMX(
        Sales,
        Sales[OrderQuantity] * RELATED(Products[ProductCost])
    )

Total Profits2 =
    SUMX(
        Sales,
        Sales[Total Sales2] - Sales[Total Cost2]
    )
```

## 2. Calculated Columns vs Measures — Revision

| Calculated Columns | Measures |
|---|---|
| Work with row context | Evaluated at runtime |
| Add a column to the model and use additional storage | Generally use less model storage |
| Calculated during model processing/refresh | Re-evaluated when used in reports, including with slicers |

### Types of measures

- **Implicit measures:** Created automatically by Power BI when fields are used with supported aggregations in visuals.
- **Explicit measures:** Written by the developer using DAX expressions.

## 3. Advanced DAX — `CALCULATE()`

`CALCULATE()` was introduced as an important function for evaluating an expression under specified filter conditions.

### First two practice questions completed

**Question 1:** Find the profit for the Technology category.

```dax
CategoryTechProfit =
    CALCULATE(
        SUM(Orders[Profit]),
        Orders[Category] = "Technology"
    )
```

**Question 2:** Find the profit for the year 2020.

```dax
2020Profit =
    CALCULATE(
        SUM(Orders[Profit]),
        YEAR(Orders[Order Date]) = 2020
    )
```

**Progress:** First 2 Advanced DAX questions completed. Remaining practice questions are pending for the next session.

## 4. Key Takeaways

- `SUM()` aggregates values from a column, while `SUMX()` evaluates an expression row by row over a table.
- `RELATED()` can retrieve a value from a related table.
- Calculated columns and measures differ in evaluation context, timing, and storage.
- `CALCULATE()` evaluates an expression with specified filter conditions.

## Learning Progress

- **Day:** 09
- **Topics:** Aggregate DAX functions and introduction to Advanced DAX
- **Functions practised:** `SUM()`, `SUMX()`, `RELATED()`, `CALCULATE()`
- **Completed:** First two `CALCULATE()` practice questions
- **Next session:** Continue the remaining Advanced DAX questions.

---

*Part of my daily Power BI learning journey and GitHub push practice.*
