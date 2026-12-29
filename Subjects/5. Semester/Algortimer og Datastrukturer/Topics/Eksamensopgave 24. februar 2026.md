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
Skriv en rekursiv algoritme, der kaldes med et array af heltal og et bestemt heltal. Antallet af forekomster af dette heltal i arrayet skal returneres. 

Eksempel: i arrayet {12,4,88,19,6,28,4,39,22} forekommer 4 to gange og 37 nul gange.

## Kode
```cpp
#include <iostream>
#include <vector>

int occurencesInArray(std::vector<int> vec, int goalNum) {

    if (vec.empty()) return false;

    return (vec[0] == goalNum) + occurencesInArray(std::vector<int>(vec.begin() + 1, vec.end()), goalNum);

}

int main () {

    std::vector<int> test = {0, 0, 0, 0, 1};

    std::cout << occurencesInArray(test, 0) << std::endl;

}
```

## Output
```
4
```

# Opgave 2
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

Giv dit bedste bud på algoritmens tidskompleksitet i Store-O notationen. 
Dit svar skal begrundes detaljeret, gerne ved hjælp af testresultater

## Svar
- `i` loop: $O(N\sqrt N)$ da `i` loopet løber op til $N\sqrt N$.
- `j` loop: $O(\log N)$ da for hver gennemgang af loopet ganges `j` med 2, hvilekt fører til en halvering af problemet.
- `k` loop; $O(N)$ da loopet løber op til $N\cdot 10$, men vi ser bort fra tal-værdier i Store-O notation. Derfor bliver det bare $N$.

I alt bliver det så
$$O(N\sqrt N\cdot \log N\cdot N)=O(N^2\sqrt N\log N)=\boxed {O(\log N)}$$

# Opgave 3
I en tabel/array af heltal definerer vi et bjerg, som en række af tal, hvor minimum to stigende tal er efterfulgt af minimum to faldende, fx {12,17,14,11}. 
Opgaven går ud på at skrive tre algoritmer med følgende egenskaber

1. Indeholder arrayet et bjerg (true/false)? (5 %) 
2. Hvor mange bjerge indeholder arrayet? (10 %) 
3. Hvad er længden på det længste bjerg i arrayet? (15 %)

Eksempel 1: {12,34,56,1,3,19,12,55,78,34,48,6,53,19,20,7,11} ingen bjerge 
Eksempel 2: {6,4,11,17,19,9,5,2,99,11,66,4,14,51,6,7,88,76} ét bjerg; længde: 7 
Eksempel 3: {13,6,67,55,44,55,89,95,69,74,36,19,6,71,44,61,16} to bjerge; det længste: 5

Et tal kan godt indgå i flere bjerge: 
I denne tabel {17,29,12,6,7,12,10,8,25,23,38,17,19} indgår tallet 6 både i {17,29,12,6} og i {6,7,12,10,8}. 
Hvis du løser opgaven i C++, er det tilladt at have størrelsen på arrayet med som parameter til metoden

