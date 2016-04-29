An unsorted list of feature requests.

* Metric dimensions
* Continuous queries for long running dashboard connections
* Queries that support multiple series e.g. button.clicks from app_stats / visitors.count from web_stats * 100
* Function: .outliars() to return anomalies within a range
* Function: non_negative_derivative() or abs() to plot rates without odd negative values when counters reset
* Function: bottom() and top() for use on widgets (and to speed up top10 widget)
* Function: predict_linear() to return the projected future of a series and predict disk usage
* Function: stddev() for setting adaptive alert thresholds
* Function: moving_avg() for calculating the moving average. combined with stddev this would be cool for alerts.
* Function: first() and last() for single number widgets
* Function: count() and distinct() for different aggregations and for use in alerts
* Function: timeshift() to allow for streaming metrics from yesterday alongside the same time today on a graph
* Function: delta() to alert off a change of X over a period of Y for a series
* Function: sort_asc() and sort_desc() to hand off more computation from the front end to the backend
* Function: avg|min|max|sum|count_over time to allow for time range specific numeric widgets
* Histograms to assist with alert threshold creation
* 64bit float precision option (requested by Prometheus who need 64floats and to return raw data)
* Support for annotations
