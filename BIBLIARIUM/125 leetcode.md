![[Pasted image 20251019140430.png]]

- Решения

``` go
func isPalindrome(s string) bool { 
// Приводим строку к нижнему регистру 
slower := strings.ToLower(s) 
// Удаляем пробелы и знаки препинания 
var cleaned strings.Builder for _, char := range slower { if !unicode.IsPunct(char) && !unicode.IsSpace(char) { cleaned.WriteRune(char) 
	} 
} 
// Преобразуем очищенную строку в массив рун 
arr := []rune(cleaned.String()) 
r := len(arr) - 1 
for l := 0; l < r; l++ { 
	if arr[l] != arr[r] { 
		return false 
		} 
		r-- 
	} 
	return true 
}
```