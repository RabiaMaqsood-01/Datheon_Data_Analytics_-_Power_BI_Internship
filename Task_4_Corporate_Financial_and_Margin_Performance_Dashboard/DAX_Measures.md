# DAX Measures

All measures are stored in the `_Measures` table.

## Income Statement
```dax
Gross Sales = SUM(FactFinancials[Gross Sales])
Discounts = SUM(FactFinancials[Discounts])
Net Sales = SUM(FactFinancials[Net Sales])
COGS = SUM(FactFinancials[COGS])
Gross Profit = [Net Sales] - [COGS]
```

## Margins and Ratios
```dax
Gross Profit % = DIVIDE([Gross Profit], [Net Sales])
COGS Ratio = DIVIDE([COGS], [Net Sales])
Discount Rate = DIVIDE([Discounts], [Gross Sales])
Segment Margin = DIVIDE([Gross Profit], [Net Sales])
Segment Profit Share =
DIVIDE([Gross Profit], CALCULATE([Gross Profit], REMOVEFILTERS(DimSegment)))
```

## Budget and Variance
```dax
Baseline Months =
CALCULATE(DISTINCTCOUNT(FactFinancials[Date]), REMOVEFILTERS(), 'Date'[Year] = 2013)

Baseline Monthly Net Sales =
DIVIDE(
    CALCULATE([Net Sales], REMOVEFILTERS('Date'), 'Date'[Year] = 2013),
    [Baseline Months]
)

Budget Months =
CALCULATE(
    DISTINCTCOUNT(FactFinancials[Date]),
    REMOVEFILTERS(DimSegment),
    REMOVEFILTERS(DimCountry),
    REMOVEFILTERS(DimProduct),
    REMOVEFILTERS(DimDiscountBand),
    KEEPFILTERS('Date'[Year] = 2014)
)

Budget Net Sales =
IF([Budget Months] > 0,
   [Baseline Monthly Net Sales] * [Budget Months] * (1 + [Budget Growth Value]))

Net Sales Variance =
IF(ISBLANK([Budget Net Sales]), BLANK(), [Net Sales] - [Budget Net Sales])

Net Sales Variance % = DIVIDE([Net Sales Variance], [Budget Net Sales])
```

## Scenario Modelling
```dax
Scenario Gross Sales = [Gross Sales] * (1 + [Volume Change Value])

Scenario Discounts =
[Discounts] * (1 + [Volume Change Value]) * (1 + [Discount Change Value])

Scenario Net Sales = [Scenario Gross Sales] - [Scenario Discounts]

Scenario COGS =
[COGS] * (1 + [Volume Change Value]) * (1 + [COGS Change Value])

Scenario Gross Profit = [Scenario Net Sales] - [Scenario COGS]

Scenario GP % = DIVIDE([Scenario Gross Profit], [Scenario Net Sales])

Profit Impact vs Actual = ROUND([Scenario Gross Profit] - [Gross Profit], 0)

Scenario Operating Profit =
[Scenario Gross Profit] - [Scenario Net Sales] * [OpEx Rate Value]

Scenario Operating Margin % =
DIVIDE([Scenario Operating Profit], [Scenario Net Sales])
```

## Waterfall
```dax
Waterfall Value =
SWITCH(
    SELECTEDVALUE('Waterfall Items'[Item]),
    "Gross Sales", [Scenario Gross Sales],
    "Discounts", -[Scenario Discounts],
    "COGS", -[Scenario COGS]
)
```
