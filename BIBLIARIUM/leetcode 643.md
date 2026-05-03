Эта задача отлично иллюстрирует паттерн [[Скользящее окно]].
Ее можно решить двумя вариантами.


- Первый вложенным циклом.
![[Pasted image 20251029215205.png]]
```go
func findMaxAverage(nums []int, k int) float64 {
	max := 0
	for i := 0; i <= len(nums)-k; i++ {
		s := 0
		for j := i; j < i+k; j++ {
			s += nums[j]
			if s > max {
				max = s
			}
		}
	}
	return float64(max) / float64(k)
}
```


- Второй вариант - через скользящее окно.
![[Pasted image 20251030001315.png]]
```go
func findMaxAverage1(nums []int, k int) float64 {
	sum := 0
	for i := 0; i < k; i++ {  
		sum += nums[i]
	}
	res := float64(sum)
	for i := k+1; i < len(nums); i++ {
		sum+=nums[i] - nums[i-k] // добавляем вошедший/убираем ушедший
		res = math.Max(res, float64(sum))
	}
	return res / float64(k)
}
```