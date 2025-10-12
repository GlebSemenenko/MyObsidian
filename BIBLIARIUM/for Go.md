#### For

```go
for i := 0; i < len(nums); i++ {
} // классический for

for i := len(arr) - 1; i >= 0; i-- { 
fmt.Println(arr[i]) 
} // Итерация с конца к началу
```

---
#### Range

```go
nums := []int{1,2,341,41,23,84,12,12,13} // создаем массив

for i, v := range nums {
	fmt.Println(i,v)
} // итерация по индексам и значениям через range

for i := range nums {
	 nums1[i] *= 10
} // только по индексам
    
for _, v := range nums {
	v *= 10
	fmt.Print(v, " ")
} // только по значениям 

for key, value := range myMap { 
fmt.Println("Key:", key, "Value:", value) 
} // иттерациия по map
```

- При такой работе в отличии от Java исходный массив будет изменен.
- Когда вы используете `range` для итерации по массиву или срезу, Go **не создает копию** всего массива или среза. Вместо этого он предоставляет доступ к элементам по их индексам.
---
#### Сontinue & Break

- **Break** - прерывает выполнение цикла и выходит из него.

```go
package main

import "fmt"

func main() {
    for i := 0; i < 5; i++ {
        if i == 3 {
            break // Прерываем цикл, когда i равно 3
        }
        fmt.Println(i)
    }
    // Вывод: 0, 1, 2
}
```

- **Continue** - пропускает текущую итерацию цикла и переходит к следующей.

```go 
package main

import "fmt"

func main() {
    for i := 0; i < 5; i++ {
        if i == 2 {
            continue // Пропускаем итерацию, когда i равно 2
        }
        fmt.Println(i)
    }
    // Вывод: 0, 1, 3, 4
}
```

---