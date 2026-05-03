![[Pasted image 20251019132727.png]]

- Решения 

``` go 
func reverseString(s []byte)  {
    r := len(s) - 1 // создаем правый указатель
   for l := 0; l < r; l++ { // цикл, где l - это левый указатель, а r - правый
        s[l], s[r] = s[r],s[l] // меняем местами левый и правый элемент
        r-- // убявляем r
    }  
    runeArray := []rune(string(s))
    fmt.Println(runeArray)
}
```