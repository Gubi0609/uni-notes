# Opgave 1.1
Skriv en rekursiv algoritme, som kan returnere summen af elementerne i et array bestående af heltal. 

Kaldt med arrayet {15,17,6,21,8} returneres 67

## Kode
```cpp
#include <iostream>

int sumOfArray(int arr[], int index, int sizeOfArray) {

    if (index == sizeOfArray) return 0;

    return arr[index] + sumOfArray(arr, index + 1, sizeOfArray);
}

int main() {

    const int size = 5;
    int arr[size] = {15, 17, 6, 21, 8};

    std::cout << sumOfArray(arr, 0, size) << std::endl;

    return 0;
}
```

## Output
```
67
```

# Opgave 1.2
Betragt følgende algoritme
```java
public static int myMethod(int N) 
{ 
	int x = 0; 
	for (int i = 0; i < N * Math.sqrt(N); i++) 
	{ 
		for(int j = 0; j < N; j++) 
		{ 
			for (int k = 0; k < N * 10; k++) 
			{ 
				x++; 
			} 
				
			j *= 2; 
		} 
	} 
	
	return x; 
}
```
