# Some useful code snippets regaring Airflow

# myfirstdag
```python
from datetime import datetime
from airflow import DAG
from airflow.operators.dummy_operator import DummyOperator
from airflow.operators.python_operator import PythonOperator
from airflow.utils.dates import days_ago

def print_hello():
    return 'Hello world from first Airflow DAG!' 

dag = DAG('hello_world', description='Hello World DAG', tags=["hello"],
          schedule_interval='*/10 * * * *',
          start_date=days_ago(1), catchup=True)

hello_operator = PythonOperator(task_id='hello_task', python_callable=print_hello, dag=dag)

hello_operator
```