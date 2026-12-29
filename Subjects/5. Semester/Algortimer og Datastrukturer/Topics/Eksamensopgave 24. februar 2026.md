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

## Svar
For en prioritetskø gælder at en forælder er mindre end eller ligmed begge dens børn. Altså `a[i]<=a[i*2]` og `a[i]<=a[i*2+1]`.
Jeg har skrevet en algoritme nedenunder som finder fejlene og foreslår nye værdier.

Fejlene er følgende:
- Barnet på indeks 8 (værdi 22) er mindre end dets forældre på indeks 4 (værdi 23). Foreslåede nye værdi er 24
- Barnet på indeks 19 (værdi 54) er mindre end dets forældre på indeks 9 (værdi 56). Foreslåede nye værdi er 57.

Så bliver tabellen

|     | 11  | 17  | 28  | 23  | 68  | 49  | 29  | 24  | 56  | 97  | 106 | 118 | 60  | 65  | 76  | 69  | 27  | 67  | 57  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  | 14  | 15  | 16  | 17  | 18  | 19  |

## Kode
```cpp
#include <vector>
#include <iostream>

std::vector<int> findErrorsInPriority(std::vector<int> priorityQueue) {

    bool child1OutOfRange = false;
    bool child2OutOfRange = false;

    std::vector<int> suggestedPriorityQueue = priorityQueue;

    for (int i = 0; i < priorityQueue.size(); i++) {
        for (int j = i + 1; j < priorityQueue.size(); j++) {
            if (priorityQueue[i] == priorityQueue[j]) {
                std::cout << "Duplicates spotted: " << priorityQueue[i] << " (" << i << "), "
                                                    << priorityQueue[j] << " (" << j << ")." 
                          << std::endl;
            }
        }
    }

    for (int i = 1; i < priorityQueue.size(); i++) {

        int currentParent = priorityQueue[i];
        int currentChild1 = 0;
        int currentChild2 = 0;

        if (i*2 > priorityQueue.size() - 1) child1OutOfRange = true;;
        if (i*2 + 1 > priorityQueue.size() - 1) child2OutOfRange = true;

        if (!child1OutOfRange) currentChild1 = priorityQueue[i*2];
        if (!child2OutOfRange) currentChild2 = priorityQueue[i*2 + 1];

        if (currentChild1 < currentParent && !child1OutOfRange) {

            int suggestedValue = currentParent + 1;

            while (true) {
                bool valueInQueue = false;
                for (int j = 0; j < priorityQueue.size() && !valueInQueue; j++) {
                    if (suggestedValue == priorityQueue[j]) {
                        valueInQueue = true;
                    }
                }
                if (valueInQueue) suggestedValue++;
                else break;
            }

            suggestedPriorityQueue[i*2] = suggestedValue;

            std::cout << "Current child1 (" << currentChild1 << " (" << i*2 <<")) is smaller than parent (" 
                      << currentParent << " (" << i << "))."
                      << "Suggested new value: " << suggestedValue
                      << std::endl;

        }
        if (currentChild2 < currentParent && !child2OutOfRange) {

            int suggestedValue = currentParent + 1;

            while (true) {
                bool valueInQueue = false;
                for (int j = 0; j < priorityQueue.size() && !valueInQueue; j++) {
                    if (suggestedValue == priorityQueue[j]) {
                        valueInQueue = true;
                    }
                }
                if (valueInQueue) suggestedValue++;
                else break;
            }

            suggestedPriorityQueue[i*2 + 1] = suggestedValue;


            std::cout << "Current child2 (" << currentChild2 << " (" << i*2+1 <<")) is smaller than parent (" 
                      << currentParent << " (" << i << "))."
                      << "Suggested new value: " << suggestedValue
                      << std::endl;
        }

    }

    if (priorityQueue != suggestedPriorityQueue) {
        std::cout << "Implementing new fixes..." << std::endl;
        suggestedPriorityQueue = findErrorsInPriority(suggestedPriorityQueue);
    } else {
        std::cout << "No (new) errors found. Priority queue is good to go!" << std::endl;
    }

    return suggestedPriorityQueue;

}

int main() {

    std::vector<int>  priorityQueue = {0, 11, 17, 28, 23, 68, 49, 29, 22, 56, 97, 106, 118, 60, 65, 76, 69, 27, 67, 54};

    std::vector<int> newPriotiyQueue = findErrorsInPriority(priorityQueue);

    for (int i = 0; i < newPriotiyQueue.size(); i++) {
        std::cout << i << " : " << newPriotiyQueue[i] << std::endl;
    }

    return 0;

}
```

