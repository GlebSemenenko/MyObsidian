Это open-source платформа для создания, управления и мониторинга etl Pipline.
Написана на [[Python]].  
-> Airflow отлично расширяется. Все что можно на Python можно и в Airflow.
-> Масштабируемость. 
-> Удобно писать интеграции.


Аналоги:
- Perfect - основной конкурент.
- Dugster - хорош для ML.
- Luigi - мертвый и платный.
- Nifi - на Java.
- Oozie - отличное решение с Hadoop.

Основные понятия:
1. DAG (Directed Acyclic Graph)
- Граф 
Внутри pipline возможны ветвления, но нет циклов.

2. Операторы
- Action Operators - исполняют команду или функцию.
	- Python оператор выполняет python функцию.
	- Bash оператор - bash скрипт.
- Sensor Operators - ждут определенного события.
	 - HttpSensor - ждет пока не придет успешный ответ по http.
- Brancging Operator - отвечает за процесс ветвления.
	- выбор следующей задачи.  
- Transfer Operator - перенос данных от источника к получателю.


### Компоненты Airflow

1) Web Server - UI интерфейс 
2) Scheduler - 
3) Executor - определяет место выполнения задач
	Local Executor 
	Remote Executor 
	