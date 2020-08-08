[https://practice.geeksforgeeks.org/explore/?category%5B%5D=Arrays](https://practice.geeksforgeeks.org/explore/?category%5B%5D=Arrays&page=1)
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
# 3. Your friend is new to programming. He is given a task in the school to find the total number of alphabets in camel case in a string S. Help your friend in doing so.
### Input format
The first line of input contains an integer T, denoting the number of testcases. For each testcase there will be single line containing string S as an input.
### Answer in Python
```Python
Test_cases = int(input())
Camel_case = []

for i in range(Test_cases):
    String = input()
    count = 0
    for j in String:
        if(ord(j)<=95 and ord(j)>=65):
            count = count+1
    Camel_case.append(count)
        
for k in Camel_case:
    print(k)
```
### Input
```
3
ckjkUUYII
HKJT
njnnk
```
### Output
```
5
4
0
```


***
# 4. Given a list of names, display the longest name.
### Input format
First line of input contains an integer T, the number of test cases. For each test case, there will be two lines. First line contains integer N i.e. total number of names, and second line contains N space seperated names of different length.
### Answer in Python
```Python
def long_name(test):
    for i in range(test):
        Lst = []
        n = int(input())
        for j in range(n):
            name = input()
            Lst.append(name)
        for k in range(n-1):
            if(len(Lst[k]) > len(Lst[k+1])):
                Lst[k], Lst[k+1] = Lst[k+1], Lst[k]
        print(Lst[n-1])
        Lst.clear()


Test_cases = int(input())
long_name(Test_cases)
```
### Input
```
1
5
Geek
Geeks
Geeksfor
GeeksforGeek
GeeksforGeeks
```
### Output
```
 GeeksforGeeks
```


***
# 5. Calculate the product of all the elements in an array.
### Input format
The first line of input contains an integer T denoting the number of test cases. Then T test cases follow. Each test case consist of two lines . The first line of each test case contains an integer N.The second line of each test case contains N space separated integers denoting elements of the array A[ ].
### Answer in Python
```Python
def product(test):
    products = []
    for i in range(test):
        lst = []
        size = int(input())
        elements = input().split(" ", size)  #get the elements
        # find the product
        multi = 1
        for j in elements:
            try:
                multi = multi*int(float(j))
            except:
                pass
        products.append(multi)
        elements.clear()
        lst.clear()
    #print the product    
    for i in products:
        print(i)

Test_cases = int(input())
product(Test_cases)
```
### Input
```
2
5
1 2 3 4 5
10
5 5 5 5 5 5 5 5 5 5
```
### Output
```
120
9765625
```


***
# 6. Given an array A of size N, print second largest element from an array.
### Input format
The first line of input contains an integer T denoting the number of test cases. T testcases follow. Each testcase contains two lines of input. The first line contains an integer N denoting the size of the array. The second line contains the N space seperated intgers of the array
### Answer in Python
```Python
def secondlarge(test):
    largest = []
    for i in range(test):
        lst = []
        index = []
        size = int(input())
        elements = input().split(" ", size)
        for j in elements:
            try:
                lst.append(int(j))
            except:
                pass
        mx = max(lst)
        for k in range(len(lst)):
            if(lst[k]==mx):
                index.append(k)
        for l in index:
            lst.pop(l)
        largest.append(max(lst))
    for i in largest:
        print(i)

Test_cases = int(input())
secondlarge(Test_cases)
```
### Input
```
2
5
89 24 75 11 23
6
56 42 21 23 65 20
```
### Output
```
75
56
```


***
# 7. Given an array a[] of size N. The task is to find the largest element in it.
### Input format
The first line of input contains an integer T, denoting the number of testcases. Then T test cases follow. Each test case contains an integer N , the number of elements in the array. Then next line contains N integers of the array separated by space.
### Answer in Python
```Python
def largest(test):
    largest = []
    for i in range(test):
        size = int(input())
        elements = input().split(" ", size)
        lst = []
        for j in elements:
            lst.append(int(j))
        largest.append(max(lst))
    for i in largest:
        print(i)
        
Test_cases = int(input())
largest(Test_cases)
```
### Input
```
2
5
10 324 45 90 9808
7
1 2 0 3 2 4 5
```
### Output
```
9808
5
```


***
# 8. You are given an array A of size N. You need to print elements of A in alternate order.
### Input format
The first line of input contains T denoting the number of testcases. T testcases follow. Each test case contains two lines of input. The first line contains N and the second line contains the elements of the array.
### Answer in Python
```Python
def printAl(arr,n):
    for i in range(0,n,2):
        print(arr[i],end=" ")

if __name__=="__main__":
    t=int(input())
    for i in range(t):
        n=int(input())
        arr=list(map(int,input().split()))
        printAl(arr,n)
        print()
```
### Input
```
2
4
1 2 3 4
5
1 2 3 4 5
```
### Output
```
1 3
1 3 5
```


***
# 9. Write a program to find the sum of the given series 1+2+3+ . . . . . .(N terms) 
### Input format
The first line of input contains an integer, the number of test cases T. Each test case should contain a positive integer N.
### Answer in Python
```Python
def sumseries(num):
    sum = 0
    for i in range(1,num+1,1):
        sum += i
    print(sum)
    

if __name__=="__main__":
    t=int(input())
    for i in range(t):
        n=int(input())
        sumseries(n)
```
### Input
```
2
1
5
```
### Output
```
1
15
```


***
# 10. Given a Integer array A[] of n elements. Your task is to complete the function PalinArray. Which will return 1 if all the elements of the Array are palindrome otherwise it will return 0.
### Input format
The first line of input contains an integer denoting the no of test cases. Then T test cases follow. Each test case contains two lines. The first line of input contains an integer n denoting the size of the arrays. In the second line are N space separated values of the array A[].
### Ans in Python
```Python
def isPalindrome(N): 
    str1 = "" + str(N) 
    for i in range(len(str1)//2): 
        if (str1[i] != str1[len(str1)- 1- i]): 
            return False
    return True

def PalinArray(arr ,n):
    for i in range(n): 
        ans = isPalindrome(arr[i]) 
        if (ans == False): 
            return False
    return True

if __name__=='__main__':
    t=int(input())
    for i in range(t):
        n = int(input())
        arr = list(map(int, input().strip().split()))
        if PalinArray(arr, n):
            print(1)
        else:
            print(0)
```
### Input
```
2
5
111 222 333 444 555
3
121 131 20
```
### Output
```
1
0
```


***
# 11. Given an array A[ ], find maximum and minimum elements from the array.
### Input format
The first line of input contains an integer T, denoting the number of testcases. The description of T testcases follows. The first line of each testcase contains a single integer N denoting the size of array. The second line contains N space-separated integers A1, A2, ..., AN denoting the elements of the array.
### Answer in Python
```Python
def sort(lst, l):
    for i in range(l):
        for j in range(l-1-i):
            if(lst[j]>lst[j+1]):
                lst[j], lst[j+1] = lst[j+1], lst[j]
    print(lst[-1], lst[0])


T = int(input())
for i in range(T):
    n = int(input())
    arr = list(map(int, input().split()))
    sort(arr, n)
```
### Input
```
2
4
5 4 2 1
1
8
```
### Output
```
5 1
8 8
```


***
# 12. Given an array of N distinct elements, the task is to find all elements in array except two greatest elements.
### Input format
The first line of input contains an integer T denoting the number of test cases. Each test case contains two lines. The first line of input contains an integer N denoting the size of the array. Then in the next line are N space separated array elements.
### Answer in Python
```Python
def sort(lst, l):
    for i in range(l):
        for j in range(l-1-i):
            if(lst[j]>lst[j+1]):
                lst[j], lst[j+1] = lst[j+1], lst[j]
    lst.pop(-1)
    lst.pop(-1)
    for i in lst:
        print(i,end=" ")
    print()


T = int(input())
for i in range(T):
    n = int(input())
    arr = list(map(int, input().split()))
    sort(arr, n)
```
### Input
```
2
5
2 8 7 1 5
6
7 -2 3 4 9 -1
```
### Output
```
1 2 5
-2 -1 3 4
```


***
# 13. Given an sorted array A of size N. Find number of elements which are less than or equal to given element X.
### Input format
The first line of input contains an integer T denoting the number of test cases. Then T test cases follow. Each testcase contains 3 lines of input. The first line contains an integer N denoting the size of the array. Then the next line contains N space separated integers forming the array. The third line contains an element X.
### Answer in Python
```Python
def check(lst, l, sm):
    count = 0
    for i in range(l):
        if(lst[i]<=sm):
            count+=1
    print(count)


T = int(input())
for i in range(T):
    n = int(input())
    arr = list(map(int, input().split()))
    ele = int(input())
    check(arr, n, ele)
```
### Input
```
2
6
1 2 4 5 8 10
9
7
1 2 2 2 5 7 9
```
### Output
```
5
4
```


***
# 14. Given an array of size N, swap the kth element from beginning with kth element from end.
### Input format
The first line of input contains an integer T denoting the number of test cases. T testcases follow. Each testcase contains 2 lines of input:
The first line contains an integer N, where N is the size of array.
The second line contains N integers(elements of the array) sperated with spaces. 
### Answer in Python
```Python
def swap(lst, l):
    lst[l[-1]-1], lst[-l[-1]] = lst[-l[-1]], lst[l[-1]-1]
    for i in range(l[0]):
        print(lst[i], end=" ")
    print()

T = int(input())
for i in range(T):
    n = list(map(int, input().split()))
    arr = list(map(int, input().split()))
    swap(arr, n)
```
### Input
```
1
8 3
1 2 3 4 5 6 7 8
```
### Output
```
1 2 6 4 5 3 7 8
```


***
# 15. Given an array C[], write a program that prints 1 if array is sorted in non-decreasing order, else prints 0.
### Input format
The first line of input contains an integer T denoting the number of test cases. For each test case there will be two lines. First line contains the size of the array N. Second line contains N space seperated integers of the array C[i].
### Answer in Python
```Python
def check(lst, l):
    for i in range(l):
        if lst[0]<=lst[i]:
            sort = 1
        else:
            sort = 0
            break
    print(sort)

T = int(input())
for i in range(T):
    n = int(input())
    arr = list(map(int, input().split()))
    check(arr, n)
```
### Input
```
2
5
10 20 30 40 50
6
90 80 100 70 40 30
```
### Output
```
1
0
```


***
# 16. A and B are good friend and programmers. They are always in a healthy competition with each other. They decide to judge the best among them by competing. They do so by comparing their three skills as per their values. Please help them doing so as they are busy.

Set for A are like [a1, a2, a3]
Set for B are like [b1, b2, b3]

Compare ith skill of A with ith skill of B
if a[i] > b[i] , A's score increases by 1
if a[i] < b[i] , B's score increases by 1
### Input format
The first line of input contains an integer T denoting the test cases. For each test case there will be two lines. The first line contains the skills of A and the second line contains the skills of B
### Answer in Python
```Python
def score(lst, lst1):
    a_score = 0
    b_score = 0
    for i in range(len(lst)):
        if lst[i]>lst1[i]:
            a_score+=1
        elif lst[i]==lst1[i]:
            pass
        else:
            b_score+=1
    print(a_score, b_score)

T = int(input())
for i in range(T):
    arr = list(map(int, input().split()))
    arr1 = list(map(int, input().split()))
    score(arr, arr1)
```
### Input
```
2
4 2 7
5 6 3
4 2 7
5 2 8
```
### Output
```
1 2
0 2
```


***
# 17. Given a array of length N, at each step it is reduced by 1 element. In the first step the maximum element would be removed, while in the second step minimum element of the remaining array would be removed, in the third step again the maximum and so on. Continue this till the array contains only 1 element. And print that final element remaining in the array.
### Input format
The first line contains a single integer T i.e. the number of test cases. The first line of each test case consists of a single integer N. The second and last line of each test case contains the N spaced integers .
### Answer in Python
```Python
def remove(lst, l):
    for i in range(l-1):
        if(i%2==0):
            lst.remove(max(lst))
        else:
            lst.remove(min(lst))
    print(lst[0])

T = int(input())
for i in range(T):
    n = int(input())
    arr = list(map(int, input().split()))
    remove(arr, n)
```
### Input
```
2
7
7 8 3 4 2 9 5
8
8 1 2 9 4 3 7 5
```
### Output
```
5
4
```


***
# 18. Given a stream of numbers, print average or mean of the stream at every point.
### Input format
The first line of input contains an integer T denoting the number of test cases.
For each test case there will be two lines. The first line contains an integer N denoting the size of array C[], and second line contains N space seperated integers C[i].
### Answer in Python
```Python
def mean(lst, l):
    sum = 0
    for i in range(l):
        sum+=lst[i]
        print(sum//(i+1), end=" ")
    print()

T = int(input())
for i in range(T):
    n = int(input())
    arr = list(map(int, input().split()))
    mean(arr, n)
```
### Input
```
2
5
10 20 30 40 50
2
12 2
```
### Output
```
10 15 20 25 30
12 7
```


***
# 19. Given an array, print all its elements.
### Input format
The first line of the input contains T denoting the total number of testcases. The first line of each testcase contains N denoting the size of array. The second line contains N space separated positive integers denoting the elements of array.
### Answer in Python
```Python
def array(lst, l):
    for i in range(l):
        print(lst[i],end=" ")
    print()

T = int(input())
for i in range(T):
    n = int(input())
    arr = list(map(int, input().split()))
    array(arr, n)
```
### Input
```
1
5
1 2 3 4 5
```
### Output
```
1 2 3 4 5
```


***
# 20. Given an array A of size N, print the reverse of it.
### Input format
First line contains an integer denoting the test cases 'T'. T testcases follow. Each testcase contains two lines of input. First line contains N the size of the array A. The second line contains the elements of the array.
### Answer in Python
```Python
def array(lst, l):
    for i in range(l-1,-1,-1):
        print(lst[i],end=" ")
    print()

T = int(input())
for i in range(T):
    n = int(input())
    arr = list(map(int, input().split()))
    array(arr, n)
```
### Input
```
1
4
1 2 3 4
```
### Output
```
4 3 2 1
```


***
# 21. Given a sorted array and a value x, find the number of array elements less than or equal to x and elements more than or equal to x.
### Input format
The first line of input contains an integer T denoting the number of test cases. For each test case there will be two lines. The first line contains the two space seperated integers N and x, where N is the size of array. Second line contains the space seperated integers of the array C[i].
### Answer in Python
```Python
def check(lst, n):
    small, large = 0, 0
    for i in range(n[0]):
        if n[-1]>lst[i]:
            small+=1
        elif n[-1]<lst[i]:
            large+=1
        else:
            small+=1
            large+=1
    print(small, large)

T = int(input())
for i in range(T):
    nums = list(map(int, input().split()))
    arr = list(map(int, input().split()))
    check(arr, nums)
```
### Input
```
3
7 0
1 2 8 10 11 12 19
7 5
1 2 8 10 11 12 19
7 10
1 2 8 10 11 12 19
```
### Output
```
0 7
2 5
4 4
```


***
# 22. Given an unsorted array Arr[] of N integers and a Key which is present in this array. You need to write a program to find the start index( index where the element is first found from left in the array ) and end index( index where the element is first found from right in the array ).
### Input format
Fisrt line of input contains an integer T which denotes the number of test cases. First line of each test case contains a single integer N which denotes the number of elements in the array. Second line of each test case contains N space separated integers. Third line of each test case contains the key to be searched.
### Answer in Python
```Python
def index(lst, l, ele):
    index = []
    for i in range(l):
        if lst[i]==ele:
            index.append(i)
    if len(index)==0:
        print(-1)
    else:
        print(index[0], index[-1])

T = int(input())
for i in range(T):
    n = int(input())
    arr = list(map(int, input().split()))
    num = int(input())
    index(arr, n, num)
```
### Input
```
2
6
1 2 3 4 5 5
5
6
6 5 4 3 1 2
4
```
### Output
```
4 5
2 2
```


***
# 23. Given an array of size N and you have to tell whether the array is perfect or not. An array is said to be perfect if it's reverse array matches the original array. If the array is perfect then print "PERFECT" else print "NOT PERFECT".
### Input format
The first line of input contains an integer T denoting the number of test cases. Then T test cases follow. Each test case consists of two lines. First line of each test case contains an integer N (size of the array)and the second line contains N elements a0,a1,......aN-1 of an array .
### Answer in Python
```Python
def isperfect(lst, l):
    perfect = True
    for i in range(l//2):
        if lst[i]!=lst[-(i+1)]:
            perfect = False
            break
    if perfect == True:
        print("PERFECT")
    else:
        print("NOT PERFECT")

T = int(input())
for i in range(T):
    n = int(input())
    arr = list(map(int, input().split()))
    isperfect(arr, n)
```
### Input
```
2
5
1 2 3 2 1
5
1 2 3 4 5
```
### Output
```
PERFECT
NOT PERFECT
```


***
# 24. Given a number N. Your task is to check whether it is fascinating or not.
Fascinating Number : When a number( 3 digit or more) is multiplied by 2 and 3 ,and when both these products are concatenated with the original number, then it results in all digits from 1 to 9 present exactly once.
### Input format
First line contains number of test cases T. Then following T lines contains a positive integer N.
### Answer in Python
```Python
def isfascinate(num):
    if len(str(num))==3:
        fasci_num = str(num) + str(num*2) + str(num*3)
        fasci_lst = []
        digits = [1,2,3,4,5,6,7,8,9]
        for i in range(len(fasci_num)):
            fasci_lst.append(int(fasci_num[i]))
        for j in digits:
            if j in fasci_lst:
                fasci = "Fascinating"
            else:
                fasci = "Not Fascinating"
                break
        print(fasci)
    else:
        print("Number should be atleast three digits")

T = int(input())
for i in range(T):
    n=int(input())
    isfascinate(n)
```
### Input
```
2
192
853
```
### Output
```
1
0
```


***
