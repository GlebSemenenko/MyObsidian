- Пакет для сортировки слайсов и массивов.

- Сортировка списка int 
```go
arr := []int{1,123,1,3,131,31,1}
sort.Ints(arr)
fmt.Println(arr)
```
---

- Сортировка строк
```go
strings := []string{"б","а","г","44","ф"} // сортирует по алфамиту, алфавит определяет UTF-8
sort.Strings(strings)
fmt.Println(strings)

fmt.Println(sort.StringsAreSorted(strings)) // проверяет отсортирован ли массив 
```
---

- Проверяем отсортирован ли массив
	Похож на компоратор, нужно вставить функцию, чтобы метод понял в какой логике идет сортировка.
```go
sort.SliceIsSorted(arr, func(i, j int) bool {
	return arr[i] < arr[j]
})
```
---