## Output
```
Current child1 (22 (8)) is smaller than parent (23 (4)).Suggested new value: 24
Current child2 (54 (19)) is smaller than parent (56 (9)).Suggested new value: 57
Implementing new fixes...
No (new) errors found. Priority queue is good to go!
0 : 0
1 : 11
2 : 17
3 : 28
4 : 23
5 : 68
6 : 49
7 : 29
8 : 24
9 : 56
10 : 97
11 : 106
12 : 118
13 : 60
14 : 65
15 : 76
16 : 69
17 : 27
18 : 67
19 : 57
```

# Opgave 5
Nedenfor ses en graf med 10 vertices/noder og 18 edges/kanter.
![[Pasted image 20261229163822.png]]

Opgaven går ud på at etablere et minimum spanning tree (MST). 
Løsningen skal være en liste af edges i den rækkefølge, som den anvendte algoritme foreskriver (der kan være flere løsninger, eftersom flere edges har samme vægt). 
Du skal desuden angive, hvilken algoritme du har anvendt samt træets samlede vægt.

## Svar
Jeg forsøger mig med både Prim og Kruskal. **For begge gælder at man ignorerer pilene**
- Prim, start ved én node og tilføj de grene med lavest vægt der udvider træet (følg Djiktra [[10 - Kapitel 9 - grafer del 2.pdf#page=4]])
- Kruskal, sorter vægtene og tilføj dem i lavest rækkefølge ([[10 - Kapitel 9 - grafer del 2.pdf#page=5]])

### Prim
Jeg starter i node a

| Kant nr. | Fra | Til | Vægt |
| -------- | --- | --- | ---- |
| 1        | A   | C   | 1    |
| 2        | A   | D   | 2    |
| 3        | D   | B   | 3    |
| 4        | B   | G   | 2    |
| 5        | A   | E   | 8    |
| 6        | G   | H   | 8    |
| 7        | E   | I   | 2    |
| 8        | H   | F   | 4    |
| 9        | I   | J   | 5    |

```mermaid
flowchart LR

	A ===|1| C
	A ====|2| D
	D ===|3| B
	B ===|2| G
	A ===|8| E
	G ===|8| H
	E ===|2| I
	H ===|4| F
	I ===|5| J
```

### Kruskal
Jeg starter med at sortere alle grenene og deres vægt.
![[Pasted image 20261229163822.png]]


| Kant nr. | Fra | Til | Vægt |
| -------- | --- | --- | ---- |
| 1        | A   | C   | 1    |
| 2        | A   | D   | 2    |
| 3        | C   | D   | 2    |
| 4        | B   | G   | 2    |
| 5        | E   | I   | 2    |
| 6        | B   | D   | 3    |
| 7        | H   | F   | 4    |
| 8        | J   | I   | 5    |
| 9        | A   | B   | 6    |
| 10       | A   | E   | 8    |
| 11       | G   | H   | 8    |
| 12       | E   | H   | 8    |
| 13       | H   | I   | 9    |
| 14       | F   | I   | 9    |
| 15       | E   | F   | 11   |
| 16       | G   | I   | 14   |
| 17       | D   | H   | 15   |
| 18       | G   | J   | 19   |

**Udvalgte kanter**

| Kant nr. | Fra | Til | Vægt |
| -------- | --- | --- | ---- |
| 1        | A   | C   | 1    |
| 2        | A   | D   | 2    |
| 3        | B   | G   | 2    |
| 4        | E   | I   | 2    |
| 5        | B   | D   | 3    |
| 6        | H   | F   | 4    |
| 7        | J   | I   | 5    |
| 8        | A   | E   | 8    |
| 9        | G   | H   | 8    |

```mermaid
flowchart LR
	A ===|1| C
	A ===|2| D
	B ===|2| G
	E ===|2| I
	B ===|3| D
	H ===|4| F
	J ===|5| I
	A ===|8| E
	G ===|8| H
```

> Selvom grafen ser anderledes ud er forbindelserne de samme **ENDNU EN GRUND TIL AT TEGNE DET I HÅNDEN, DA MAN SÅ NEMMERE KAN SE SAMMENHÆNGEN DA POSITIONERNE IKKE ÆNDRER SIG**.

# Opgave 6
![[Pasted image 20261229165825.png]]
Ovenfor ses et binært søgetræ. 
Hvilke yderligere egenskaber har dette træ? 
Hvad er træets internal path length med blade? 
Angiv nodernes rækkefølge i en pre-order traversering.

## Svar
Træet er **balanced** da forskellen i subtræer ikke er større end 1.
- Hvis det ikke var fordi nederdste niveau ikke var fyldt venstre til højre, ville træet være komplet, da alle niveauer er fyldte. _Men fordi sidste niveau ikke er fyldt venstre til højre, er træet ikke komplet._

Internal path length med blade:
$$0\cdot 1 + 1\cdot 2 + 2\cdot 4+3\cdot 8+4\cdot 3$$