## Kode
```cpp
#include <algorithm>
#include <iostream>
#include <algorithm>

bool isMountainInArray(int arr[], int sizeOfArray) {

    bool ascending = false;
    bool descending = false;

    int previousEntry = 0;

    bool mountains = false;
    
    int lengthOfAscend = 0;
    int lengthOfDescend = 0;

    for (int i = 0; i < sizeOfArray; i++) {

        int currentEntry = arr[i];

        if (currentEntry > previousEntry && !ascending) { // Starting ascend
            if (descending) lengthOfAscend = 1; // Count previous entry as part of mountain
            else lengthOfAscend = 0;

            ascending = true;
            descending = false;

            lengthOfAscend = 0;
            lengthOfAscend++;
        } else if (currentEntry < previousEntry && !descending) { // Starting descend
            ascending = false;
            descending = true;

            lengthOfDescend = 0;
            lengthOfDescend++;
        } else if (currentEntry > previousEntry && ascending) { // Continue ascend
            lengthOfAscend++;
        } else if (currentEntry < previousEntry && descending) { // Continue descend
            lengthOfDescend++;
        }

        if (lengthOfAscend >= 2 && lengthOfDescend >= 2) mountains = true;

        previousEntry = currentEntry;

    }

    return mountains;
}

int numOfMountainsInArray(int arr[], int sizeOfArray) {

    bool ascending = false;
    bool descending = false;

    int previousEntry = 0;

    int numOfMountains = 0;
    bool mountain = false;
    
    int lengthOfAscend = 0;
    int lengthOfDescend = 0;

    for (int i = 0; i < sizeOfArray; i++) {

        int currentEntry = arr[i];

        if (currentEntry > previousEntry && !ascending) { // Starting ascend
            if (descending) lengthOfAscend = 1; // Count previous entry as part of mountain
            else lengthOfAscend = 0;

            ascending = true;
            descending = false;
            mountain = false;

            lengthOfAscend++;

            lengthOfDescend = 0; // Since new ascend is started, ignore old descend
            
        } else if (currentEntry < previousEntry && !descending) { // Starting descend
            ascending = false;
            descending = true;

            lengthOfDescend = 0;
            lengthOfDescend++;
        } else if (currentEntry > previousEntry && ascending) { // Continue ascend
            lengthOfAscend++;
        } else if (currentEntry < previousEntry && descending) { // Continue descend
            lengthOfDescend++;
        }

        // Only increase number of mountains if not already on a registered mountain
        if (lengthOfAscend >= 2 && lengthOfDescend >= 2 && !mountain) {
            numOfMountains++;
            mountain = true;
        }

        previousEntry = currentEntry;

    }

    return numOfMountains;
}

int lengthOfLongestMountainInArray(int arr[], int sizeOfArray) {
    bool ascending = false;
    bool descending = false;

    int previousEntry = 0;

    int longestMountain = 0;
    bool mountain = false;
    
    int lengthOfAscend = 0;
    int lengthOfDescend = 0;

    for (int i = 0; i < sizeOfArray; i++) {

        int currentEntry = arr[i];

        if (currentEntry > previousEntry && !ascending) { // Starting ascend
            if (descending) lengthOfAscend = 1; // Count previous entry as part of mountain
            else lengthOfAscend = 0;

            ascending = true;
            descending = false;

            lengthOfAscend++;

            lengthOfDescend = 0; // Since new ascend is started, ignore old descend
            
        } else if (currentEntry < previousEntry && !descending) { // Starting descend
            ascending = false;
            descending = true;

            lengthOfDescend = 0;
            lengthOfDescend++;
        } else if (currentEntry > previousEntry && ascending) { // Continue ascend
            lengthOfAscend++;
        } else if (currentEntry < previousEntry && descending) { // Continue descend
            lengthOfDescend++;
        }

        // If currently on a mountain, check if it is the longest mountain
        if (lengthOfAscend >= 2 && lengthOfDescend >= 2) {
            longestMountain = std::max(longestMountain, lengthOfAscend + lengthOfDescend);
        }

        previousEntry = currentEntry;

    }

    return longestMountain;
}

int main() {

    int arr1[17] = {12,34,56,1,3,19,12,55,78,34,48,6,53,19,20,7,11};
    int arr2[18] = {6,4,11,17,19,9,5,2,99,11,66,4,14,51,6,7,88,76};
    int arr3[17] = {13,6,67,55,44,55,89,95,69,74,36,19,6,71,44,61,16};

    std::cout << isMountainInArray(arr1, 17) << std::endl;
    std::cout << isMountainInArray(arr2, 18) << std::endl;
    std::cout << isMountainInArray(arr3, 17) << std::endl;

    std::cout << "=================" << std::endl;

    std::cout << numOfMountainsInArray(arr1, 17) << std::endl;
    std::cout << numOfMountainsInArray(arr2, 18) << std::endl;
    std::cout << numOfMountainsInArray(arr3, 17) << std::endl;

    std::cout << "=================" << std::endl;

    std::cout << lengthOfLongestMountainInArray(arr1, 17) << std::endl;
    std::cout << lengthOfLongestMountainInArray(arr2, 18) << std::endl;
    std::cout << lengthOfLongestMountainInArray(arr3, 17) << std::endl;


    return 0;

}
```

Vi kan se at funktionerne generelt set er meget ens...

## Output
```
0
1
1
=================
0
1
2
=================
0
7
5
```

# Opgave 4
Nedenstående array skal forestille en prioritetskø. 
I øverste række er prioriteterne angivet; i nederste række står de tilsvarende tabelindeks. 
Der er imidlertid to fejl (hvor heap order ikke er overholdt). 

Find fejlene og indsæt andre tal, så tabellen bliver en prioritetskø (heap order overholdt)
![[Pasted image 20261229161215.png]]