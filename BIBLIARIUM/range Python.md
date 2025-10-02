range может быть с 1-3 параметрами 


- range с 1 параметром

``` python
for i in range(10): # вывод от 1 до 9 тк полуоткрытый интервал
	print('Привет', i)
```

- range с 2 параметрами

``` python
for i in range(10, 100): # вывод от 10 до 14 тк полуоткрытый интервал
	print('Привет', i)
```

- range c 3 параметрами 

``` python
for i in range(10,20,2):
	print(i)
```

- проход из начала в конец

``` python
for i in range(10,-20,-2):
	print(i)
```

- последовательность можно заключать в переменную

``` python
a = range(8)
	print(a)
	
for i in a:
	print(i)
```



- ==Запоминалка с <1 аргумент> до <2 аргумент> с шагом <3 аргумент>==




for _ in range(1, 6): print('Python rocks!')