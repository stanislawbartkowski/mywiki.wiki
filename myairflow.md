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

# Dag and dependent dag
```python
from datetime import datetime
from airflow import DAG
from airflow.operators.dummy_operator import DummyOperator
from airflow.operators.python_operator import PythonOperator
from airflow.utils.dates import days_ago
from airflow.operators.trigger_dagrun import TriggerDagRunOperator

def print_step1()  :
    return "First step"

def print_step3()  :
    return "Third step"

dag = DAG('flowdag', description='Multistep DAG', tags=["hello"],
          schedule_interval='*/10 * * * *',
          start_date=days_ago(1), catchup=True)

with dag:
    step1 = PythonOperator(task_id='hello_step1', python_callable=print_step1)

    external_dag = TriggerDagRunOperator (
        task_id='dag_step2',
        trigger_dag_id='subdag',
        wait_for_completion=True
        )

    step3 = PythonOperator(task_id='hello_step3', python_callable=print_step3)

    step1 >> external_dag >> step3
```
```python

from datetime import datetime
from airflow import DAG
from airflow.operators.dummy_operator import DummyOperator
from airflow.operators.python_operator import PythonOperator
from airflow.utils.dates import days_ago

def print_hello():
    return 'I\'m your dependent subdag' 

dag = DAG('subdag', description='It is a subdag of another DAG', tags=["hello"],
          schedule_interval=None,
          start_date=days_ago(1), catchup=True)

subdag = PythonOperator(task_id='hello_task', python_callable=print_hello, dag=dag)

subdag
```