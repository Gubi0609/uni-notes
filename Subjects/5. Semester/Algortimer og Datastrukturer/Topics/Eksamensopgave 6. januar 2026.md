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
- `k` loop: $O(\log N)$, da hver gang `k` forøges er det afhængigt af `i` og `j`. Det er en harmonisk stigning, og det tætteste vi har på dette er at det er en halvering af problemet, altså $O(\log N)$.

Således
$$O(N\cdot \log N \cdot \log N)=\boxed{O(N\log^2 N)}$$
Der er indsat en `if (i > 1024) i++`, hvilket vil gøre `i` loopet til $O(2N)$ for $i>1024$, men da vi ser bort fra disse talværdier i O-notation, gør dette ingen forskel.

# Opgave 3
Et palindrom er et ord som staves ens, når man læser det forfra, og når man læser det bagfra. 
Eksempler: 
- otto mellem kajak 

Længden på et palindrom antages at være minimum tre karakterer. Der skelnes mellem store og små bogstaver. **Otto** er således _ikke_ et palindrom. 

Opgaven går ud på at skrive en algoritme, som kan tjekke en tekst for indholdet af palindromer og returnere antallet. Hvis teksten indeholder et eller flere ulovlige tegn, returneres -1. 
Lovlige tegn: 
- Store og små bogstaver i det engelske alfabet: a-z og A-Z 
- Følgende tegn . , ; ! ? (punktum, komma, semikolon, udråbstegn og spørgsmålstegn) 

Hvis der skal opnås fuld points, må der kun anvendes metoder fra `string/String`-klassen til fremfinding af enkeltkarakterer i en tekststreng: 
- Java: charAT() 
- C++: at() 
- C#: kantet parentes med position, fx str[i] 

Forslag til signatur:
- Java: `public int antalPalindromer(String tekst)` 
- C++ `int antalPalindromer(string tekst)` 
- C# `public int AntalPalindromer(string tekst)` 

Eksempler: 
- ”Min hat, den har tre buler. Tre buler har min hat!” returner 0 – ingen palindromer. 
- ”Anna betalte sine regninger” returnerer 1 (regninger); Anna er ikke et palindrom. 
- ”Olfert+ roede en tur i sin kajak” returnerer -1; + er et ulovligt tegn. 

Endelig skal du analysere din algoritmes tidskompleksitet og angive hvilken Store-O (Big-Oh), den tilhører.

## Kode
```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

bool isLetter(char c) {

    if ((c >= 'A' && c <= 'Z') || (c >= 'a' && c <= 'z')) return true;

    return false;

}

bool isLegalChar(char c) {

    if (isLetter(c) || c == ' ' || c == '.' 
        || c == ',' || c == ';' || c == '!' || c == '?') return true;

    return false;
}

int numOfPalindromes(std::string str) {

    int numOfPal = 0;

    // Check for illegal characters
    for (int i = 0; i < str.length(); i++) {

        char currentChar = str.at(i);

        if (!isLegalChar(currentChar)) return -1;

    }

    // Empty string to hold our current word
    std::vector<char> currentWord = {};
    std::vector<char> reverseCurrentWord = {};

    // Run through the whole string
    for (int i = 0; i < str.length(); i++) {

        char currentChar = str.at(i);

        if (isLetter(currentChar)) {
            currentWord.push_back(currentChar);
        } else if (currentWord.size() >= 3) {
            // If currentWord is at least 3 characters, begin check of palindrome
            reverseCurrentWord = currentWord;
            std::reverse(reverseCurrentWord.begin(), reverseCurrentWord.end());

            if (currentWord == reverseCurrentWord) numOfPal++;

            // Reset current word and reverse for next word.
            currentWord = {};
            reverseCurrentWord = {};

        }

    }

    // Check if last word is pallindrome
    if (currentWord.size() >= 3) {
            // If currentWord is at least 3 characters, begin check of palindrome
            reverseCurrentWord = currentWord;
            std::reverse(reverseCurrentWord.begin(), reverseCurrentWord.end());

            if (currentWord == reverseCurrentWord) numOfPal++;

            // Reset current word and reverse for next word.
            currentWord = {};
            reverseCurrentWord = {};
        }

    return numOfPal;
}

int main() {

    std::string test = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ.,;!? ";
    std::cout << numOfPalindromes(test) << std::endl;

    std::string test1 = "Anna betalte sine regninger";
    std::cout << numOfPalindromes(test1) << std::endl;

    std::string test2 = "Min hat, den har tre buler. Tre buler har min hat!";
    std::cout << numOfPalindromes(test2) << std::endl;

    std::string test3 = "Olfert+ roede en tur i sin kajak";
    std::cout << numOfPalindromes(test3) << std::endl;

    return 0;
}
```
## Output
```
0
1
0
-1
```

