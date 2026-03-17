# Un-used Model Items

This document lists model columns not directly used by report visuals in `Star Model.Report`.

## Scope

- Model source: `Star Model.SemanticModel/definition/tables/*.tmdl`
- Visual source: `Star Model.Report/definition/pages/**/visuals/*/visual.json`
- Matching rule: direct visual field bindings only (for example, Category, Values, Rows, Y).

## Summary

- Total model columns: 25
- Columns directly used in visuals: 4
- Columns not directly used in visuals: 21

## Unused Columns By Table

### Dim Country

- Dim Country.Country
- Dim Country.Index

### Dim Date

- Dim Date.Year
- Dim Date.Day of Week
- Dim Date.Day Name

### Dim Discount Band

- Dim Discount Band.Discount Band
- Dim Discount Band.Index

### Dim Product

- Dim Product.Index

### Dim Segement

- Dim Segement.Index

### Fact Sales

- Fact Sales.Units Sold
- Fact Sales.Manufacturing Price
- Fact Sales.Sale Price
- Fact Sales.Gross Sales
- Fact Sales.Discounts
- Fact Sales.COGS
- Fact Sales.Profit
- Fact Sales.Dim Segement.Index
- Fact Sales.Dim Country.Index
- Fact Sales.Dim Product.Index
- Fact Sales.Dim Discount Band.Index
- Fact Sales.Date
- Fact Sales.Sales

## Columns Used In Visuals (Reference)

- Dim Product.Product
- Dim Segement.Segment
- Dim Date.Date
- Fact Sales.Sum of Sales (measure, not a column)

## Note

Some unused columns may still be used indirectly through measures, relationships, or future visuals. This list reflects direct visual bindings only.
