Шаги:
1) Создать строку искомых значений.
2) Пройтись по каждой руне в строке.
3) Если руна является подстрокой, то добавить ее в результирующую строку.

```go
func onlyNumbers(s string) string {
    r := "0123456789"
    var res []rune

    for _, v := range s {
        if strings.ContainsRune(r,v) {
            res = append(res, v) // добавляем элемент
        }
    }
    return string(res)
}
```

