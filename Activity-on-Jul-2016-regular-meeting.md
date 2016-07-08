# Summary of team activities and discussion for next action.

## Team Activities

- With [R AnalyticFlow](http://r.analyticflow.com/ja/), we learned how to read raw comma-separated text files and generate SDTM-like tables.
- With GitHub, we learned how to preserve old version of our flow file, and how to trace history of changes.

## Tentative next actions

- With [R AnalyticFlow](http://r.analyticflow.com/ja/), how we can find outliers, or detect protocol deviations?
- With [Exploratory.io](https://exploratory.io), how we can view distribution of demographic data, browse number of missing fields per case, or visualize deviation of measurement schedule?
- With [R Markdown](http://rmarkdown.rstudio.com) or [R markdown notebooks](http://rmarkdown.rstudio.com/r_notebooks.html), how we can generate data management reports, that includes scripts inside the report itself?
- With [Flexdashboard](https://beta.rstudioconnect.com/jmcphers/flexdashboards/flexdashboards.html), how we can make "dashboard" to keep watching on trial data?
- With [validation](http://www.slideshare.net/MarkVanDerLoo/data-validation-infrastructure-the-validate-package) package, how we can describe data check rules, and re-use the rules on other datasets?

## Discussion

- Now in many small pharmaceutical industry uses SDTM as the RESULT of data management. So major activities on data management is applied for raw data which was extracted directly from the database of EDC system. But that will be cause of difficulty to share, re-use, and standardization of scripts for data management.
- To promote share, re-use, and standardization of DM works, we will continue to learn the "literature programming" method through the R Markdown.
- The "validation" package's idea of separating "data check rules" from the scripts is interesting, so we will try to use it inside our future scripts.
