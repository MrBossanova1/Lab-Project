# Star Model Report: Visual-to-Column Mapping

Source scanned: `Star Model.Report/definition/pages/**/visuals/*/visual.json`

## Visual to Column/Measure Mapping

| Page | Visual ID | Visual Type | Field Bucket | Table | Field | Query Ref |
|---|---|---|---|---|---|---|
| tips | f9d11b93bdb90cbae952 | tableEx | Values | Dim Product | Product | Dim Product.Product |
| tips | f9d11b93bdb90cbae952 | tableEx | Values | Fact Sales | Sum of Sales (Measure) | Fact Sales.Sum of Sales |
| tips | 3b5d4e390695c35e8787 | columnChart | Category | Dim Product | Product | Dim Product.Product |
| tips | 3b5d4e390695c35e8787 | columnChart | Y | Fact Sales | Sum of Sales (Measure) | Fact Sales.Sum of Sales |
| tips 2 | 09f65a800971604c7002 | columnChart | Category | Dim Segement | Segment | Dim Segement.Segment |
| tips 2 | 09f65a800971604c7002 | columnChart | Y | Fact Sales | Sum of Sales (Measure) | Fact Sales.Sum of Sales |
| tips 2 | e85fccb3768e65eba006 | pivotTable | Rows | Dim Product | Product | Dim Product.Product |
| tips 2 | e85fccb3768e65eba006 | pivotTable | Rows | Dim Segement | Segment | Dim Segement.Segment |
| tips 2 | e85fccb3768e65eba006 | pivotTable | Values | Fact Sales | Sum of Sales (Measure) | Fact Sales.Sum of Sales |
| tips 2 | e956ca24ee44b8753448 | lineChart | Category | Dim Date | Date | Dim Date.Date |
| tips 2 | e956ca24ee44b8753448 | lineChart | Y | Fact Sales | Sum of Sales (Measure) | Fact Sales.Sum of Sales |
| Model Diagram | 4618ae43edb47674e730 | image | n/a | n/a | n/a | n/a |

## Column/Measure to Visual Relationship Map

| Table.Field | Used In Visuals |
|---|---|
| Fact Sales.Sum of Sales (Measure) | tips / f9d11b93bdb90cbae952 (tableEx, Values); tips / 3b5d4e390695c35e8787 (columnChart, Y); tips 2 / 09f65a800971604c7002 (columnChart, Y); tips 2 / e85fccb3768e65eba006 (pivotTable, Values); tips 2 / e956ca24ee44b8753448 (lineChart, Y) |
| Dim Product.Product | tips / f9d11b93bdb90cbae952 (tableEx, Values); tips / 3b5d4e390695c35e8787 (columnChart, Category); tips 2 / e85fccb3768e65eba006 (pivotTable, Rows) |
| Dim Segement.Segment | tips 2 / 09f65a800971604c7002 (columnChart, Category); tips 2 / e85fccb3768e65eba006 (pivotTable, Rows) |
| Dim Date.Date | tips 2 / e956ca24ee44b8753448 (lineChart, Category) |

## Notes

- The visual `4618ae43edb47674e730` on **Model Diagram** is an image and does not bind to semantic model fields.
- The table name appears as `Dim Segement` in report metadata (same spelling as semantic model file names).
