An unsorted list of feature requests.

| feature | use case |
|---------|----------|
| Metric dimensions | Requested by developers and for container monitoring |
| Continuous queries | For long running dashboard connections |
| Queries that support multiple series | button.clicks from app_stats / visitors.count from web_stats * 100 |
| Function: .outliars() | Return anomalies within a range for alerting |
| Function: non_negative_derivative() or abs() | To plot rates without odd negative values when counters reset |
| Function: bottom() and top() | For use on widgets (and to speed up top10 widget) |
| Function: predict_linear() | Return the projected future of a series and predict disk usage |
| Function: stddev() | For setting adaptive alert thresholds |
| Function: moving_avg() | For calculating the moving average for alerts (probably combined with stddev) |
| Function: first() and last() | For single number widgets |
| Function: count() and distinct() | For different aggregations and for use in alerts |
| Function: timeshift() | To allow for streaming metrics from yesterday alongside the same time today on a graph |
| Function: delta() | to alert off a change of X over a period of Y for a series |
| Function: sort_asc() and sort_desc() | To hand off more computation from the front end to the backend |
| Function: avg|min|max|sum|count_over time | To allow for time range specific numeric widgets |
| Histograms | To assist with alert threshold creation |
| 64bit float precision option | Requested by Prometheus who need 64floats and to return raw data |
| Support for annotations | Grafana plugin expects to receive annotations from the Dalmatiner data source |
