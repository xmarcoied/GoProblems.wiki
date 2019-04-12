# Tips and Tricks for using Golang in competitive programming  and problem solving .
I'll list here some of tips for using golang in programming contest in good way.

***
### Input and Output 
You can use the builtin function in "fmt" to read from the user and print .

for input:

```
var n int 

fmt.Scanf("%d" , &n)
```

for ouput:

``
fmt.Printf("%d" , n)
``

***
### Casting

``
var x float64
``

``
x = 5.1
``

``
y := int(x) // y is 5 now
``

***
# Scanning array
```
	buf := bufio.NewReader(os.Stdin)

	var n int
	fmt.Fscanf(buf, "%d\n", &n)

	mat := make([]int,n)
	for i:=0;i < n;i++{
		fmt.Fscanf(buf, "%d", &mat[i])
	}
	fmt.Fscanf(buf, "\n")
```