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