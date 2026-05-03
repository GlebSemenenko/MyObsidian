В языке программирования Go (или Golang) структура (`struct`) — это составной тип данных, который позволяет объединять различные переменные (поля) под одним именем. Структуры в Go используются для создания сложных типов данных, которые могут содержать данные различных типов.

```go
func main() {  
 
    Gref := Person {  
       Name: "German",  
       Age:  78,  
       Sex:  "male",  
    }  
  
    Sber := Company {  
       CompanyName:      "Sberbank",  
       OwnerInformation: Gref,  
       INN:              1254244,  
    }
    
    fmt.Println(Gref)  
    fmt.Println(Sber)
    Sber.CompanyName = "Sber" // можно поменять поле в структуре  
Sber.OwnerInformation.Name = "Not German" // меняем поле во вложенной структуре  
fmt.Println(Sber.CompanyName) // получаем поле  
}  
  
// Классическая структура  
type Person struct {  
    Name string  
    Age  int  
    Sex  string  
}  
  
// Вложенные структуры  
type Company struct {  
    CompanyName      string  
    OwnerInformation Person  
    INN              int  
}

type Film struct { // еще спо  
    FilmName string  
    Name     struct {  
       First string  
    }  
}
```
---
#### Анонимные структуры #todo 

- Это структура, которая не имеет имени и используется только один раз.

---

#### Методы в структурах 

- Можно создавать функции, которые привязаны к структуре.

```go
func main() {  
    man := name{  
       Name: "Sam",  
       Age:  34,  
    }  
    man.getNameParam()  
}  
  
type name struct {  
    Name string  
    Age  int  
}  
  
func (n name) getNameParam() { // Метод привязан к конкретной структуре  
    fmt.Println(n.Name, n.Age)  
}
```

- Ресивер - это func (n name) те приемник.
- Для ресиверов принято использовать короткие имена, часто это первая буква названия структуры, что делает код более читаемым и понятным