The transformation parameters drive how transform the raw, filtered data into more usable formats, if necessary. It allows you to do things, like grouping data, either into grouped rows or a matrix. You can also add derived columns using Python code, select a subset of columns to display, rename column, etc.

|Parameter|Description|
|---------|-----------|
|Aggregation Columns|Which columns should be aggregated, default operation is sum. Use |<agg function> to use different aggregation operation|
|Aggregation Type|Specify how data should be aggregetated. Opetions: GroupBy, Matrix, Matrix%|
|Derived Column|Create a derived column using Python logic (post aggregations)|
|Display Columns|Comma separated list of columns to be included in the result set. Use |<new name> to change column name|
|Drop Columns|Comma separated list of columns to be dropped from the result set|
|Drop Zero Rows|Drop the row if all numerical values are 0|
|Group By Columns|Columns to group by if the aggregation type is GroupBy|
|Include Totals Column|Add a column with the sum of all numerical columns for each row|
|Include Totals Row|Add a row with the sum of all numerical columns|
|Matrix Column|Column to be used as columns if aggregation type is Matrix or Matrix%|
|Matrix Row|Column to be used as row if aggregation type is Matrix or Matrix%|
|Matrix Sort Column|Column to be used for sorting rows in matrix|
|Matrix Sort Row|Column to be used for sorting columns in matrix|
|Post Mask|Apply pandas filter mask post aggregations to select rows|
|Post Query|Apply pandas query post aggregations to select rows|
|Pre Derived Column|Create a derived column using Python logic that can be used in aggregations|
|Reference Name|Asssign reference name in result set to be used in merging multiple tables|
|Rename Column|Rename a column in the table. Usuage: <old name>=<new name>. May be repeated to rename multiple columns|
|Sort By|Columns to sort by. Default is ascending. Add |desc to each column if the order should be descending|
|Top|Show top X rows|
|Transpose|Transpose result set (Y or N)|