## Store-O analyse
Vi ser at der i starten af `numOfPalindromes` er et for-loop, der kører igennem hele string og checker for ulovlige karaktere.
- Dette er altså $O(N)$ hvor $N$ er længden af string.

Dernæst kommer endnu et for loop, der faktisk også kører igennem hele string, altså endnu en $O(N)$.

Udover det er der ikke nogle loops. Jeg ved ikke hvad tidskompleksiteten er for `std::reverse`, men hvis vi antager at den løber gennem vektoren fra start til slut og indsætter i en ny vektor i omvendt rækkefølge, vil tidskompleksiteten af dette være $O(M)$ hvor $M$ er længden af vektoren.

Altså er den endelige tidskompleksitet med antagelsen ovenover omkring `std::reverse` 
$$O(N)+O(N\cdot M)+O(M)=\boxed{O(N\cdot M)}$$
hvor $N$ er længden af string og $M$ er længden af et ord.

> Algoritmen kan optimeres lidt ved at implementere det første for loop i det andet, da de begge er $O(N)$ og man blot kan afbryde andet for loop så snart man støder på en ulovlige karakter.

# Opgave 4
Nedenfor til venstre er hopscotch tabel. I kolonnerne til højre er angivet de indsatte elementers værdi og deres placering.
![[Pasted image 20261229110715.png]]

Der er én fejl i tabellen. Den skal du finde og rette. 
Dernæst bedes du indsætte nedenstående elementer i tabellen og gøre rede for dine overvejelser.

![[Pasted image 20261229110746.png]]

Du behøver kun at aflevere slutkonfigurationen af tabellen.

## Svar
Eftersom det her er mig der øver mig til eksamen, uddyber jeg hele svaret.

Jeg starter med at løbe kolonnerne af værdier og deres indeks igennem, og ser først om de er på den indeks plads i hopscotch tabellen, samt noterer hvis der er konflikt (altså flere der hasher til samme indeks).
- **A**: Er på indeks 31, _correct_
- **B**: Er på indeks 25, _correct_
- **C**: Er på indeks 34, _correct_
- **D**: Er på indeks 27, _correct_
- **E**: Er på indeks 39, _correct_
- **F**: Er på indeks 23, _correct_
- **G**: Er på indeks 41, _correct_
- **H**: Er på indeks 29, _correct_
- **I**: Er på indeks 32, _correct_
- **J**: Hasher til 31, men er på **33**, _conflict_ med A
- **K**: Er på indeks 36, _correct_
- **L**: Hasher til 27, men er på **28**, _conflict_ med D

