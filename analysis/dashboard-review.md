# Task 3 — Power BI Dashboard Review

The submitted Power BI file was inspected as a report package. Its report definition contains four pages and the following visual configurations.

| Report page | Visual type | Fields used in the visual definition |
|---|---|---|
| Monthly Trend | Line chart | Invoice date (month) and summed revenue |
| Top 10 Countries by Revenue | Clustered column chart | Country, quantity and revenue |
| Top 10 Customer by Revenue | Clustered column chart | Customer ID and summed revenue |
| Demand of Products in Countries | Map | Country and summed quantity |

## Interpretation and validation notes

- The country page title refers to revenue, while its visual definition includes both quantity and revenue. Confirm the displayed measure and sort/filter configuration in Power BI before describing the chart as a revenue ranking.
- The customer page uses customer ID and summed revenue, with descending revenue sort in the report definition.
- The map uses country and summed quantity. It does not, in the inspected visual definition, show a product field; avoid claiming that it isolates demand for a particular product.
- The report definition establishes the fields and visual types, but not the final numerical findings. Verify the rendered report before publishing country rankings, product winners, customer names/IDs or revenue totals.

## File

Open [`../dashboard/tata-data-visualisation.pbix`](../dashboard/tata-data-visualisation.pbix) in Microsoft Power BI Desktop to inspect and interact with the submitted report.
