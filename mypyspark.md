# Commands example

| Command | Description 
| -- | --- |
| df = spark.read.parquet('s3://{s3 url}') | DF from S3 Parquet
| df.schema |
| df.printSchema() | Formatted schema
| df.show() | |
| display(df) | |
| df.select('custId').distinct().count() |
| df.select('time_zone').groupBy('time_zone').agg(F.count('*').alias('num')).sort(F.col('num').desc()) | Cardinality, sort
| panel_df.filter(F.col('custId') == 530).display() | Filter, search 
| df.groupby('custid').agg(F.min('revenue').alias('w')).agg(F.avg('w')).show() | Average
| df.withColumn('day', F.dayofmonth('first_watched')) | Extract day
| df.withColumn('day', F.dayofmonth(F.to_timestamp(F.col('first_watched')))) | Extract day but firstly transform bigint to timestamp
| df.filter(F.col('region').isin(['EMEA','USA']) | Filter **isin** 
| df.drop('first_watched') | Remove column
| df_day.groupby('region','branch').agg(F.countDistinct('*').alias('no')) | groupBy countDistinct
| df_day.groupby('region').pivot('countries').agg(F.countDistinct('revenue').alias('sum_revenue')) | pivot
| df_sel.filter(F.col('cust_id').isin(c_ids) & F.col('start_time').isin(d_ts)).display() | filter **and** operator
| {}.withColumn('start_time_edt',F.from_utc_timestamp(F.col('start_time'),'UTC-4')) | Convert UTC to EDT
| {}.withColumn('start_time_edts',F.date_format('start_time_edt', "yyyy-MM-dd HH:mm:ss+SS")) | Convert timestamp to string
| [c.content_id for c in episodes_df.select('content_id').collect()] | DataFrom to array (only for small datasets! )
| df.filter(F.col('revenue').isNull()) | isNull or isNotNull
| df.withColumn('ts_unix', F.unix_timestamp(F.col('ts'), format='yyyy-MM-dd HH:mm:ss')) | Convert string in a given timestamp format to Epoch/Linux time string->bigint
| demo_df.filter(F.col('key').isin(age)).select(F.col('person_id')).distinct().withColumn('byage',F.lit(1)) | Add constant/lit column
| df.groupby('customer').count().display() | group, count - column is named 'count'

# Functions
| Function | Description | Tranformation
| -- | --- | --- |
| F.from_utc_timestamp(F.col('start_time'),'UTC-4') | UTC time to time zone. Here to UTC-4, EDT | timestamp -> timestamp
| F.from_utc_timestamp('ts_utc','America/New_York')) | The same, but it is taking care of daylight saving changes | timestamp -> timestamp
| withColumn('est2', F.from_utc_timestamp('ts_utc','EST')) | The same but without daylight saving changes, it shifts UTC | timestamp -> timestamp
| F.date_format('start_time_edt', "yyyy-MM-dd HH:mm:ss+SS") | Format date | timestamp -> string
| F.from_unixtime(F.col('start_of_a')) | From Unix/Epoch UTC time to string | bigint -> string
| F.col('start_of_a').cast(TimestampType()) | Convert Unix/Epoch time to timestamp | bigint -> timestamp
| F.unix_timestamp(F.col('ts'), format='yyyy-MM-dd HH:mm:ss') | Converts string to Epoch/Linux | string -> bigint
| F.lit() | Constant/literal column

# Partitions
| Command | Description
| -- | -- |
| df.rdd.getNumPartitions() |
| rdd.glom().collect() | 