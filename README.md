# Speedyshop retail sales analysis in Tableau

How much of Speedyshop’s sales growth translated into profit, and where did performance vary by region and product? This coursework follows sales, profit and quantity from 2011 to 2014. The five dashboards move from company performance and month-on-month growth to regional, country and product views.

[Read the management report](reports/sales-performance.pdf) · [View the dashboards as a PDF](reports/dashboard-views.pdf)

## What the order lines show

The supplied Excel file contains **51,290 order lines**. Annual sales rose from 2.26 million in 2011 to 4.30 million in 2014. Profit margin peaked in 2013 even as sales continued to grow in 2014.

| Order year | Order lines | Sales, millions | Profit margin |
| --- | ---: | ---: | ---: |
| 2011 | 8,998 | 2.26 | 11.02% |
| 2012 | 10,962 | 2.68 | 11.48% |
| 2013 | 13,799 | 3.41 | 11.95% |
| 2014 | 17,531 | 4.30 | 11.73% |

Figures are grouped by year of `Order Date` on the `Order` worksheet. Sales are summed across order lines. Profit margin is total `Profit` divided by total `Sales` for that year.

## Open the interactive workbook

Download or clone the repository and open [retail-sales.twb](workbook/retail-sales.twb) in Tableau Desktop. Keep [retail-sales.xlsx](workbook/retail-sales.xlsx) in the same folder. The workbook uses the `Order` worksheet. If Tableau asks you to locate the Excel source, select that file. The [dashboard PDF](reports/dashboard-views.pdf) provides a static view for readers without Tableau.
