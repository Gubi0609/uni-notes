# Opgave 1.1
Skriv en rekursiv algoritme, som kan returnere værdien af N! (N fakultet).
Kaldt med N = 5, returneres 120 (5\*4\*3\*2\*1)

## Kode
```cpp
#include <iostream>


int fakultet(int N){

    if (N <= 1) return 1;

    return N*fakultet(N-1);
}

int main() {

    int N = 5;

    std::cout << fakultet(N) << std::endl;

    return 0;
}
```

## Output
```
120
```

# Opgave 1.2
Skriv en rekursiv algoritme, som kan afgøre, om et array er sorteret eller ej. 
Signaturforslag C++: `bool isSorted(int arr [], int index, int arrayLength)` 
Signaturforslag Java og C#: `boolean isSorted(int[] arr, int index)` 

- {23,44,61,90,112} returnerer **true**. 
- {23,44,31,90,112} returnerer **false**.

## Kode
```cpp
#include <iostream>

bool isSorted(int arr[], int index, int arrayLength) {

    if (index == arrayLength-1) return true;

    return (arr[index] <= arr[index + 1]) * isSorted(arr, index+1, arrayLength);
    
}

int main() {
    int arr1[5] = {23, 44, 61, 90, 112};
    int arr2[5] = {23, 44, 31, 90, 112};

    std::cout << isSorted(arr1, 0, 5) << std::endl;
    std::cout << isSorted(arr2, 0, 5) << std::endl;
    
    return 0;
}
```

## Output
```
1
0
```

# Opgave 2
Beskriv følgende algoritme
```java
public static long myMethod(long N) 
{ 
	long x = 0; 
	for (int i = 0; i < N; i++) 
	{ 
		for (int j = 0; j < N; j += j+1) 
		{ 
			for (int k = 0; k < N; k +=(i+j+5)) 
			{ 
				x++; 
			} 
		} 
		if (i > 1024) i++; 
	} 
	return x; 
}
```

Giv dit bedste bud på algoritmens tidskompleksitet i Store-O notationen. 
Dit svar skal begrundes detaljeret, helst ved hjælp af testresultater.

## Svar
- `i` loop: $O(N)$, da loopet bare er et simpelt for loop der løber fra $i=0$ til $i=N$.
- `j` loop: $O(\log N)$, da for hvert loop, ganges `j` egentlig med to (og lægges én til, men den ser vi bort fra) idet $j=j+j\rightarrow j=j\cdot 2$.
- `k` loop: 