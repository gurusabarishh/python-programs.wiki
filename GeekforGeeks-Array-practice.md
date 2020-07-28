# GeekforGeeks array practice
[https://practice.geeksforgeeks.org/explore/?category%5B%5D=Arrays&page=1](https://practice.geeksforgeeks.org/explore/?category%5B%5D=Arrays&page=1)

***


# 1. Given an array A[] of N integers and an index I. Your task is to print the element present at index I in the array.
### Input format
First line of input contains an integer T, which denotes the number of testcases. For each testcase,  there will be two lines. The first line contains two space separated integers N and I, where N denotes the number of elements in the array and I denotes the index whose element has to be printed, and second line contains N space separated integers which denotes the elements of array.

### Answer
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
