| Command | Description | Example
| -- | --- | --- |
| df = spark.read.parquet('s3://{s3 url}') | DF from S3 Parquet
| df.schema |
| df.printSchema() | Formatted schema
| df.show() | |
| display(df) | |
| df.select('custId').distinct().count() |