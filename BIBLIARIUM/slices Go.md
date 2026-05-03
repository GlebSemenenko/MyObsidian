- Слайс - это структура, которая содержит 3 поля.
	len - размер
	cap - вместимость
	указатель на изначальный массив

```go
type slice struct {  
    array unsafe.Pointer  
    len   int  
    cap   int  
}
```
---
#### Сравнение slice  

- slice можно сравнить nil. Сравнение массива и nil приведёт к ошибке компиляции.
- Длина и емкость такого слайса равны 0.
- Слайс не ссылается ни на какой массив.
```go
sl := []int{}  
fmt.Println(sl, len(sl), cap(sl), sl == nil)  // [] 0 0 false
  
var sl2 []int  
fmt.Println(sl2, len(sl2), cap(sl2), sl2 == nil) // [] 0 0 true
  
arr := [3]int{1, 2, 3}  
fmt.Println(arr == nil) // ошибка компиляции
```

- Проверяй слайс на пустоту через len

#### Увеличение массива 
