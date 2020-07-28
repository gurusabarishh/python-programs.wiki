[https://practice.geeksforgeeks.org/explore/?category%5B%5D=Arrays&page=1](https://practice.geeksforgeeks.org/explore/?category%5B%5D=Arrays&page=1)

***


# 1. Given an array A[] of N integers and an index I. Your task is to print the element present at index I in the array.
### Input format
First line of input contains an integer T, which denotes the number of testcases. For each testcase,  there will be two lines. The first line contains two space separated integers N and I, where N denotes the number of elements in the array and I denotes the index whose element has to be printed, and second line contains N space separated integers which denotes the elements of array.

### Answer in Python
```python
final_elements = []

Test_cases = int(input())
for i in range(Test_cases):
    lst = []
    ele_index = input().split( )
    element = input().split( )
    for j in element:
        lst.append(int(j))
    final_elements.append(lst[int(ele_index[1])])

for k in final_elements:
    print("Index element:", k)
```

### Input
```
2
5 2
10 20 30 40 50
7 4
10 20 30 40 50 60 70
```

### Output
```
Index element: 30
Index element: 50
```

***


# 2. Given an integer array A of size N, find sum of elements in it.
### Input format
First line contains an integer denoting the test cases 'T'. T testcases follow. Each testcase contains two lines of input. First line contains N the size of the array A. The second line contains the elements of the array.

### Answer in Python
```Python
Test_cases = int(input())
Array_Sum = []

for i in range(Test_cases):
    Lst = []
    size = int(input())
    elements = input().split(" ", size)
    for j in elements:
        Lst.append(int(j))
    Array_Sum.append(sum(Lst))

for k in Array_Sum:
    print(k)
```

### Input
```
2
3
3 2 1
4
1 2 3 4
```

### Output
```
6
10
```


***