Så kan vi se at vi skal rette vores opmærksomhed mod **J** og **L** samt deres konflikt-partnere A og D.
Vi kigger nu på hopscotch mappet ([[Algorithms_Cheatsheet#8.8 Hopscotch hashing (Herlihy, Shavit, Tzafrir; [Extra] p9-24)]]).
- Det læses fra venstre mod højre, og siger "hvis noget indekses til denne plads, kan der findes entries på de her steder".
- Så altså hvis noget indekses til 27, vil hopscotchmappet sige "1000". Det kan vi se gælder for indeks 27, D.
	- Hvis noget andet så også indekser til 27, vil hopsscotchmappet sige "1100", hvilket betyder at noget findes på plads 27 og plads 28. Dette kan vi også se på indeks 27, D.
- Her kommer så det vigtige punkt: _Hvis noget har måtte "hoppe", får dets nye plads **ikke** et tændt hopscotchmap_. Dette kan vi se hælder for plads 33, J, som er i konflikt med A. Vi kan finde J på A's hopscotchmap, men J's hopscotchmap er bare 0 hele vejen igennem.

Altså er der kun én fejl at rette: L's hopscotchmap er forkert, da den tælder sig selv som tændt, selvom det burde være slukket hele vejen igennem, da D viser dens plads.

| Indeks | Værdi | Hop      |
| ------ | ----- | -------- |
| 22     |       | 0000     |
| 23     | F     | 1000     |
| 24     |       | 0000     |
| 25     | B     | 1000     |
| 26     |       | 0000     |
| 27     | D     | 1100     |
| 28     | L     | **0000** |
| 29     | H     | 1000     |
| 30     |       | 0000     |
| 31     | A     | 1010     |
| 32     | I     | 1000     |
| 33     | J     | 0000     |
| 34     | C     | 1000     |
| 35     |       | 0000     |
| 36     | K     | 1000     |
| 37     |       | 0000     |
| 38     |       | 0000     |
| 39     | E     | 1000     |
| 40     |       | 0000     |
| 41     | G     | 1000     |
| 42     |       | 0000     |
### Del 2: Indsæt i tabel
![[Pasted image 20261229110746.png]]

#### M
Vi starter bare fra toppen. Vi kan se at M indekser til 31 ligesom A og J
- Eftersom A allerede har plads 32, tjekker vi de efterfølgende felter for frihed: 32, 33, 34 alle sammen fulde. **35 ledig**, men distancen fra 31 er $35-31=4>3$ (3 fordi det er det hopscotchmappet kan dække).
- Vi kigger så igen fra 32 op til 34 og tjekker efter den første celle $k$ ($j-k\leq H-1$ hvor j er celle 35 og H er længden af hopmap, altså 4), hvis hopmap markerer en værdi $y$ som er gemt før $j$ ($\text{pos}(y)<j$). _Den første dette gælder for er I, da dens hopmap viser dens eget indeks, 32_. Vi rykker så **I til 35** og opdaterer hopmap i indeks 32.
	- Først clearer vi det: **0000**
	- Dernæst tjekker vi om I's nye plads, 35 er indenfor rækkevidde: $35-32=3\leq 3$. Altså indenfor rækkevidde.
		- Vi kan så opdatere indeks 32's hopmap til **0001** da vi nu har en værdi 3 felter længere henne som mapper til indeks 32.
- Vi placerer så M i indeks 32
- Så skal hopmap i indeks 31 opdateres for at reflektere M's plads: **1110**

Så får vi for denne ene værdi

| Indeks | Værdi | Hop      |
| ------ | ----- | -------- |
| ...    | ...   | ...      |
| 31     | A     | **1110** |
| 32     | M     | **0001** |
| 33     | J     | 0000     |
| 34     | C     | 1000     |
| 35     | I     | 0000     |
| ...    | ...   | ...      |

#### N
N indekser til 35, som vi lige har fyldt ud med I. Altså må vi kigge fremad.
- Vi kigger efter første ledige plads
	- Indeks 36 er fyldt (K)
	- Indeks 37 er tomt og $37-35=2\leq 3$.
- Vi placerer N er indeks 37
- Vi opdaterer dernæst hopmap i indeks 35 for at reflektere N's nye plads: **0010**

Så får vi denne tabel

| Indeks | Værdi | Hop      |
| ------ | ----- | -------- |
| ...    | ...   | ...      |
| 31     | A     | 1110 |
| 32     | M     | 0001 |
| 33     | J     | 0000     |
| 34     | C     | 1000     |
| 35     | I     | **0010** |
| 36     | K     | 1000     |
| 37     | N     | 0000     |
| ...    | ...   | ...      |

#### O
O indekser til 26, denne plads er fri, så vi indsætter bare O og opdaterer hopmappet for denne plads for at vise at O hører til der

| Indeks | Værdi | Hop  |
| ------ | ----- | ---- |
| ...    | ...   | ...  |
| 26     | O     | 1000 |
| ...    | ...   | ...  |

#### P
P indekser til 39, som er taget af E, så vi begynder at lede efter en ny plads
- Indeks 40 er frit og $40-39=1\leq 3$, altså placerer vi P her
- Vi opdaterer hopmappet i indeks 39 for at reflektere P's plads: **1100**

| Indeks | Værdi | Hop      |
| ------ | ----- | -------- |
| ...    | ...   | ...      |
| 39     | E     | **1100** |
| 40     | P     | 0000     |
| ...    | ...   | ...      |

#### Q
Q indekser til 27, som er taget af D. Vi kigger altså fremad
- Plads 28 er taget af L
- Plads 29 er taget af H
- Plads 30 er fri og $30-27=3\leq 3$. Vi placerer Q her.
- Vi opdaterer hopmappet i indeks 27 for at reflektere Q's plads: **1101**

| Indeks | Værdi | Hop      |
| ------ | ----- | -------- |
| ...    | ...   | ...      |
| 27     | D     | **1101** |
| 28     | L     | 0000     |
| 29     | H     | 1000     |
| 30     | Q     | 0000     |
| ...    | ...   | ...      |

#### Den endelige tabel

| Indeks | Værdi | Hop      |
| ------ | ----- | -------- |
| 22     |       | 0000     |
| 23     | F     | 1000     |
| 24     |       | 0000     |
| 25     | B     | 1000     |
| 26     | O     | 1000     |
| 27     | D     | 1100     |
| 28     | L     | **0000** |
| 29     | H     | 1000     |
| 30     |       | 0000     |
| 31     | A     | 1110     |
| 32     | M     | 0001     |
| 33     | J     | 0000     |
| 34     | C     | 1000     |
| 35     | I     | 0010     |
| 36     | K     | 1000     |
| 37     | N     | 0000     |
| 38     |       | 0000     |
| 39     | E     | 1000     |
| 40     |       | 0000     |
| 41     | G     | 1000     |
| 42     |       | 0000     |
