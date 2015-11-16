10/12/15 - Original DB infrastructure
========

|query_name|average_latency_in_seconds
-----------|---------------------------
|timeseries_chicago_broad|15.658432833
|timeseries_everywhere|19.282437417
|detail_homicides|89.70201666700001
|timeseries_chicago_narrow|46.760502083
|timeseries_san_francisco|37.675510833
|timeseries_31|68.5503475
|total_latency|277.629247333
|elapsed_time|847.6259911060333

10/16/15 - New DB infrastructure (RDS), 4GB shared_buffers, no provisioned IOPS
===
|query_name|average_latency_in_seconds
-----------|---------------------------
timeseries_chicago_broad|6.92522725
timeseries_everywhere|58.470225917
detail_homicides|162.69852316700002
timeseries_chicago_narrow|35.44658675
timeseries_san_francisco|38.962619083
timeseries_311|83.413743583
total_latency|385.91692575
elapsed_time|1165.942932844162

10/16/15 - New DB infrastructure (RDS), 5GB shared_buffers, no provisioned IOPS
===
query_name|average_latency_in_seconds
-----------|---------------------------
timeseries_chicago_broad|4.635381667
timeseries_everywhere|58.555490583
detail_homicides|80.315726917
timeseries_chicago_narrow|29.484312582999998
timeseries_san_francisco|5.83110325
timeseries_311|70.96628975
total_latency|249.78830475
elapsed_time|775.9999129772186

10/16/15 - Original DB infrastructure
===

query_name|average_latency_in_seconds
-----------|---------------------------
timeseries_chicago_broad|14.202751249999999
timeseries_everywhere|18.630683917
detail_homicides|102.17931241699999
timeseries_chicago_narrow|26.017142167000003
timeseries_san_francisco|32.591122417
timeseries_311|64.150085917
total_latency|257.771098085
elapsed_time|773.3916208744049
