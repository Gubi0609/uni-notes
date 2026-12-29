---
tags: [cheatsheet, algorithms, data-structures, exam]
aliases: [Algorithms and Data Structures Cheatsheet]
---
# Algorithms and Data Structures - Exam Cheatsheet

> [!info] How to use
> Obsidian Markdown. Click any entry in the table of contents to jump (heading links). Every section starts with a **Keywords** box (EN / DA) - use Ctrl+F on either language. All code is **C++17**. Figures are Mermaid diagrams or references to PDF pages: **[Exams]** = mergedExamsAndPortfolio.pdf, **[Exercises]** = mergedExercises.pdf, **[Extra]** = extraMaterialNew.pdf.
> Course aims covered: data structures (list, stack, queue, tree, BST, AVL, heap, graph), algorithm principles (greedy, divide and conquer, dynamic programming), complexity analysis incl. recurrences, OO implementation in C++.

## Table of Contents
- [[#1 Exam Overview]]
- [[#2 Exam Question Map]]
- [[#3 Math Toolbox]]
    - [[#Induction proof template (*induktionsbevis*)]]
    - [[#Telescoping (*teleskopering*)]]
    - [[#Other small facts]]
- [[#4 Recursion]]
- [[#5 Big-Oh Analysis]]
    - [[#Rules of thumb (*tommelfingerregler*)]]
    - [[#Experimental method (allowed and encouraged: "gerne ved hjælp af testresultater")]]
    - [[#Answers to all Big-Oh tasks in the material]]
- [[#6 Recurrences]]
    - [[#Method 1 - Telescoping (the course method)]]
    - [[#Method 2 - Recursion tree]]
    - [[#Method 3 - Master theorem (`T(N) = a·T(N/b) + Θ(N^k)`)]]
    - [[#Method 4 - Substitution]]
    - [[#Average-case QuickSort (full chain, [Extra] p31-32)]]
    - [[#QuickSelect (k-th smallest, linear average) - exercise [Exercises] p8-9]]
    - [[#BST average depth (internal path length)]]
    - [[#Fibonacci (naive)]]
- [[#7 Stacks Queues and Lists]]
- [[#8 Hashing]]
    - [[#8.1 Basics]]
    - [[#8.2 Collision strategies]]
    - [[#8.3 Hashing by hand - recipe]]
    - [[#8.4 Code: quadratic probing table, chaining, Balls and Bins]]
    - [[#8.5 Balls and Bins / Power of Two Choices (Weiss 5.7)]]
    - [[#8.6 Extendible hashing (*data on disk*)]]
    - [[#8.7 Cuckoo hashing (Pagh, [Extra] p25-30)]]
    - [[#8.8 Hopscotch hashing (Herlihy, Shavit, Tzafrir; [Extra] p9-24)]]
- [[#9 Priority Queues and Heaps]]
    - [[#Operations (draw the array and the tree!)]]
    - [[#Checking an array: "can this be a priority queue? where does heap order fail?"]]
    - [[#changePriority(fromP, toP) - Exercise 13 (min-heap, step by step)]]
- [[#10 Sorting]]
- [[#11 Trees]]
    - [[#11.1 Terminology]]
    - [[#11.2 Traversals]]
    - [[#11.3 "Describe this tree" checklist (Jan 2026 Opg 6, Feb 2026 Opg 6)]]
    - [[#11.4 BST code]]
    - [[#11.5 AVL tree (Adelson-Velskii and Landis)]]
    - [[#11.6 Splay tree, B-tree]]
    - [[#11.7 Tree coding problems (class exams, [Exercises] p20-23)]]
- [[#12 Graphs]]
    - [[#12.1 Basics]]
    - [[#12.2 Topological sort (*topologisk sortering*)]]
    - [[#12.3 Shortest paths (single source `s`; same cost for "all vertices" as for one target)]]
    - [[#12.4 Minimum spanning tree (MST, *minimum udspændende træ*)]]
    - [[#12.5 Network flow (*netværksflow*)]]
    - [[#12.6 Critical path analysis (activity planning, [Exercises] p3-7)]]
- [[#13 Algorithm Design Techniques]]
- [[#14 Array and String Problem Patterns]]
    - [[#14.1 Two numbers with sum X in a sorted array (Feb 2024 Opg 1)]]
    - [[#14.2 Three numbers whose sum is closest to a power of 2 (Portfolio Opg 4)]]
    - [[#14.3 Mountains (Feb 2026 Opg 3)]]
    - [[#14.4 Count palindromes in a text (Jan 2026 Opg 3)]]
    - [[#14.5 Majority vote - more than 50 % (Portfolio Opg 11, class Opg 2)]]
    - [[#14.6 Most frequent word (class exam, [Exercises] p27)]]
    - [[#14.7 Most frequent integer in an array with values 0..100 (Exercises Ex 16)]]
    - [[#14.8 Is Z = X^Y (X>2, Y>2, Z < 100 000)? (Portfolio Opg 7)]]
    - [[#14.9 Small "project euler" tasks (Exercises Ex 7, 9, 20, 25)]]
    - [[#14.10 QuickSelect (k-th smallest, [Exercises] p8)]]
    - [[#14.11 Selection problem and other lecture items]]
- [[#15 Exam Answer Templates]]
- [[#16 Pitfalls and Corrections]]
- [[#17 Useful C++ Code]]
    - [[#17.1 Header block and I/O]]
    - [[#17.2 STL containers: cost cheat sheet]]
    - [[#17.3 Strings and characters]]
    - [[#17.4 Numbers]]
    - [[#17.5 Random numbers and timing (experiments for Big-Oh)]]
    - [[#17.6 Classes, templates, pointers, memory]]
    - [[#17.7 File reading (semicolon-separated)]]
    - [[#17.8 Test harness for an algorithm (use for "gerne ved hjælp af testresultater")]]
    - [[#17.9 Quick reference: time complexity of everything in the course]]

---

## 1 Exam Overview

> [!tip] Keywords
> **EN:** exam format, written exam, offline aids, grading, 7-point scale, portfolio
> **DA:** eksamen, skriftlig eksamen, offline hjælpemidler, karakter, 7-trinsskala, opgaveportefølje

- 3-hour written exam, offline aids, no censor, 7-point scale. Approved portfolio is a prerequisite.
- Hand in **ONE pdf**, nothing else. Code must be **editable text** (no screenshots). Explanations may be in Danish or English.
- Programming tasks: free choice of Java / C# / C++ (this sheet uses **C++**).
- Typical exam = 6 tasks (Jan 2026, Feb 2026) or ~11 shorter tasks (portfolio-style set). Points are given per task, so **always attempt every task** and always **justify** Big-Oh answers.
- Language of tasks is Danish; key phrases: *Begrund dit svar* = justify; *Giv dit bedste bud* = best guess (a test table counts as justification); *Vis hvordan tabellen ser ud* = show the table; *Angiv rækkefølgen* = list the order.
- Where figures are needed, this sheet refers to PDF pages: **[Exams]** = mergedExamsAndPortfolio.pdf (Jan 2026 p1-5, Feb 2026 re-exam p6-10, Feb 2024 re-exam p11-15, portfolio-style set p16-19), **[Exercises]** = mergedExercises.pdf, **[Extra]** = extraMaterialNew.pdf (sorting note p1-8, Hopscotch paper p9-24, Cuckoo note p25-30, Quicksort average p31-32).

## 2 Exam Question Map

> [!tip] Keywords
> **EN:** question types, past exams, what to expect, index
> **DA:** opgavetyper, tidligere eksamener, hvad kan komme

| Task type (EN / DA) | Seen in | Go to |
|---|---|---|
| Recursive method (sum, count, factorial, log, isSorted, vowels, additive) / *rekursiv algoritme* | every exam | [[#4 Recursion]] |
| Big-Oh of a loop nest / *Store-O tidskompleksitet* | every exam (1-2 per exam) | [[#5 Big-Oh Analysis]] |
| Big-Oh of recursive method (Fibonacci), recurrences / *rekurrens* | portfolio set, exercises | [[#6 Recurrences]] |
| Hash table by hand: linear / quadratic / rehash / hopscotch | every exam | [[#8 Hashing]] |
| Priority queue: find heap-order error, insert, deleteMin | every exam | [[#9 Priority Queues and Heaps]] |
| Binary search tree: traversals, IPL, properties, tree code | every exam | [[#11 Trees]] |
| MST (Prim / Kruskal), Dijkstra, topsort, critical path | Feb 2026, Feb 2024, exercises | [[#12 Graphs]] |
| Array/string algorithm with complexity (two-sum, mountains, palindromes, majority, word count) | Jan 2026, Feb 2026, Feb 2024, class | [[#14 Array and String Problem Patterns]] |
| Sorting algorithm choice / write one / counting sort in O(N) | Feb 2024 | [[#10 Sorting]] |
| Tree-coding (twig, branch, findRoute, minimal height) | class exams | [[#11 Trees]] (section 11.7) |
| Project-style (activity planning, QuickSelect, Balls and Bins, Collatz) | class | [[#12 Graphs]] (12.6), [[#14 Array and String Problem Patterns]], [[#8 Hashing]] (8.5) |
| How to phrase answers | - | [[#15 Exam Answer Templates]] |
| Mistakes seen in my own portfolio answers | - | [[#16 Pitfalls and Corrections]] |

**Strategy:** (1) read all tasks, take the cheap points first (heap/hash/tree-by-hand, recursion), (2) for code tasks write the simplest correct solution first, state complexity, then mention possible optimisation (graders ask "discuss optimisation"), (3) for Big-Oh give: loop-by-loop analysis + final answer + (if time) a quick test table.

## 3 Math Toolbox

> [!tip] Keywords
> **EN:** logarithm base 2, summation, geometric series, induction proof, telescoping, harmonic sum
> **DA:** totals-logaritme, summation, geometrisk række, induktionsbevis, teleskopering

- Always **log base 2**. `log2(N)` = number of times N can be halved. `2^h` doubles per level.
- Halving a problem repeatedly -> `O(log N)` -> **recurrences**.

| Formula | Value |
|---|---|
| 1+2+...+N | `N(N+1)/2` = O(N²) |
| 1²+2²+...+N² | `N(N+1)(2N+1)/6` = O(N³) |
| sum of first n odd numbers | `n²` |
| sum of first n cubes | `(n(n+1)/2)²` |
| 2⁰+2¹+...+2^k | `2^(k+1) - 1` |
| 3⁰+3¹+...+3ⁿ | `(3^(n+1) - 1)/2` |
| harmonic 1+1/2+...+1/N | ≈ ln N = O(log N) |
| perfect binary tree height h | N = `2^(h+1) - 1` nodes, 2^h leaves |
| min height of tree with N nodes | `floor(log2 N)` |
| sum of heights in perfect tree | `N - (h+1)` < N (why buildHeap is O(N)) |

### Induction proof template (*induktionsbevis*)
1. **Base case** (e.g. n = 1) - show it is true.
2. **Hypothesis:** assume the claim holds for n.
3. Show it holds for **n+1**: take the formula for n and add the new term, then rewrite to the formula with n+1 inserted.
4. Two expressions equal -> proven (QED / EOP).

Worked (all from the lecture exercises):
- **Sum of first n odds = n²:** `n² + (2(n+1)-1) = n² + 2n + 1 = (n+1)²`.
- **Cubes:** `n²(n+1)²/4 + (n+1)³ = (n+1)²(n² + 4n + 4)/4 = (n+1)²(n+2)²/4`.
- **Σ 1/((2k-1)(2k+1)) = n/(2n+1):** add `1/((2n+1)(2n+3))`: `(n(2n+3)+1)/((2n+1)(2n+3)) = (2n+1)(n+1)/((2n+1)(2n+3)) = (n+1)/(2n+3)` ✔
- **7ⁿ - 1 divisible by 6:** `7^(n+1) - 1 = 7(7ⁿ - 1) + 6`.
- **8ⁿ - 3ⁿ divisible by 5:** `8^(n+1) - 3^(n+1) = 8(8ⁿ - 3ⁿ) + 5·3ⁿ`.
- **n = 4x + 5y for n ≥ 12:** strong induction; base cases 12=3·4, 13=2·4+5, 14=4+2·5, 15=3·5; for n ≥ 16 use n-4 (≥12) and add one 4.
- **1+3+3²+...+3ⁿ = (3^(n+1)-1)/2:** `(3^(n+1)-1)/2 + 3^(n+1) = (3·3^(n+1) - 1)/2 = (3^(n+2)-1)/2`.

### Telescoping (*teleskopering*)
A sum where most terms cancel. Used for recurrences (see [[#6 Recurrences]]).

### Other small facts
- **Euler path (Königsberg bridges):** a connected graph has a path using every edge exactly once iff it has **0 or 2** vertices of odd degree. Königsberg has 4 odd vertices -> no.
- **Algorithm** = finite sequence of well-defined, computer-implementable instructions. **Data structure** = organisation of data + relations + operations (like a class).
- **N** = number of elements (to sort, in list, nodes/edges in graph).

## 4 Recursion

> [!tip] Keywords
> **EN:** recursion, base case, recursive step, divide and conquer, call stack, activation record, redundant calls, verification
> **DA:** rekursion, basis, rekursivt trin, del og hersk, runtime-stak, aktiveringspost, overflødige kald

**Rules:** (1) a base case that stops, (2) every call makes progress toward it, (3) *assume the recursive call works* (design rule), (4) never solve the same instance twice (naive Fibonacci!). The OS runtime stack stores activation records. Recursive algorithms can be proven correct by induction.

**"Optimise to avoid redundant calls"** (portfolio tasks): don't recurse on N-1 and `if`-skip; first *round N down* to the first valid number (odd / multiple of 3 / even), then recurse with the correct **step** (2, 3, ...).

**Template for arrays:** pass the array + length (C++) or an index, recurse on `n-1` or `index+1`.

```cpp
long long fact(int n)                       { return n <= 1 ? 1 : n * fact(n - 1); }        // 5! = 120
int sumTo(int N)                            { return N <= 0 ? 0 : N + sumTo(N - 1); }        // 1+...+N
int logTwo(int N)                           { return N == 1 ? 0 : 1 + logTwo(N / 2); }      // N power of 2: 32->5, 4096->12

// sum of array
int sumArr(const int a[], int n)            { return n == 0 ? 0 : a[n - 1] + sumArr(a, n - 1); }       // {15,17,6,21,8} -> 67
// number of occurrences of val
int countOcc(const int a[], int n, int val) { return n == 0 ? 0 : (a[n - 1] == val) + countOcc(a, n - 1, val); }

// is sorted?  call isSorted(arr, 0, len)
bool isSorted(const int arr[], int index, int len) {
    if (index >= len - 1) return true;           // 0 or 1 element left
    if (arr[index] > arr[index + 1]) return false;
    return isSorted(arr, index + 1, len);
}

// sums that skip numbers: round N down first, then step by 2 / 3
int sumOdd(int N)        { if (N < 1) return 0; if (N % 2 == 0) N--; return N + sumOdd(N - 2); }          // 9 -> 25
int sumOddSquares(int N) { if (N < 1) return 0; if (N % 2 == 0) N--; return N * N + sumOddSquares(N - 2); } // 8 -> 84
int sumEvenSquares(int N){ if (N < 2) return 0; if (N % 2 == 1) N--; return N * N + sumEvenSquares(N - 2); }// 9 -> 120
int sumDivBy3(int N)     { if (N < 3) return 0; N -= N % 3;          return N + sumDivBy3(N - 3); }         // 12 -> 30, 14 -> 30

// strings
bool isVowel(char c) { return c=='a'||c=='e'||c=='i'||c=='o'||c=='u'||c=='y'; }
int antalVokaler(const std::string& s, int l) {   // l = length - 1 (index of last char)
    if (l < 0) return 0;
    return isVowel(s[l]) + antalVokaler(s, l - 1);        // "stationsbygninger" -> 6
}
int countChar(const std::string& s, char c, size_t i = 0) {
    if (i == s.size()) return 0;
    return (s[i] == c) + countChar(s, c, i + 1);           // "banana",'a' -> 3
}
bool linear(const std::string& s, char c, int l) {         // does s (length l) contain c?
    if (l == 0) return false;
    return s[l - 1] == c || linear(s, c, l - 1);
}
// three consecutive digits where the third = sum of the two before ("82842605" -> true)
bool additive(const std::string& s, size_t i = 0) {
    if (i + 2 >= s.size()) return false;
    if ((s[i + 2] - '0') == (s[i] - '0') + (s[i + 1] - '0')) return true;
    return additive(s, i + 1);          // index instead of s.erase(0,1): no O(N) copying
}

// binary search, array sorted, T(N)=T(N/2)+O(1) -> O(log N)
bool binSearch(const int a[], int lo, int hi, int v) {
    if (lo > hi) return false;
    int mid = lo + (hi - lo) / 2;
    if (a[mid] == v) return true;
    return a[mid] < v ? binSearch(a, mid + 1, hi, v) : binSearch(a, lo, mid - 1, v);
}

// Fibonacci: naive = O(phi^n) ~ O(2^n); with memo = O(n)
long long fibMemo(int n, std::vector<long long>& memo) {
    if (n <= 1) return n;
    if (memo[n]) return memo[n];
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
}
```

**Tracing example** `f(x) = 2·f(x-1) + x²`, f(0)=0: f(1)=1, f(2)=6, f(3)=21, f(4)=58, f(5)=141. Problem is reduced on the way down (divide), solution built on the way back (conquer).

**Tip:** ASCII: `'0'` = 48, `'7'` = 55, so `s[i] - '0'` gives the digit value.

## 5 Big-Oh Analysis

> [!tip] Keywords
> **EN:** Big-Oh, time complexity, growth rate, loop analysis, best/average/worst case, lower bound, Omega, Theta, experiments
> **DA:** Store-O, tidskompleksitet, vækstrate, løkkeanalyse, bedste/gennemsnitlige/værste tilfælde, nedre grænse

**Definition:** `T(N) = O(f(N))` if there are constants `c, n0` with `T(N) <= c·f(N)` for all `N >= n0`. (Example: `10N + 1000 <= 11N` for `N >= 1000`.) Drop constants and lower-order terms: `5N/3 + N -> O(N)`. Ω = lower bound, Θ = tight bound.

**Growth order:** `1 < log N < sqrt N < N < N log N < N² < N³ < 2^N < N!`
Example N = 65 536: N log N = 1 048 576 but N² = 4 294 967 296.

### Rules of thumb (*tommelfingerregler*)
| Code | Cost |
|---|---|
| halving the problem / `i *= 2` / `i += i` / `j += j+1` / `k /= 10` | `O(log N)` |
| one loop to N | `O(N)` |
| two loops **in sequence** | `O(N)` (add, take the max) |
| loop to N with halving inside | `O(N log N)` |
| two nested loops | `O(N²)` |
| three nested loops | `O(N³)` |
| all subsets / naive recursion `T(n-1)+T(n-2)` | `O(2^N)` |
| loop `i < sqrt(N)` | `O(sqrt N)`; `i < N*sqrt(N)` -> `O(N^1.5)` |
| `k += c` (step c) | `O(N/c)` |
| `k += (i+j+5)` (step grows with i, j) | harmonic: `N/(i+j+5)` per pass |

**Procedure:** (1) cost of each loop *given its update statement* (note `i += i`, `j *= 2` inside the body!), (2) **nested = multiply, sequential = add**, (3) a `break` shortens the loop to the break point (e.g. `if (k==1) break` -> constant), (4) keep the dominating term.

**Careful:** `for (i=0;i<N;i++){ ... i += i; }` is `i -> 2i+1`, so O(log N). Starting at 0 with `j*=2` and `j++` gives j = 0,1,2,3,6,7,14,15,... still O(log N).

### Experimental method (allowed and encouraged: "gerne ved hjælp af testresultater")
Add a counter `x`, run for N, 2N, 4N... and look at the ratio x(2N)/x(N): ≈2 -> O(N); ≈4 -> O(N²); ≈8 -> O(N³); slightly above 2 -> O(N log N); ratio ≈ 2^1.5=2.83 -> O(N^1.5). Or divide x by a candidate function and check it levels off (see C++ helper in [[#17 Useful C++ Code]]).

### Answers to all Big-Oh tasks in the material
| Task | Answer | Reason |
|---|---|---|
| Jan 2026 Opg 2 (`i<N`, `j+=j+1`, `k+=(i+j+5)`, `if(i>1024) i++`) | **O(N log² N)** (best guess) | outer N (the extra `i++` only halves it); middle log N; inner `N/(i+j+5)`: for a given i, the log i values of j below i each cost ~N/i -> `N·log i / i`; Σ_i = `N·(log N)²/2`. Tests: x/(N·log² N) = 0.41, 0.34, 0.29, 0.27, 0.25, 0.24 for N = 2^10..2^20 (slowly levelling; lower-order N log N term). |
| Feb 2026 Opg 2 (`i < N*sqrt N`, `j<N` with `j*=2`, `k<10N`) | **O(N^2.5 · log N)** | `N^1.5 · log N · N`. Test: x/(N^2.5 log N) ≈ 11-12 and flat. |
| Feb 2024 Opg 2 (10000, `j<10N`, `k=N; k/=10`) | **O(N log N)** | 10000 is constant, j loop = N, k loop = log₁₀ N |
| Portfolio Opg 2 (`i+=i`, `j*=2`, `k<N√N`, plus `i<N*N`) | **O(N²)** | `log²N · N^1.5 + N²` = O(N²) |
| Portfolio Opg 5 (`i<=√N`, `j<=N`, `k*=2`) | **O(N^1.5 · log N)** | `√N · N · log N` |
| Exercise 10 (`i<N`, `j<N/2`, `k*=2`) | **O(N² log N)** | |
| Exercise 15 / lecture task 2 (`i<len/2`, `j<len`, `k` breaks at `len/2`) | **O(N³)** | `N/2 · N · N/2` |
| Exercise 22 / lecture task 1 (`break` at `k==1`) | **O(N²)** | k loop = 2 iterations; `N · N/2 · 2` |
| Lecture task 3 (`func1` calls `func2(N)` N times, func2 = N) | **O(N²)** | |
| Lecture `bigOh(n)` (`i*=2`, `j<=n`, `k<=n`) | **O(n² log n)** | test table x = n²·log n |
| `myMethod(n-1)+myMethod(n-2)` | **O(2^n)** (tight: φⁿ, φ=1.618) | see [[#6 Recurrences]] |
| Majority vote by sorting then scan | **O(N log N)** | sort dominates; scan O(N) is *added* |
| Selection (k-th) by sorting | O(N log N); QuickSelect average O(N) | |
| Best / avg / worst | Bubble: best O(N) (sorted + swapped flag), avg/worst O(N²). Quick: avg O(N log N), worst O(N²). Merge: always O(N log N). | |

**Case analysis:** best / average / worst; averages need a distribution assumption (are all inputs equally likely? sorted input?).

## 6 Recurrences

> [!tip] Keywords
> **EN:** recurrence, telescoping, substitution, recursion tree, master theorem, Fibonacci, Hanoi, QuickSort average
> **DA:** rekurrens, teleskopering, substitutionsmetode, rekursionstræ, master-teorem

A recurrence describes `T(N)` via smaller inputs. Typical: MergeSort `T(N)=2T(N/2)+N`, binary search `T(N)=T(N/2)+1`, Hanoi `T(N)=2T(N-1)+1`, Fibonacci `T(n)=T(n-1)+T(n-2)+1`.

### Method 1 - Telescoping (the course method)
1. Divide by something so the first term on the right equals the left of the next equation (for `2T(N/2)` divide by N).
2. Write the equation for N, N/2, N/4, ..., down to the base case.
3. Add all left sides and all right sides; the middle terms cancel.
4. Multiply back.

**MergeSort**
```
T(N)/N     = T(N/2)/(N/2) + 1
T(N/2)/(N/2) = T(N/4)/(N/4) + 1
...
T(2)/2     = T(1)/1 + 1
-----------------------------------------
T(N)/N = T(1)/1 + log N   =>  T(N) = N + N log N = O(N log N)
```

**T(N) = T(N-1) + (N-1)** (all steps): expand `T(N) = T(N-1)+(N-1) = T(N-2)+(N-2)+(N-1) = ... = T(1) + 1+2+...+(N-1) = N(N-1)/2` -> **O(N²)**. Same shape: worst-case QuickSort `T(N)=T(N-1)+cN` -> Θ(N²).

**T(N) = T(N/2) + N**: `T(N) = N + N/2 + N/4 + ... + 1 < 2N` -> **O(N)**.

**T(N) = 2T(N-1) + 1** (Hanoi): `T(N) = 2^N - 1` -> **O(2^N)**.

### Method 2 - Recursion tree
Draw levels, sum the work per level, multiply by the number of levels. MergeSort: N work per level × log N levels.

### Method 3 - Master theorem (`T(N) = a·T(N/b) + Θ(N^k)`)
| Case | Result |
|---|---|
| `a > b^k` | `Θ(N^(log_b a))` |
| `a = b^k` | `Θ(N^k log N)` |
| `a < b^k` | `Θ(N^k)` |

### Method 4 - Substitution
Guess `T(N) <= kN` and verify by induction.

### Average-case QuickSort (full chain, [Extra] p31-32)
Pivot lands at position i with probability 1/N:
```
T(N) = (2/N)·Σ_{j=0}^{N-1} T(j) + cN
N·T(N)         = 2·Σ_{j<N} T(j) + cN²
(N-1)·T(N-1)   = 2·Σ_{j<N-1} T(j) + c(N-1)²
subtract:  N·T(N) - (N-1)·T(N-1) = 2·T(N-1) + 2cN - c   (drop -c)
N·T(N) = (N+1)·T(N-1) + 2cN
divide by N(N+1):  T(N)/(N+1) = T(N-1)/N + 2c/(N+1)
telescope:  T(N)/(N+1) = T(1)/2 + 2c·Σ_{j=3}^{N+1} 1/j = O(log N)
=> T(N) = O(N log N)
```

### QuickSelect (k-th smallest, linear average) - exercise [Exercises] p8-9
Worst case: pivot always extreme -> `T(N)=T(N-1)+cN` -> O(N²).
Average: only **one** side is recursed:
```
T(N) <= (2/N)·Σ_{j=N/2}^{N-1} T(j) + cN
guess T(j) <= k·j:   (2/N)·k·(3N²/8) + cN = (3k/4)·N + cN <= k·N   when k >= 4c
=> T(N) = O(N)
```
(Intuition: expected size of the recursed part ≤ 3N/4, so N + 3N/4 + (3/4)²N + ... = 4N.)

### BST average depth (internal path length)
`D(N) = (2/N)·Σ_{j=0}^{N-1} D(j) + N - 1` = O(N log N), so average node depth is O(log N) *if all insertion orders are equally likely*.

### Fibonacci (naive)
`T(n) = T(n-1) + T(n-2) + O(1)` (note: **+O(1)**, not +O(n)); calls grow like the Fibonacci numbers -> `O(φⁿ)` ≈ `O(2ⁿ)`.

## 7 Stacks Queues and Lists

> [!tip] Keywords
> **EN:** abstract data type (ADT), stack, LIFO, push, pop, queue, FIFO, enqueue, dequeue, circular queue, linked list, balanced parentheses
> **DA:** abstrakt datatype, stak, kø, cirkulær kø, linked list, balancerede parenteser

| ADT | Operations | Order | Cost |
|---|---|---|---|
| Stack (*stak*) | `push`, `pop`, `top` | LIFO (last in first out) | O(1) each |
| Queue (*kø*) | `enqueue`, `dequeue` | FIFO | O(1) each |
| Linked list | insert front O(1), find / remove O(N), insert at known position O(1) | - | |
| Array | index O(1), insert in the middle O(N) | - | |
| Priority queue | `insert`, `deleteMin` | by priority | O(log N) |

ADT = a set of objects + a set of operations; the implementation is hidden (precursor of OO).

```cpp
// --- own stack (linked list) ---
template <class T>
class Stack {
    struct Node { T val; Node* next; };
    Node* head = nullptr;
public:
    ~Stack() { while (!empty()) pop(); }
    void push(const T& x) { head = new Node{x, head}; }
    T pop() {
        if (!head) throw std::underflow_error("stack empty");
        Node* n = head; T v = n->val; head = n->next; delete n; return v;
    }
    const T& top() const { return head->val; }
    bool empty() const { return head == nullptr; }
};

// --- balanced parentheses, uses the stack, no counters; extended to {} [] ---
bool balPar(const std::string& text) {
    Stack<char> s;
    for (char c : text) {
        if (c == '(' || c == '{' || c == '[') s.push(c);
        else if (c == ')' || c == '}' || c == ']') {
            if (s.empty()) return false;
            char o = s.pop();
            if ((c == ')' && o != '(') || (c == '}' && o != '{') || (c == ']' && o != '[')) return false;
        }
    }
    return s.empty();
}

// --- circular queue in a fixed array ---
class CircularQueue {
    std::vector<int> a; int head = 0, count = 0;
public:
    explicit CircularQueue(int capacity) : a(capacity) {}
    bool isEmpty() const { return count == 0; }
    bool isFull()  const { return count == (int)a.size(); }
    bool enqueue(int x) { if (isFull()) return false; a[(head + count) % a.size()] = x; count++; return true; }
    bool dequeue(int& out) { if (isEmpty()) return false; out = a[head]; head = (head + 1) % a.size(); count--; return true; }
};

// --- singly linked list ---
struct ListNode { int val; ListNode* next; ListNode(int v, ListNode* n = nullptr) : val(v), next(n) {} };
class LinkedList {
    ListNode* head = nullptr;
public:
    ~LinkedList() { while (head) { ListNode* n = head; head = head->next; delete n; } }
    void pushFront(int v) { head = new ListNode(v, head); }
    void pushBack(int v) {
        if (!head) { head = new ListNode(v); return; }
        ListNode* p = head; while (p->next) p = p->next; p->next = new ListNode(v);
    }
    bool contains(int v) const { for (ListNode* p = head; p; p = p->next) if (p->val == v) return true; return false; }
    bool remove(int v) {
        ListNode** pp = &head;                     // pointer to the pointer that points to the node
        while (*pp && (*pp)->val != v) pp = &(*pp)->next;
        if (!*pp) return false;
        ListNode* n = *pp; *pp = n->next; delete n; return true;
    }
};
```

## 8 Hashing

> [!tip] Keywords
> **EN:** hash table, hash function, collision, load factor, separate chaining, linear probing, quadratic probing, double hashing, primary clustering, rehashing, lazy deletion, extendible hashing, cuckoo hashing, hopscotch hashing, balls and bins, power of two choices
> **DA:** hashtabel, hashfunktion, kollision, loadfaktor, separate chaining, lineær probing, kvadratisk probing, dobbelt hashing, klyngedannelse, rehashing, sletning, extendible hashing, cuckoo-hashing, hopscotch-hashing, to valg

### 8.1 Basics
- Store/find objects in **O(1)** expected time. Needs a **unique key** per object. Table size normally a **prime**.
- **Load factor** `λ = elements / table size` (always ≤ 1). Probing: keep `λ < 0.5`. Separate chaining: `λ ≈ 1`.
- **Trade-off:** speed is bought with space (table ≥ 2× the data).
- Compare lookup: unsorted array / linked list O(N); sorted array O(log N); BST O(log N); hash O(1); stack/queue O(1) but limited use.

**Hash function** (Horner, good and simple):
```cpp
int hashStr(const std::string& key, int tableSize) {
    unsigned long long h = 0;
    for (char c : key) h = 37 * h + c;
    return (int)(h % tableSize);
}
int hashInt(int x, int tableSize) { int h = x % tableSize; return h < 0 ? h + tableSize : h; }
```
Bad: summing characters (short keys cluster at the low indices: 8 chars × max 127 ≈ 1016 << 10 007).

### 8.2 Collision strategies
| Strategy | i-th probe / structure | Notes |
|---|---|---|
| Separate chaining | linked list per cell | no clustering, extra memory, `λ ≈ 1` |
| Linear probing | `(h + i) mod M` | **primary clustering** |
| Quadratic probing | `(h + i²) mod M` : h+1, h+4, h+9, ... | if M **prime > 3 and λ < 0.5** an empty cell is always found. Secondary clustering |
| Double hashing | `(h + i·h2(x)) mod M`, `h2(x) = R - (x mod R)`, R prime < M | h2 never 0. Slide: M=10, R=7: 49 -> 9 taken -> `9 + 7 - 49%7 = 16 -> 6` |
| Rehashing | when `λ ≥ 0.5` (or insert fails) | new size = **next prime ≥ 2·old**; scan the OLD table in index order and re-insert with the new hash function. O(N) |

- **Expected probes** (linear): unsuccessful `½(1 + 1/(1-λ)²)` (λ=0.5 -> 2.5; λ=0.9 -> 50), successful `½(1 + 1/(1-λ))`.
- **Deletion** in open addressing: never just empty the cell (breaks the probe chain). Use **lazy deletion** (mark DELETED; probing continues past it, an insert may reuse it).
- Quadratic probing wraps with `mod M` (e.g. size 11: 2+9=11 -> 0).

### 8.3 Hashing by hand - recipe
For each key in the given order: compute `h`. If free -> place. Otherwise probe `i=1,2,3,...` and write each probe (as the portfolio answer does). **Show the formula and every probe** - that is the "begrund dit svar".

**Worked: Portfolio Opg 8 / Feb 2024** (size 11, quadratic; V2 R3 P6 E8 F10; insert Q->7, C->8, H->2)
- Q: 7 free -> index 7.
- C: 8 taken; `(8+1) mod 11 = 9` free -> index 9.
- H: 2 taken; `2+1=3` taken; `2+4=6` taken; `2+9=11 mod 11 = 0` free -> index 0.
- Result: `0:H 2:V 3:R 6:P 7:Q 8:E 9:C 10:F`.

**Worked: [Exercises] p24 "1. Øvelse fra tidligere eksamen"** (size 11, h = x mod 11; inserted 22, 5, 16, 27)
- Check: 22->0; 5->5; 16->5 taken -> 6; 27->5 taken, 6 taken, `5+4=9` -> **table is correct** (0:22 5:5 6:16 9:27).
- Insert 1 -> 1. Insert 12 -> 12 mod 11 = 1 taken -> `1+1=2`. Insert 23 -> 1 taken, 2 taken, `1+4=5` taken, `1+9=10` free -> 10. (Do your age / exam number the same way. Note: **λ passes 0.5** after the 6th element -> mention rehash to prime 23.)

**Worked: Feb 2024 Opg 6** (size 16, `h(k) = 11k mod 16`, letters A=1..Z=26)
- First table, **linear**: D(4)=44%16=12, E(5)=55%16=7, M(13)=143%16=15, O(15)=165%16=5, C(3)=33%16=1, R(18)=198%16=6, A(1)=11, T(20)=220%16=12 taken -> 13.
  `1:C 5:O 6:R 7:E 11:A 12:D 13:T 15:M`
- Second table, **quadratic**: R->6, E->7, P(16)->0, U(21)=231%16=7 taken -> 8, B(2)=22%16=6 taken -> 7 taken -> `6+4=10`, L(12)=132%16=4, I(9)=99%16=3, C->1, A->11, N(14)=154%16=10 taken -> 11 taken -> `10+4=14`.
  `0:P 1:C 3:I 4:L 6:R 7:E 8:U 10:B 11:A 14:N`

**Worked: [Exercises] p12 Ex 6 (rehash)** old size 11, h = key mod 11, keys A1 W23 C3 O15 E5 S19 (W 23%11=1 -> probed to 2). 6/11 > 0.5 -> new size = next prime after 22 = **23**; re-insert in old index order (A, W, C, O, E, S) with `key mod 23`: A(1)->1, W(23)->0, C(3)->3, O(15)->15, E(5)->5, S(19)->19 (no collisions):
`0:W 1:A 3:C 5:E 15:O 19:S`

**Worked: [Exercises] p15 Ex 14** (size 11; D0 H1 V2 P5 X7 E8; insert key hashing to 1): 1 taken, `1+1=2` taken, `1+4=5` taken, `1+9=10` free -> **index 10**. (Note λ = 6/11 > 0.5: success is not guaranteed any more.)

**Hand exercises from the lecture (same hash for all keys, quadratic probing):**
- Size **16** (not prime), 5 keys: offsets i² mod 16 = 0, 1, 4, 9, 0, 9, 4, 1, ... Only the cells h, h+1, h+4, h+9 are ever reachable, so the **5th key cannot be inserted** (probe 4 gives h+16 ≡ h again). Show the first 4 placements and explain this.
- Size **11** (prime), 6 keys: offsets i² mod 11 = 0, 1, 4, 9, 5, 3, 3, 5, ... -> cells h, h+1, h+4, h+9, h+5, h+3: **all 6 fit** (a prime table always offers at least (M+1)/2 distinct cells; a 7th key would fail).

### 8.4 Code: quadratic probing table, chaining, Balls and Bins
```cpp
bool isPrime(int n) { if (n < 2) return false; for (long long i = 2; i * i <= n; i++) if (n % i == 0) return false; return true; }
int nextPrime(int n) { while (!isPrime(n)) n++; return n; }

class QuadraticHashTable {
    enum State { EMPTY, ACTIVE, DELETED };
    struct Cell { int key = 0; State st = EMPTY; };
    std::vector<Cell> t; int cur = 0;                       // cur = number of ACTIVE cells
    int hash(int k) const { int h = k % (int)t.size(); return h < 0 ? h + t.size() : h; }
    int findPos(int k) const {
        int offset = 1, pos = hash(k);
        while (t[pos].st != EMPTY && !(t[pos].st == ACTIVE && t[pos].key == k)) {
            pos += offset; offset += 2;                      // adds 1,3,5,.. = h+1, h+4, h+9, ...
            if (pos >= (int)t.size()) pos -= t.size();
        }
        return pos;
    }
    void rehash() {
        std::vector<Cell> old = t;
        t.assign(nextPrime(2 * old.size()), Cell());
        cur = 0;
        for (auto& c : old) if (c.st == ACTIVE) insert(c.key);
    }
public:
    explicit QuadraticHashTable(int size = 11) : t(nextPrime(size)) {}
    bool contains(int k) const { return t[findPos(k)].st == ACTIVE; }
    bool insert(int k) {
        int pos = findPos(k);
        if (t[pos].st == ACTIVE) return false;
        t[pos].key = k; t[pos].st = ACTIVE;
        if (++cur > (int)t.size() / 2) rehash();
        return true;
    }
    bool remove(int k) { int pos = findPos(k); if (t[pos].st != ACTIVE) return false; t[pos].st = DELETED; cur--; return true; }
};

// separate chaining
class ChainedHashTable {
    std::vector<std::list<int>> lists;
public:
    explicit ChainedHashTable(int size = 101) : lists(size) {}
    void insert(int k) { auto& l = lists[(k % lists.size() + lists.size()) % lists.size()]; if (std::find(l.begin(), l.end(), k) == l.end()) l.push_back(k); }
    bool contains(int k) const { auto& l = lists[(k % lists.size() + lists.size()) % lists.size()]; return std::find(l.begin(), l.end(), k) != l.end(); }
};

// Balls and Bins: N balls into N bins; returns max load. twoChoices = put ball in the emptier of two random bins
int ballsAndBins(int N, bool twoChoices, std::mt19937& rng) {
    std::vector<int> bin(N, 0);
    for (int i = 0; i < N; i++) {
        int a = rng() % N;
        if (!twoChoices) { bin[a]++; continue; }
        int b = rng() % N;
        (bin[a] <= bin[b] ? bin[a] : bin[b])++;
    }
    return *std::max_element(bin.begin(), bin.end());
}
```

### 8.5 Balls and Bins / Power of Two Choices (Weiss 5.7)
- N balls into N bins at random: expected max load `Θ(log N / log log N)`; with **two random choices** (take the emptier) `Θ(log log N)` - exponentially better.
- **Measured here** (50 runs): N = 10 007: one choice avg max ≈ **6.7** (worst seen 8), two choices ≈ **3.0** (worst 4). N = 32 749: one choice ≈ **7.4** (worst 9), two choices ≈ **3.2** (worst 4). The formulas `ln N / ln ln N` (4.2 / 4.4) and `log2 ln N` (3.2 / 3.4) give the **growth shape**, not exact values (hidden constants). Rule of thumb: make room for ~9-10 balls per bin with one choice, 4-5 with two choices.
- **Theorem 5.2:** N balls into M = N² bins: the probability that two balls share a bin is < 0.5 (so P(no collision) ≈ e^(-1/2) ≈ 0.61 - measured 0.609 for N = 100). Birthday paradox: collisions appear after ~√M balls.

### 8.6 Extendible hashing (*data on disk*)
Directory of `2^D` pointers indexed by the first D bits of the hash; each leaf (disk block) holds up to M items and has local depth d ≤ D. Insert into a full leaf: **split** the leaf (look at one more bit). If d would exceed D, **double the directory** (D+1). Lookup = 1 directory access + 1 disk access; no whole-table rehash.

### 8.7 Cuckoo hashing (Pagh, [Extra] p25-30)
- **Two hash functions** (two tables or one). Item x lives at `h1(x)` **or** `h2(x)` -> lookup/delete **worst case O(1)** (2 probes).
- Insert (Pagh's pseudocode): if x is already at `h1(x)` or `h2(x)` return; else put x at `h1(x)`, **kick out** the occupant, which goes to its *other* position, etc. The note loops **n times** (n = max number of items); after that assume a **cycle** -> choose new hash functions and **rehash** (the code below uses 32 as a practical limit).
- Works well only for **load < 0.5** (the analysis needs table size `r ≥ 2c(1+ε)n`; with c = 3 the probability of a cycle during εn insertions is ≤ 1/2, the expected number of rehashes ≤ Σ 2^-i = 1, so rehashing costs O(1) amortised per insertion). Hopscotch paper: cuckoo "tends to perform poorly when the table is more than 50 % full". Cuckoo graph: vertices = positions, an edge per item joining its two positions; a **cycle** in a component means an insert may fail.
- Compared with hopscotch: poor cache behaviour (two unrelated memory locations).
```cpp
class CuckooHash {
    int m;                                           // size of EACH of the two tables
    std::vector<std::optional<int>> T1, T2;
    long long a1, b1, a2, b2; int cnt = 0;
    std::mt19937_64 rng{12345};
    static constexpr long long P = 2147483647;       // prime
    int h(long long a, long long b, int x) const { return (int)(((a * x + b) % P) % m); }
    int h1(int x) const { return h(a1, b1, x); }
    int h2(int x) const { return h(a2, b2, x); }
    void newFunctions() { a1 = rng() % (P - 1) + 1; b1 = rng() % P; a2 = rng() % (P - 1) + 1; b2 = rng() % P; }
    bool place(int& x) {                             // false = too many kicks; x is then the homeless item
        for (int i = 0; i < 32; i++) {
            int p = h1(x);
            if (!T1[p]) { T1[p] = x; return true; }
            std::swap(x, *T1[p]);                    // throw out the occupant of table 1
            p = h2(x);
            if (!T2[p]) { T2[p] = x; return true; }
            std::swap(x, *T2[p]);                    // throw out the occupant of table 2
        }
        return false;
    }
    void rebuild(int newM, int homeless) {
        std::vector<int> items{homeless};
        for (auto& c : T1) if (c) items.push_back(*c);
        for (auto& c : T2) if (c) items.push_back(*c);
        m = newM;
        for (;;) {
            T1.assign(m, std::nullopt); T2.assign(m, std::nullopt); newFunctions();
            bool ok = true;
            for (int v : items) { int x = v; if (!place(x)) { ok = false; break; } }
            if (ok) return;
        }
    }
public:
    explicit CuckooHash(int size = 11) : m(size), T1(size), T2(size) { newFunctions(); }
    bool contains(int x) const { return T1[h1(x)] == x || T2[h2(x)] == x; }
    void insert(int x) {
        if (contains(x)) return;
        cnt++;
        if (cnt > m) { rebuild(2 * m + 1, x); return; }   // load factor > 0.5 -> grow
        if (!place(x)) rebuild(m, x);                      // cycle -> new hash functions
    }
    void remove(int x) {
        if (T1[h1(x)] == x) { T1[h1(x)].reset(); cnt--; }
        else if (T2[h2(x)] == x) { T2[h2(x)].reset(); cnt--; }
    }
};
```

### 8.8 Hopscotch hashing (Herlihy, Shavit, Tzafrir; [Extra] p9-24)
- **One** hash function, open addressing, **neighbourhood size H** (paper: H = 32; exam tables: **H = 4**, a 4-bit hop word).
- An item with `h(x) = i` is always found in cells **i .. i+H-1**. Each cell i keeps a **hop-information bitmap** telling which of the next H cells hold items that hashed to i. **Bit 0 (leftmost) = offset 0**, e.g. hop `1010` at index 31 means cells 31 and 33 contain items with hash 31.
- `contains`: read the bitmap, check only those cells: O(1) deterministic (≤2 cache lines). `remove`: clear cell + clear bit.
- **Insert x with h(x)=i:**
  1. Linear-probe from i to the first empty cell j.
  2. If `j - i <= H-1`: place x at j, set bit `j-i` in cell i's hop word. Done.
  3. Otherwise **move the empty cell closer**: look at cells j-(H-1), ..., j-1 (**ascending order**); find the first cell k (with `j - k <= H-1`) whose hop word marks an item y that is stored **before** j (`pos(y) < j`). Move y into j, update bit in k's hop word (clear old offset, set new offset). The empty cell is now at y's old position. Repeat from step 2.
  4. If no such item exists (or the bucket already holds H items) -> **resize/rehash**.
- Strengths: works at **90 %+ load** (λ up to 0.9-0.99), no cycles (unlike cuckoo), good cache locality (proximity), and a simple hash function. Probability that a bucket exceeds H=32 items is ≤ 1/32!.
- Expected number of slots probed to find an empty one: `½(1 + 1/(1-λ)²)`.

**Worked: Jan 2026 Opg 4** ([Exams] p4; H = 4)
- **Find the error:** hop at index 28 is `1000` but no item hashes to 28 (L hashes to 27 and sits at 28). Bucket 27 correctly shows `1100` (D at 27, L at 28). **Correct index 28 to `0000`.**
- Insert **M(31):** probe 31,32,33,34 full, 35 empty, distance 4 > 3. Check bucket 32 first: it owns I (at 32), move I to 35 (distance 3 ok) -> bucket 32 hop becomes `0001`; free cell is 32 (distance 1) -> **M at 32**, bucket 31 hop `1110`.
- **N(35):** cell 35 holds I; 36 K; 37 free (distance 2) -> N at 37, bucket 35 hop `0010`.
- **O(26):** free -> 26, hop `1000`.
- **P(39):** 39 E taken, 40 free -> P at 40, bucket 39 hop `1100`.
- **Q(27):** 27 D, 28 L, 29 H, 30 free (distance 3) -> Q at 30, bucket 27 hop `1101`.

| Idx | Val | Hop | Idx | Val | Hop |
|---|---|---|---|---|---|
| 22 | | 0000 | 33 | J | 0000 |
| 23 | F | 1000 | 34 | C | 1000 |
| 24 | | 0000 | 35 | I | 0010 |
| 25 | B | 1000 | 36 | K | 1000 |
| 26 | O | 1000 | 37 | N | 0000 |
| 27 | D | 1101 | 38 | | 0000 |
| 28 | L | 0000 | 39 | E | 1100 |
| 29 | H | 1000 | 40 | P | 0000 |
| 30 | Q | 0000 | 41 | G | 1000 |
| 31 | A | 1110 | 42 | | 0000 |
| 32 | M | 0001 | | | |

(Other valid displacement choices exist; state the rule you used.)

**Worked: [Exercises] p26 (H = 4, table 44-57)**: A47 B51 C55 D51 E46 F51 G49 H53 I50 J51.
A->47, B->51, C->55, D->52 (hop51 `1100`), E->46, F->53 (hop51 `1110`), G->49, H: 53 taken -> 54 (hop53 `0100`), I->50, **J(51):** first free cell is 56, distance 5 > 3 -> check buckets 53,54,55: bucket 53 owns H at 54 -> move H to 56 (hop53 `0001`) -> free cell 54 is distance 3 from 51 -> J at 54, hop51 `1111`.
**Problem when the next key hashes to 50:** cells 50-56 are all full; the only free cell is 57 (distance 7). Moving the free cell down needs an item that hashed within 3 cells before it and is stored before it: bucket 55's C could move to 57, freeing 55 (distance 5, still too far), but then no bucket 52-54 owns an item stored before 55 (bucket 53 owns only H, which now sits *after* 55 at 56; buckets 52 and 54 own nothing; bucket 51's items B, D, F, J are before 55, but bucket 51's neighbourhood is cells 51-54, so cell 55 is out of their reach) -> **no displacement possible -> the table must be resized/rehashed.** Final state before the problem: `46 E, 47 A, 49 G, 50 I, 51 B, 52 D, 53 F, 54 J, 55 C, 56 H`, free cells 44, 45, 48, 57.

**Sequence for the drawing:** if asked to "show the table" always give Index | Value | Hop.

## 9 Priority Queues and Heaps

> [!tip] Keywords
> **EN:** priority queue, binary heap, heap order property, complete binary tree, insert, percolate up, deleteMin, percolate down, buildHeap, heapsort, min-heap, max-heap, changePriority
> **DA:** prioritetskø, binær heap, heap order, komplet binært træ, indsæt, deleteMin, buildHeap, heapsort, ændre prioritet

- Use: print jobs, CPU scheduling, urgent orders. Operations **insert** and **deleteMin** in **O(log N)** (a plain list would give O(N)).
- **Complete binary tree** stored in an array, **index 0 unused**:
  `parent(i) = i/2`, `left(i) = 2i`, `right(i) = 2i+1`.
- **Heap order (min-heap):** every node ≤ all its descendants (root = minimum). Max-heap = reverse (exercises use max-heaps with deleteMax).
- Not related to the C++ runtime heap.

| Operation | Cost |
|---|---|
| findMin | O(1) |
| insert | O(log N) worst (average O(1)) |
| deleteMin | O(log N) |
| buildHeap | **O(N)** |
| search / find arbitrary element | O(N) |
| heapsort | O(N log N) |

### Operations (draw the array and the tree!)
- **insert(x):** put x in the first free leaf position (end of array), **percolate up**: swap with the parent while x < parent.
- **deleteMin:** remove root, move the **last element** to the root, **percolate down**: swap with the *smaller* child while that child is smaller.
- **buildHeap:** put all N elements in an array, call `percolateDown(i)` for `i = N/2` down to `1` (starting at the rightmost non-leaf). **O(N)** because the sum of node heights in a perfect tree is `N - (h+1) < N`.
- **Heapsort:** buildHeap (N) + N × deleteMin (N log N) = O(N log N) (see [[#10 Sorting]]).

### Checking an array: "can this be a priority queue? where does heap order fail?"
For `i = 2 .. N`: require `a[i] >= a[i/2]` (min-heap). Report every i that fails. Duplicates: some tasks say no duplicates are allowed - mention it.
- **Valid interval for a repaired element** at index i: strictly greater than its parent and strictly less than its smaller child, and not equal to any existing value (if duplicates forbidden). A leaf has no upper bound; the root no lower bound.

**Worked checks**
- Jan 2026 Opg 5: `11 17 28 23 68 49 29 25 56 97 106 118 48 65 76 69 27 68 62` -> index **13** (value 48) is smaller than its parent index 6 (49). (Also 68 occurs twice.)
- Lecture exam question (`14 17 16 28 22 65 29 31 30 26 23 89 64 ...`): fails at index **13** (64 < parent 65).
- Feb 2026 Opg 4: `11 17 28 23 68 49 29 22 56 97 106 118 60 65 76 69 27 67 54`: two errors: index **8** (22 < parent 23): must lie between its parent 23 and its smaller child 27 -> **24, 25 or 26**. Index **19** (54 < parent 56): leaf, so **any value > 56** not already used (57, 58, ...).
- [Exercises] p1 **heap set** Ex 2 `{0,17,21,23,44,32,65,38,56,46,69,33,77,67,56,39,61,60,62,50,71}`: every `a[i] >= a[i/2]` -> **yes, a valid min-heap** (complete tree, 20 nodes; duplicate 56 is allowed in this exercise).
- [Exercises] p2 heap set Ex 5 `{0,4,17,12,20,25,15,38,22,30,24,45,67,18,40,42,36,56}`: only index **10** fails (24 < parent a[5] = 25) -> **no, not a heap**. (Fix: swap 24 and 25 = percolate up.)
- Feb 2024 Opg 5 (`{0,9,23,106,10,36,38,98,84,12,14,50,55,35,68}`, no duplicates allowed): violating pairs (child < parent): `a[4]=10 < a[2]=23`, `a[6]=38 < a[3]=106`, `a[7]=98 < a[3]=106`, `a[10]=14 < a[5]=36`, `a[13]=35 < a[6]=38`, `a[14]=68 < a[7]=98`. There is no unique answer; give **one valid repair with the allowed interval for each changed element**:
  - 106 (index 3): must be in (9, 38) -> e.g. **13**.
  - 23 and 10 (indices 2, 4): the chain `9 < a[2] < a[4] < a[9]=12` leaves no integer room while 10 and 23 stay, so change both: `a[2]=10`, `a[4]=11` (the values 10 and 11 are the only integers strictly between 9 and 12).
  - leaves: 14 (index 10) must be **> 36** -> 37; 35 (index 13) must be **> 38** -> 39; 68 (index 14) must be **> 98** -> 99.
  - Repaired array `{0,9,10,13,11,36,38,98,84,12,37,50,55,39,99}` (checked: every `a[i] >= a[i/2]`, all values distinct).
  - Properties of the updated tree: **complete binary tree** (all levels full except the last, filled left to right), 14 nodes, height 3, not perfect (would need 15 nodes), not a full tree (node 98 has only one child, 99); heap-ordered (every node smaller than all descendants), but **not** a search tree.

**Worked operations** (min-heap, [Exercises] p1 heap set Ex 3: array `5 9 11 14 18 19 21 33 17 27`)
- insert(7): at index 11 (parent 5 holds 18) -> swap; parent index 2 holds 9 -> swap; parent 5 -> stop: `5 7 11 14 9 19 21 33 17 27 18`.
- insert(15): index 12, parent index 6 (19) -> swap; parent index 3 (11) stop: `5 7 11 14 9 15 21 33 17 27 18 19`.
- deleteMin: remove 5, move last (19) to the root and percolate down: 7 up, then 9 up, then 18 up: **`7 9 11 14 18 15 21 33 17 27 19`**.
- [Exercises] p2 Ex 4 (max-heaps): H1 = 32; 10,8; 1,9,7,6 -> insert(12): put 12 under 1, swap with 1, swap with 10 -> `32; 12,8; 10,9,7,6; 1`. H2 = 29; 10,8; 1,9,3,6 -> deleteMax: 6 to the root, swap with 10, then with 9 -> `10; 9,8; 1,6,3`.
- [Exercises] p1 Ex 1 max-heap H1 (42; 41,23; 3,9,17,6) after deleteMax: 6 moved to root, 41 up, then 9 up: `41; 9,23; 3,6,17,-`. Max-heap H2 (42; 33,37; 3,18,17,4) after insert(35): placed under 3 at index 8, swaps with 3 and 33 -> `42; 35,37; 33,18,17,4; 3`.

### changePriority(fromP, toP) - Exercise 13 (min-heap, step by step)
1. Linear search for the element with priority `fromP` -> index i (O(N); O(1) if you keep a value->index hash map).
2. Overwrite `a[i] = toP`.
3. If `toP < fromP`: **percolate up** from i (smaller priority moves toward the root); if `toP > fromP`: **percolate down** from i (swap with the smaller child while the child is smaller).
4. Total O(N) for the search + O(log N) for the repair (O(log N) with an index map). `toP != fromP` guarantees a change.

```cpp
class MinHeap {
    std::vector<int> a{0};                                    // a[0] unused
    void percolateDown(int hole) {
        int n = a.size() - 1, tmp = a[hole], child;
        for (; hole * 2 <= n; hole = child) {
            child = hole * 2;
            if (child != n && a[child + 1] < a[child]) child++;      // pick the smaller child
            if (a[child] < tmp) a[hole] = a[child]; else break;
        }
        a[hole] = tmp;
    }
    void percolateUp(int hole) {
        int x = a[hole];
        for (; hole > 1 && x < a[hole / 2]; hole /= 2) a[hole] = a[hole / 2];
        a[hole] = x;
    }
public:
    MinHeap() {}
    explicit MinHeap(const std::vector<int>& v) {            // buildHeap, O(N)
        a.insert(a.end(), v.begin(), v.end());
        for (int i = (a.size() - 1) / 2; i > 0; --i) percolateDown(i);
    }
    bool empty() const { return a.size() == 1; }
    int findMin() const { return a[1]; }
    void insert(int x) { a.push_back(x); percolateUp(a.size() - 1); }
    int deleteMin() {
        int mn = a[1]; a[1] = a.back(); a.pop_back();
        if (a.size() > 1) percolateDown(1);
        return mn;
    }
    bool changePriority(int fromP, int toP) {
        for (size_t i = 1; i < a.size(); i++)
            if (a[i] == fromP) { a[i] = toP; if (toP < fromP) percolateUp(i); else percolateDown(i); return true; }
        return false;
    }
};

// heap-order check on an array with unused index 0 (min-heap): returns all failing indices
std::vector<int> heapViolations(const std::vector<int>& a) {
    std::vector<int> bad;
    for (size_t i = 2; i < a.size(); i++) if (a[i] < a[i / 2]) bad.push_back(i);
    return bad;
}
```

## 10 Sorting

> [!tip] Keywords
> **EN:** sorting, inversion, bubble sort, insertion sort, selection sort, shellsort, heapsort, mergesort, quicksort, pivot, partition, median of three, cutoff, bucket sort, counting sort, stable, lower bound
> **DA:** sortering, inversion, boblesortering, indsættelsessortering, udvælgelsessortering, flettesortering, pivot, partitionering, bucket sort, stabil, nedre grænse

**Inversion** = pair `(i,j)` with `i < j` but `a[i] > a[j]`. Sorting = reducing inversions to 0. List `34 8 64 51 32 21` has 9 inversions. Average inversions in a random list of N distinct numbers = **N(N-1)/4** -> a sort that removes only **one inversion per operation (adjacent swaps)** is Ω(N²). Faster sorts remove many per operation (a QuickSort partition swap removes thousands).

| Algorithm | Best | Average | Worst | Stable | Extra space |
|---|---|---|---|---|---|
| Bubble (with `swapped` flag) | **O(N)** (sorted) | N² | N² | yes | O(1) |
| Insertion | **O(N)** (almost sorted) | N² | N² | yes | O(1) |
| Selection | N² | N² | N² | no | O(1) |
| Shellsort | ~N^1.25 (simulation, unproven) | measured ≈ N^1.58 (N=1024) | N² | no | O(1) |
| Heapsort | N log N | N log N (≈2N log N compares) | N log N | no | O(1) |
| Mergesort | N log N | N log N | N log N | yes | O(N) |
| Quicksort | N log N | N log N | **N²** (bad pivots) | no | O(log N) |
| Bucket / counting | O(N+M) | O(N+M) | O(N+M) | yes | O(M) |

- **Lower bound:** any comparison-only sort needs Ω(N log N) (decision tree with N! leaves has height ≥ log N! ≈ N log N). Bucket/counting beat it by not comparing (needs integers in a known range 0..M).
- 100 000 numbers: O(N²) ≈ 59 s vs O(N log N) < 0.6 s (Weiss). For < ~100 000 small objects in memory it hardly matters.
- **Choosing:** almost sorted / few inversions -> insertion or bubble (≈ O(N)); large random in memory -> quicksort; guaranteed N log N or stable (Java library) -> mergesort; limited memory -> heapsort; small known integer range -> counting.
- **MergeSort:** divide until size 1, **merge** sorted halves in linear time; `T(N)=2T(N/2)+N`; needs a temp array (2N space); always N log N; Java library uses it, C++ `std::sort` is introsort (quicksort based).
- **QuickSort:** choose pivot = **median of first, middle, last** (placed at `right-1`), partition with two pointers `i` (up) and `j` (down) swapping elements on the wrong side, put pivot in its final place, recurse on both sides; **cutoff** (Weiss 10; the slide says "e.g. 20 elements") -> insertion sort. Worst case `T(N)=T(N-1)+cN` = Θ(N²); average O(N log N) (derivation in [[#6 Recurrences]]). C++ `std::sort` is quicksort based (slides).
- **Shellsort:** h-sort with a shrinking gap sequence (`N/2, N/4, ..., 1`; or 5,3,1 in the lecture example) using insertion sort on every h-th element. Unstable; fast on nearly sorted data. Example (gap 5): `81 94 11 96 12 35 17 95 28 58 41 75 15` -> `35 17 11 28 12 41 75 15 96 58 81 94 95` -> gap 3 -> `28 12 11 35 15 41 58 17 94 75 81 96 95` -> gap 1 -> sorted. Experiment N=1024: Shellsort ≈ 58 893 compares (≈N^1.58) vs bubble 261 563.

```cpp
void bubbleSort(std::vector<int>& a) {
    for (size_t i = 0; i + 1 < a.size(); i++) {
        bool swapped = false;
        for (size_t j = 0; j + 1 < a.size() - i; j++)
            if (a[j] > a[j + 1]) { std::swap(a[j], a[j + 1]); swapped = true; }
        if (!swapped) return;                                  // already sorted -> best case O(N)
    }
}
void insertionSort(std::vector<int>& a, int left, int right) {   // sorts a[left..right]
    for (int i = left + 1; i <= right; i++) {
        int tmp = a[i], j = i;
        for (; j > left && tmp < a[j - 1]; j--) a[j] = a[j - 1];
        a[j] = tmp;
    }
}
void selectionSort(std::vector<int>& a) {
    for (size_t i = 0; i + 1 < a.size(); i++) {
        size_t m = i;
        for (size_t j = i + 1; j < a.size(); j++) if (a[j] < a[m]) m = j;
        std::swap(a[i], a[m]);
    }
}
void shellSort(std::vector<int>& a) {
    for (int gap = a.size() / 2; gap > 0; gap /= 2)
        for (int i = gap; i < (int)a.size(); i++) {
            int tmp = a[i], j = i;
            for (; j >= gap && tmp < a[j - gap]; j -= gap) a[j] = a[j - gap];
            a[j] = tmp;
        }
}
void mergeSort(std::vector<int>& a, std::vector<int>& tmp, int l, int r) {
    if (l >= r) return;
    int c = (l + r) / 2;
    mergeSort(a, tmp, l, c); mergeSort(a, tmp, c + 1, r);
    int i = l, j = c + 1, k = l;
    while (i <= c && j <= r) tmp[k++] = (a[j] < a[i]) ? a[j++] : a[i++];   // ties take left -> stable
    while (i <= c) tmp[k++] = a[i++];
    while (j <= r) tmp[k++] = a[j++];
    for (k = l; k <= r; k++) a[k] = tmp[k];
}
void mergeSort(std::vector<int>& a) { std::vector<int> tmp(a.size()); mergeSort(a, tmp, 0, (int)a.size() - 1); }

const int CUTOFF = 10;
int median3(std::vector<int>& a, int l, int r) {
    int c = (l + r) / 2;
    if (a[c] < a[l]) std::swap(a[l], a[c]);
    if (a[r] < a[l]) std::swap(a[l], a[r]);
    if (a[r] < a[c]) std::swap(a[c], a[r]);
    std::swap(a[c], a[r - 1]);                  // hide pivot at r-1
    return a[r - 1];
}
void quickSort(std::vector<int>& a, int l, int r) {
    if (l + CUTOFF <= r) {
        int pivot = median3(a, l, r);
        int i = l, j = r - 1;
        for (;;) {
            while (a[++i] < pivot) {}
            while (pivot < a[--j]) {}
            if (i < j) std::swap(a[i], a[j]); else break;
        }
        std::swap(a[i], a[r - 1]);              // pivot to its final place
        quickSort(a, l, i - 1); quickSort(a, i + 1, r);
    } else insertionSort(a, l, r);
}
void quickSort(std::vector<int>& a) { if (!a.empty()) quickSort(a, 0, (int)a.size() - 1); }

void percDown(std::vector<int>& a, int i, int n) {              // max-heap, 0-based
    int tmp = a[i], child;
    for (; 2 * i + 1 < n; i = child) {
        child = 2 * i + 1;
        if (child != n - 1 && a[child] < a[child + 1]) child++;
        if (tmp < a[child]) a[i] = a[child]; else break;
    }
    a[i] = tmp;
}
void heapSort(std::vector<int>& a) {
    int n = a.size();
    for (int i = n / 2 - 1; i >= 0; --i) percDown(a, i, n);   // buildHeap O(N)
    for (int j = n - 1; j > 0; --j) { std::swap(a[0], a[j]); percDown(a, 0, j); }   // N x deleteMax
}

// counting / bucket sort: integers in [0, M], O(N + M)
std::vector<int> countingSort(const std::vector<int>& a, int M) {
    std::vector<int> cnt(M + 1, 0), out;
    for (int x : a) cnt[x]++;
    for (int v = 0; v <= M; v++) out.insert(out.end(), cnt[v], v);
    return out;
}
// Feb 2024 Opg 4: exactly 100 numbers in 1..200, print ascending, O(N), no library sort
void minSortering(const std::vector<int>& arr) {
    int cnt[201] = {0};
    for (int x : arr) cnt[x]++;
    for (int v = 1; v <= 200; v++) for (int k = 0; k < cnt[v]; k++) std::cout << v << ' ';
}
```

## 11 Trees

> [!tip] Keywords
> **EN:** tree, binary tree, binary search tree (BST), root, leaf, depth, height, complete, perfect, balanced, AVL tree, rotation, splay tree, B-tree, traversal, pre-order, in-order, post-order, level order, internal path length
> **DA:** træ, binært træ, binært søgetræ, rod, blad, dybde, højde, komplet, perfekt, balanceret, AVL-træ, rotation, B-træ, gennemløb, internal path length

### 11.1 Terminology
- **Root** (*rod*): top node. **Leaf** (*blad*): no children. **Parent / child / sibling / grandparent**.
- **Depth** of a node = edges from root (root 0). **Height** of a node = longest path down to a leaf (leaf 0; empty tree -1). Height of the tree = height of the root.
- **Internal path length (IPL)** (Weiss) = sum of the depths of **all** nodes (leaves included; "without leaves" = only internal nodes). Example: root 0, two children 1 each, four grandchildren 2 each, three more at depth 3: `2·1 + 4·2 + 3·3 = 19`.
- **Types**
  - *Full/proper*: every node has 0 or 2 children.
  - **Complete** (*komplet*): all levels full except possibly the last, which is filled **left to right** (heaps).
  - **Perfect** (*perfekt*): all leaves at the same depth, `N = 2^(h+1) - 1`.
  - **Balanced / AVL**: for every node the heights of the subtrees differ by ≤ 1.
- **Min height** for N nodes = `floor(log2 N)` (27 nodes -> 4; 12 nodes -> 3; 18 nodes -> 4). Quick way: find the smallest h with `2^(h+1) - 1 >= N` (27 nodes: 2^5 - 1 = 31 >= 27 -> h = 4).
- **Binary search tree (BST):** all keys in the left subtree < node < all keys in the right subtree (no duplicates). Operations O(depth): O(log N) average, **O(N) worst** (sorted insertions give a "linked list").
- **n-ary tree** (files, XML, syntax trees, game trees): node = `element, firstChild, nextSibling`.
- **Expression/syntax trees** are used in compilers (post-order evaluates an expression).

Herunder ses et binært søgetræ
![[Pasted image 20261229131948.png|554]]

### 11.2 Traversals
| Order | Visit | Use |
|---|---|---|
| **Pre-order** | node, left, right | copy tree, print directory structure |
| **In-order** | left, node, right | **sorted output for a BST** |
| **Post-order** | left, right, node | delete tree, compute heights, evaluate expression |
| **Level order** | level by level, left to right | uses a **queue** (FIFO): enqueue root; repeatedly dequeue, visit, enqueue children |

Example BST [Exercises] Ex 4 (page 11): `50; 48 70; 30 | 65 90; 20 32 | 67 | 98; 15 25 31 35 | 66 69 | 94 99`
- in-order: 15 20 25 30 31 32 35 48 50 65 66 67 69 70 90 94 98 99
- level order: 50 48 70 30 65 90 20 32 67 98 15 25 31 35 66 69 94 99
- IPL = `0 + 2·1 + 3·2 + 4·3 + 8·4 = 52`; 18 nodes, height 4, a BST but **not balanced** (node 48: left subtree rooted at 30 has height 2, right subtree is empty = -1, difference 3), not complete. Data structure for level order: a **queue** (FIFO) - enqueue the root, repeatedly dequeue a node, visit it and enqueue its children, so nodes leave in level order.

```mermaid
graph TD
  50 --> 48
  50 --> 70
  48 --> 30
  70 --> 65
  70 --> 90
  30 --> 20
  30 --> 32
  65 --> 67
  90 --> 98
```
(Shortened: lowest level not drawn.)

### 11.3 "Describe this tree" checklist (Jan 2026 Opg 6, Feb 2026 Opg 6)
Answer all of: is it a **BST** (check the order), **binary** (≤ 2 children), **complete? perfect? balanced (AVL)?** (compare subtree heights node by node), **number of nodes, leaves, height**, **IPL with / without leaves**, the requested traversal.

**Jan 2026 Opg 6** ([Exams] p5): root 60; 41 (16 -> right 25; 53 -> 46 -> left 42; 55); 74 (left only 65 -> 63 (62,64), 70).
- 14 nodes, 6 leaves (25, 42, 55, 62, 64, 70), height 4. BST ✔, binary ✔, **not complete, not perfect, not balanced** (node 74: left subtree rooted at 65 has height 2, right subtree is empty = -1, difference 3).
- IPL with leaves = `0 + 2·1 + 3·2 + 5·3 + 3·4 = 35`; leaves' depths sum 3+4+3+4+4+3 = 21; **IPL without leaves = 14**.
- Post-order: **25, 16, 42, 46, 55, 53, 41, 62, 64, 63, 70, 65, 74, 60**.

**Feb 2026 Opg 6** ([Exams] p10): root 40; 20 (10 (5 (1,8), 15), 30 (25, 35 (33))); 60 (50 (45,55), 70 (65,75)).
- 18 nodes, height 4 = `floor(log2 18)` -> **optimal (minimal) height**. BST ✔, **balanced (AVL) ✔** (every node's subtree heights differ ≤ 1), **not complete** (last level is not filled left to right), not perfect.
- IPL with leaves = `0 + 2·1 + 4·2 + 8·3 + 3·4 = 46`.
- Pre-order: **40, 20, 10, 5, 1, 8, 15, 30, 25, 35, 33, 60, 50, 45, 55, 70, 65, 75**.

```mermaid
graph TD
  40 --> 20
  40 --> 60
  20 --> 10
  20 --> 30
  10 --> 5
  10 --> 15
  5 --> 1
  5 --> 8
  30 --> 25
  30 --> 35
  35 --> 33
  60 --> 50
  60 --> 70
  50 --> 45
  50 --> 55
  70 --> 65
  70 --> 75
```

### 11.4 BST code
```cpp
struct BinaryNode {
    int element; BinaryNode *left, *right;
    BinaryNode(int e, BinaryNode* l = nullptr, BinaryNode* r = nullptr) : element(e), left(l), right(r) {}
};

BinaryNode* insert(int x, BinaryNode* t) {
    if (!t) return new BinaryNode(x);
    if (x < t->element) t->left = insert(x, t->left);
    else if (x > t->element) t->right = insert(x, t->right);       // duplicates ignored
    return t;
}
bool contains(int x, const BinaryNode* t) {
    if (!t) return false;
    if (x < t->element) return contains(x, t->left);
    if (x > t->element) return contains(x, t->right);
    return true;
}
BinaryNode* findMin(BinaryNode* t) { if (!t) return nullptr; while (t->left) t = t->left; return t; }
BinaryNode* findMax(BinaryNode* t) { if (!t) return nullptr; while (t->right) t = t->right; return t; }
BinaryNode* remove(int x, BinaryNode* t) {                       // 0, 1 or 2 children
    if (!t) return t;
    if (x < t->element) t->left = remove(x, t->left);
    else if (x > t->element) t->right = remove(x, t->right);
    else if (t->left && t->right) {                               // two children: copy min of right subtree, delete it there
        t->element = findMin(t->right)->element;
        t->right = remove(t->element, t->right);
    } else {                                                      // leaf or one child
        BinaryNode* old = t; t = t->left ? t->left : t->right; delete old;
    }
    return t;
}

// traversals
void preOrder(const BinaryNode* t, std::vector<int>& out)  { if (!t) return; out.push_back(t->element); preOrder(t->left, out); preOrder(t->right, out); }
void inOrder(const BinaryNode* t, std::vector<int>& out)   { if (!t) return; inOrder(t->left, out); out.push_back(t->element); inOrder(t->right, out); }
void postOrder(const BinaryNode* t, std::vector<int>& out) { if (!t) return; postOrder(t->left, out); postOrder(t->right, out); out.push_back(t->element); }
std::vector<int> levelOrder(const BinaryNode* root) {
    std::vector<int> out; std::queue<const BinaryNode*> q;
    if (root) q.push(root);
    while (!q.empty()) {
        const BinaryNode* n = q.front(); q.pop(); out.push_back(n->element);
        if (n->left) q.push(n->left);
        if (n->right) q.push(n->right);
    }
    return out;
}

// measures
int height(const BinaryNode* t) { return !t ? -1 : 1 + std::max(height(t->left), height(t->right)); }
int countNodes(const BinaryNode* t) { return !t ? 0 : 1 + countNodes(t->left) + countNodes(t->right); }
int countLeaves(const BinaryNode* t) { if (!t) return 0; if (!t->left && !t->right) return 1; return countLeaves(t->left) + countLeaves(t->right); }
int internalPathLength(const BinaryNode* t, int depth = 0) {      // all nodes counted (Weiss)
    return !t ? 0 : depth + internalPathLength(t->left, depth + 1) + internalPathLength(t->right, depth + 1);
}
bool isBalanced(const BinaryNode* t) {                             // AVL condition at every node
    if (!t) return true;
    return std::abs(height(t->left) - height(t->right)) <= 1 && isBalanced(t->left) && isBalanced(t->right);
}
// Exercise 24: is the tree of minimal height? minimal height for N nodes = floor(log2 N)
bool minimalHeight(const BinaryNode* root) {
    int n = countNodes(root);
    if (n == 0) return true;
    int minH = 0; while ((2 << minH) <= n) minH++;               // largest h with 2^h <= n  (2<<h == 2^(h+1))
    return height(root) == minH;
}
```

### 11.5 AVL tree (Adelson-Velskii and Landis)
- **Balance condition:** for every node |height(left) - height(right)| ≤ 1 -> **max depth O(log N)** (worst case guarantee, unlike plain BST where only the *average* is O(log N)). Max height ≈ 1.44 log N (Weiss, not in the slides). Smallest AVL tree of height h: `S(h) = S(h-1) + S(h-2) + 1` (Fibonacci-like); the largest is the perfect tree.
- After insert/delete, walk back up; at the first unbalanced node **α** use a **rotation** (O(1)):

| Case | Where the insert went | Fix |
|---|---|---|
| 1 left-left | left subtree of left child of α | **single** right rotation |
| 4 right-right | right subtree of right child of α | **single** left rotation |
| 2 left-right | right subtree of left child of α | **double** (left rotation on child, then right rotation on α) |
| 3 right-left | left subtree of right child of α | **double** (right rotation on child, then left rotation on α) |

```mermaid
graph TD
  subgraph B["before (left-left case)"]
    k2 --> k1
    k2 --> Z
    k1 --> X
    k1 --> Y
  end
  subgraph A["after single rotation"]
    k1b["k1"] --> Xb["X"]
    k1b --> k2b["k2"]
    k2b --> Yb["Y"]
    k2b --> Zb["Z"]
  end
```

```cpp
struct AvlNode {
    int element; AvlNode *left, *right; int height;
    AvlNode(int e, AvlNode* l = nullptr, AvlNode* r = nullptr) : element(e), left(l), right(r), height(0) {}
};
int h(const AvlNode* t) { return t ? t->height : -1; }
void upd(AvlNode* t) { t->height = std::max(h(t->left), h(t->right)) + 1; }
AvlNode* rotateWithLeftChild(AvlNode* k2) {        // case 1
    AvlNode* k1 = k2->left; k2->left = k1->right; k1->right = k2; upd(k2); upd(k1); return k1;
}
AvlNode* rotateWithRightChild(AvlNode* k1) {       // case 4
    AvlNode* k2 = k1->right; k1->right = k2->left; k2->left = k1; upd(k1); upd(k2); return k2;
}
AvlNode* doubleWithLeftChild(AvlNode* k3)  { k3->left = rotateWithRightChild(k3->left); return rotateWithLeftChild(k3); }    // case 2
AvlNode* doubleWithRightChild(AvlNode* k1) { k1->right = rotateWithLeftChild(k1->right); return rotateWithRightChild(k1); }  // case 3
AvlNode* balance(AvlNode* t) {
    if (!t) return t;
    if (h(t->left) - h(t->right) > 1) {
        if (h(t->left->left) >= h(t->left->right)) t = rotateWithLeftChild(t); else t = doubleWithLeftChild(t);
    } else if (h(t->right) - h(t->left) > 1) {
        if (h(t->right->right) >= h(t->right->left)) t = rotateWithRightChild(t); else t = doubleWithRightChild(t);
    }
    upd(t);
    return t;
}
AvlNode* avlInsert(int x, AvlNode* t) {
    if (!t) return new AvlNode(x);
    if (x < t->element) t->left = avlInsert(x, t->left);
    else if (x > t->element) t->right = avlInsert(x, t->right);
    return balance(t);
}
```

### 11.6 Splay tree, B-tree
- **Splay tree:** after every access, move the accessed node to the root with rotations (**zig** = single, **zig-zig**, **zig-zag**); no height field; good when recently used nodes are asked again; amortised O(log N).
- **B-tree of order M** (e.g. M=5): for data on **disk** where each node = one disk block (120 disk accesses/second vs billions of instructions -> halve the accesses, halve the time). Internal nodes hold up to M-1 keys / M children (≥ ⌈M/2⌉ children); data in the **leaves** (L items per leaf, ≥ ⌈L/2⌉). **Insert** into a full leaf -> **split** (may propagate up, the root splitting makes the tree grow). **Delete** -> borrow from a neighbour or **merge**. Depth O(log_{M/2} N). See lecture figures (insert 57, 55, 40, delete 99) in allLectures.

### 11.7 Tree coding problems (class exams, [Exercises] p20-23)
**Pattern for any "count X in the tree":** write a helper that recurses on `left` and `right`, tests the condition at the current node, and adds the counts. Pass the parent if the condition depends on siblings.

```cpp
// --- Opgave 1: route from the root to a value, e.g. "45 -> 15 -> 10 -> 12"; "" if not found
bool routeRec(const BinaryNode* t, int value, std::vector<int>& path) {
    if (!t) return false;
    path.push_back(t->element);
    if (t->element == value) return true;
    if (routeRec(value < t->element ? t->left : t->right, value, path)) return true;
    path.pop_back(); return false;
}
std::string findRoute(const BinaryNode* root, int value) {     // public wrapper (output format not fixed by the task; this is one choice) (output format is not fixed by the task; this is one choice)
    std::vector<int> path;
    if (!routeRec(root, value, path)) return "";
    std::string s;
    for (size_t i = 0; i < path.size(); i++) s += (i ? " -> " : "") + std::to_string(path[i]);
    return s;
}

// --- helper from the exam: the only child of a node (null if 0 or 2 children)
BinaryNode* getOnlyChild(const BinaryNode* n) {
    if (!n) return nullptr;
    if (n->left && !n->right) return n->left;
    if (!n->left && n->right) return n->right;
    return nullptr;
}
bool isLeaf(const BinaryNode* n) { return n && !n->left && !n->right; }

// --- Opgave 3: "gren" (branch): X has ONE child, X has no sibling, X's child has no sibling,
//     X's child has ONE child which is a LEAF. Root cannot be X (it has no parent). Figure answer: 2 (nodes 3 and 48).
int countBranches(const BinaryNode* parent) {                  // call with the ROOT
    if (!parent) return 0;
    int cnt = 0;
    BinaryNode* x = getOnlyChild(parent);                      // X is the only child of its parent  <=>  X has no sibling
    if (x) {
        BinaryNode* c = getOnlyChild(x);                       // X has exactly one child c (c then has no sibling automatically)
        if (c && isLeaf(getOnlyChild(c))) cnt++;               // c has exactly one child, and it is a leaf
    }
    return cnt + countBranches(parent->left) + countBranches(parent->right);
}

// --- Opgave 2: "kvist" (twig): x has two children which are both leaves, x has no sibling.
//     The 4th node is x's parent p (so p must not be the root: "the root cannot be part of a twig").
//     strict = also require "x's parent has no sibling" (literal 3rd bullet). Figure answer: 3 with strict=false, 2 with strict=true.
int countTwigs(const BinaryNode* p, const BinaryNode* gp = nullptr, bool strict = false) {   // call countTwigs(root)
    if (!p) return 0;
    int cnt = 0;
    BinaryNode* x = getOnlyChild(p);                           // x = only child of p  ->  x has no sibling
    if (gp && x && x->left && x->right && isLeaf(x->left) && isLeaf(x->right))      // gp != null  ->  p is not the root
        if (!strict || getOnlyChild(gp) == p) cnt++;                                 // strict: p is the only child of gp
    return cnt + countTwigs(p->left, p, strict) + countTwigs(p->right, p, strict);
}
```
**Twig definition caveat (verified on the figure, [Exercises] p21):** the three twigs the exam names are `{8,6,2,7}`, `{11,13,12,14}`, `{45,48,46,50}`. In the first one the parent (8) **has a sibling (15)**, so the literal bullet "x's parent has no sibling" would give only **2**, but the stated answer is **3**. Hence the intended test is: x has two leaf children and x has no sibling (x is the only child of its parent), parent is not the root. State this interpretation in the answer (the `strict` flag shows the literal reading).
Supplementary questions ([Exercises] p21-23): twig tree (as I read the figure) has 24 nodes, height 5, IPL 79 (not balanced, not complete); branch tree: describe as BST, **not** balanced/AVL (long left chain 4-3-2-1 and long right path), not complete/perfect; give the node count N from the figure and **optimal height = floor(log2 N)** (e.g. 15 nodes -> 3), "how to express it mathematically" = `h_opt = floor(log2 N)`, i.e. the smallest h with `2^(h+1) - 1 >= N`.

## 12 Graphs

> [!tip] Keywords
> **EN:** graph, vertex, edge, directed, undirected, weighted, path, cycle, DAG, adjacency matrix, adjacency list, topological sort, shortest path, BFS, Dijkstra, Bellman-Ford, minimum spanning tree, Prim, Kruskal, disjoint sets, union-find, network flow, critical path
> **DA:** graf, knude, kant, rettet, vægtet, sti, cyklus, nabomatrix, naboliste, topologisk sortering, korteste vej, minimum udspændende træ, disjunkte mængder, netværksflow, kritisk vej

### 12.1 Basics
- **Vertex/node**, **edge** (directed edges = digraph), **weight/cost/length**, **path**, **acyclic**, **DAG** (directed acyclic graph), connected / strongly connected, **complete graph**.
- **Adjacency matrix**: V×V array, Θ(V²) space, good for **dense** graphs. **Adjacency list**: list of neighbours per vertex, O(E+V) space, good for **sparse** graphs (road maps, Manhattan streets are sparse).
```cpp
struct Edge { int to; int w; };
using Graph = std::vector<std::vector<Edge>>;     // adjacency list, vertices 0..V-1
```

### 12.2 Topological sort (*topologisk sortering*)
Ordering of a **DAG** so that for every edge `v -> w`, `v` comes before `w`. Cyclic graphs cannot be sorted (detect: fewer than V vertices output). Several answers may exist (e.g. `v1 v2 v5 v4 v3 v7 v6` and `v1 v2 v5 v4 v7 v3 v6`). Algorithm: compute **indegree** of every vertex; queue all with indegree 0; repeatedly dequeue v, output it, decrement indegree of its neighbours, enqueue those reaching 0. **O(E+V)**.
```cpp
std::vector<int> topSort(const Graph& g) {
    int n = g.size(); std::vector<int> indeg(n, 0), order; std::queue<int> q;
    for (int v = 0; v < n; v++) for (auto& e : g[v]) indeg[e.to]++;
    for (int v = 0; v < n; v++) if (indeg[v] == 0) q.push(v);
    while (!q.empty()) {
        int v = q.front(); q.pop(); order.push_back(v);
        for (auto& e : g[v]) if (--indeg[e.to] == 0) q.push(e.to);
    }
    if ((int)order.size() != n) order.clear();        // cycle -> no topological order
    return order;
}
```

### 12.3 Shortest paths (single source `s`; same cost for "all vertices" as for one target)
| Case | Algorithm | Time |
|---|---|---|
| Unweighted | **BFS** with a queue (levels: closest first) | O(E+V) |
| Weighted, no negative edges | **Dijkstra** (greedy) | O(E log V) with a priority queue |
| Negative edges | Bellman-Ford | O(E·V) |
| Weighted DAG | process in topological order | O(E+V) |

**Dijkstra** (Edsger Dijkstra; greedy: always pick the closest unknown vertex; **fails with negative edges**). Keep a table `v | known | dv | pv` (distance, previous vertex): all dv = ∞ except source 0; pick the unknown vertex with smallest dv, mark known, relax each neighbour w: `if dv + cost < dw then dw = dv+cost, pw = v`. List of "used edges" = (pv, v) for every v in the order they became known.

```cpp
const long long INF = LLONG_MAX / 4;
std::vector<long long> dijkstra(const Graph& g, int s, std::vector<int>& prev) {
    int n = g.size(); std::vector<long long> d(n, INF); prev.assign(n, -1);
    using P = std::pair<long long, int>; std::priority_queue<P, std::vector<P>, std::greater<P>> pq;
    d[s] = 0; pq.push({0, s});
    while (!pq.empty()) {
        auto [dv, v] = pq.top(); pq.pop();
        if (dv > d[v]) continue;                      // outdated entry
        for (auto& e : g[v]) if (d[v] + e.w < d[e.to]) { d[e.to] = d[v] + e.w; prev[e.to] = v; pq.push({d[e.to], e.to}); }
    }
    return d;
}
std::vector<int> unweighted(const Graph& g, int s) {   // BFS distances
    std::vector<int> dist(g.size(), -1); std::queue<int> q; dist[s] = 0; q.push(s);
    while (!q.empty()) { int v = q.front(); q.pop(); for (auto& e : g[v]) if (dist[e.to] < 0) { dist[e.to] = dist[v] + 1; q.push(e.to); } }
    return dist;
}
std::vector<long long> bellmanFord(int n, const std::vector<std::array<int,3>>& edges, int s) {  // {from,to,w}
    std::vector<long long> d(n, INF); d[s] = 0;
    for (int i = 0; i < n - 1; i++) for (auto& e : edges) if (d[e[0]] < INF && d[e[0]] + e[2] < d[e[1]]) d[e[1]] = d[e[0]] + e[2];
    return d;
}
```

**Worked: Feb 2024 Opg 7** ([Exams] p14-15; edges s->a 5, s->h 2, h->a 2, a->b 7, a->f 3, f->b 2, f->h 2, f->e 6, b->c 8, b->e 5, b->g 7, h->e 9, e->g 2, g->c 3, c->d 4). Corrected final table:

| v | known | dv | pv |
|---|---|---|---|
| s | | 0 | - |
| a | | **4** | **h** |
| b | | **9** | **f** |
| c | | **16** | **g** |
| d | | **20** | c |
| e | | 11 | h |
| f | | 7 | a |
| g | | 13 | e |
| h | | 2 | **s** |

(Order known: s, h, a, f, b, e, g, c, d.) The given table had a=5/s, b=12/a, c=20/b, h pv=a: wrong.
**MST of the undirected version (Kruskal):** edges in order: s-h 2, h-a 2, f-b 2, f-h 2, e-g 2, (a-f 3 rejected, cycle), g-c 3, c-d 4, (s-a 5 rejected), b-e 5 -> 8 edges, **total weight 22**.

**Worked: [Exercises] p13 Ex 8 (Seattle start, US cities)** (edge weights as read from the figure: Seattle-SF 1306, Seattle-Denver 2161, Seattle-Minneapolis 2661, SF-LA 629, SF-LasVegas 919, LA-LasVegas 435, LasVegas-Denver 1225, LasVegas-Dallas 1983, Denver-Minneapolis 1483, Denver-Dallas 1258, Minneapolis-Chicago 661, Minneapolis-Dallas 1532, Chicago-Boston 1613, Chicago-WashDC 1145, Boston-NY 338, Boston-WashDC 725, NY-WashDC 383, NY-Miami 2145, WashDC-Miami 1709, WashDC-Dallas 2113, Dallas-Miami 2161)
Order known / distance / used edge: SF 1306 (Seattle-San Francisco), LA 1935 (San Francisco-Los Angeles), Denver 2161 (Seattle-Denver), Las Vegas 2225 (San Francisco-Las Vegas), Minneapolis 2661 (Seattle-Minneapolis), Chicago 3322 (Minneapolis-Chicago), Dallas 3419 (Denver-Dallas), Wash DC 4467 (Chicago-Wash DC), New York 4850 (Wash DC-New York), Boston 4935 (Chicago-Boston), Miami 5580 (Dallas-Miami).

### 12.4 Minimum spanning tree (MST, *minimum udspændende træ*)
Undirected **connected** graph; connect all V vertices with V-1 edges of minimum total weight. Often several solutions (equal weights); **unique if all weights are distinct** (then Prim and Kruskal give the same tree, only the edge *order* differs).

- **Prim:** grow one tree from a start vertex: repeatedly add the cheapest edge that connects a tree vertex to a non-tree vertex. (Like Dijkstra.) O(E log V). Answer = list of edges **in the order added** (state the start vertex).
- **Kruskal:** sort all edges by weight; add the next cheapest edge if it joins two different components (**union-find**, reject if it makes a cycle). O(E log E). Answer = list of edges in the order accepted (note rejected ones).
- Always state the **algorithm** and the **total weight**; check you have **V-1** edges.

```cpp
struct DisjointSets {                                  // union by size + path compression
    std::vector<int> parent, sz;
    explicit DisjointSets(int n) : parent(n), sz(n, 1) { std::iota(parent.begin(), parent.end(), 0); }
    int find(int x) { return parent[x] == x ? x : parent[x] = find(parent[x]); }
    bool unite(int a, int b) {
        a = find(a); b = find(b); if (a == b) return false;
        if (sz[a] < sz[b]) std::swap(a, b);
        parent[b] = a; sz[a] += sz[b]; return true;
    }
};
// Kruskal: edges {w, u, v}; returns accepted edges in order
std::vector<std::array<int,3>> kruskal(int n, std::vector<std::array<int,3>> edges) {
    std::sort(edges.begin(), edges.end());
    DisjointSets ds(n); std::vector<std::array<int,3>> mst;
    for (auto& e : edges) if (ds.unite(e[1], e[2])) mst.push_back(e);
    return mst;
}
// Prim from vertex s on an undirected adjacency list; returns {u, v, w} in the order added
std::vector<std::array<int,3>> prim(const Graph& g, int s) {
    int n = g.size(); std::vector<bool> in(n, false); std::vector<std::array<int,3>> mst;
    using T = std::array<int,3>;                        // {w, to, from}
    std::priority_queue<T, std::vector<T>, std::greater<T>> pq;
    in[s] = true; for (auto& e : g[s]) pq.push({e.w, e.to, s});
    while (!pq.empty() && (int)mst.size() < n - 1) {
        auto [w, v, u] = pq.top(); pq.pop();
        if (in[v]) continue;
        in[v] = true; mst.push_back({u, v, w});
        for (auto& e : g[v]) if (!in[e.to]) pq.push({e.w, e.to, v});
    }
    return mst;
}
```
**Disjoint sets (union-find):** array `parent[]` (root points to itself); **find** follows parents (path compression), **union** links the root of the smaller tree under the larger; nearly O(1) amortised.

**Worked MSTs**
- **[Exercises] p10 Ex 1** (Prim from A): A-C 9, C-D 4, A-B 22, D-I 30, I-H 19, I-G 21, G-E 23, E-F 18 -> **146**. All weights distinct -> Kruskal gives the **same tree** (order differs: C-D 4, A-C 9, [A-D 12 rejected], E-F 18, H-I 19, G-I 21, A-B 22, E-G 23, [F-H 24 and G-H 25 rejected], D-I 30). Answer to "could Kruskal give a different answer?": **no** - all 18 weights are distinct, so the MST is unique; only the order of the edges differs.
- **[Exercises] p10 Ex 2** (Kruskal): g-h 1, c-i 2, f-g 2, a-b 4, c-f 4, (g-i rejected), c-d 7, (h-i rejected), a-h 8, (b-c rejected), d-e 9 -> **37**.
- **[Exercises] p12 Ex 5** (Prim from a; both the top and the right vertex are labelled "e" in the figure): a-b 1, b-c 4, c-f 2, f-e 3, c-d 6, e-g 10 (the 2nd "e" in the figure) -> **26**.
- **[Exercises] p17 Ex 19** (Prim from A): A-B 3, B-E 2, E-I 1, E-H 2, B-F 3, F-G 2, G-C 1, A-D 4, I-J 7 -> **25** (ties between equal weights can reorder).
- **Feb 2026 Opg 5** ([Exams] p9; Kruskal): a-c 1, b-g 2, a-d 2, (c-d rejected), e-i 2, b-d 3, h-f 4, j-i 5, (a-b rejected), a-e 8, g-h 8 -> 9 edges, **total 35** (the three weight-8 edges a-e, g-h, h-e: any two connecting the three components give 35).

### 12.5 Network flow (*netværksflow*)
Find the **maximum flow** from source to sink respecting edge capacities. **Ford-Fulkerson:** keep a **flow graph** and a **residual graph** (residual capacity = capacity - flow forward, plus flow as capacity backward); repeatedly find an **augmenting path** (source -> sink with positive residual capacity) and push the bottleneck amount; stop when no path exists. Choosing the path by BFS (Edmonds-Karp) gives O(V·E²); with integer capacities O(E·f). Add a cost per unit and the problem gets much harder (min-cost flow).

### 12.6 Critical path analysis (activity planning, [Exercises] p3-7)
Events 1..K are done **in sequence**; activities with the same event number run **in parallel**. Time of an event = **longest** duration in it; **project time = sum of event maxima**; critical activities = the longest in each event. **Slack** of an activity = event time - own duration. Example data `1;A;3 1;B;6 1;C;4 2;D;5 3;E;4 3;F;1 4;G;2 4;H;7 4;I;1 5;J;4`: 10 activities, average 3.7, critical path **B, D, E, H, J = 26 days**, largest slack **I (6)**, total slack **19**.

```cpp
class Aktivitet {
    int event; std::string task; int duration;
public:
    Aktivitet(int e, const std::string& t, int d) : event(e), task(t), duration(d) {}
    int getEvent() const { return event; }
    const std::string& getTask() const { return task; }
    int getDuration() const { return duration; }
};
// reads "event;task;duration" lines into vector tabel
std::vector<Aktivitet> readActivities(const std::string& file) {
    std::vector<Aktivitet> tabel; std::ifstream in(file); std::string line;
    while (std::getline(in, line)) {
        if (line.empty()) continue;
        std::stringstream ss(line); std::string e, t, d;
        std::getline(ss, e, ';'); std::getline(ss, t, ';'); std::getline(ss, d, ';');
        tabel.emplace_back(std::stoi(e), t, std::stoi(d));
    }
    return tabel;
}
void analyse(const std::vector<Aktivitet>& tabel) {
    int events = 0; double sum = 0;
    for (auto& a : tabel) { events = std::max(events, a.getEvent()); sum += a.getDuration(); }
    std::cout << "Activities: " << tabel.size() << ", average duration: " << sum / tabel.size() << "\n";
    std::vector<int> best(events + 1, 0); std::vector<std::string> crit(events + 1);
    for (auto& a : tabel)                                              // longest activity per event (events are 1..K, no gaps)
        if (a.getDuration() > best[a.getEvent()]) { best[a.getEvent()] = a.getDuration(); crit[a.getEvent()] = a.getTask(); }
    int total = 0; std::string path;
    for (int e = 1; e <= events; e++) { total += best[e]; path += (e > 1 ? ", " : "") + crit[e]; }
    std::cout << "Critical path: " << total << " days (" << path << ")\n";
    int maxSlack = -1, totalSlack = 0; std::string maxTask;
    for (auto& a : tabel) {
        int slack = best[a.getEvent()] - a.getDuration(); totalSlack += slack;
        if (slack > maxSlack) { maxSlack = slack; maxTask = a.getTask(); }
    }
    std::cout << "Largest slack: " << maxTask << " (" << maxSlack << "), total slack: " << totalSlack << "\n";
}
```
Epilogue: this is a special case of the **longest path in a DAG** (topological order); general graph version = AOV/AOE critical path.

## 13 Algorithm Design Techniques

> [!tip] Keywords
> **EN:** greedy algorithm, divide and conquer, dynamic programming, memoization, Huffman, backtracking, randomised algorithm
> **DA:** grådig algoritme, del og hersk, dynamisk programmering, memoisering, Huffman-kodning

- **Greedy** (*grådig*): solve in stages, always take what looks best now, never reconsider. Examples in the slides: **Dijkstra** (the slides call it a greedy algorithm: "always picks the closest node"), **Prim, Kruskal**. Further textbook examples (Weiss ch. 10, *not in the slides*): Huffman codes (merge the two smallest trees repeatedly, O(N log N)), job scheduling (shortest job first minimises average completion time), approximate bin packing. Works when a local optimum leads to the global optimum.
- **Divide and conquer** (*del og hersk*): split into subproblems, solve recursively, combine. Binary search, mergesort, quicksort, quickselect. Analyse with recurrences / master theorem ([[#6 Recurrences]]). Rule: subproblems must be independent (else exponential - see Fibonacci).
- **Dynamic programming** (*dynamisk programmering*; named in the course aims, the slides only warn against recomputing, e.g. recursive Fibonacci): when subproblems **overlap**, solve each once and store the result (table / memo); O(N) instead of O(2^N) for Fibonacci. Bottom-up table or top-down memoisation.
- **Randomised:** random pivot, hashing (power of two choices), cuckoo hashing.
- Exhaustive search "check all combinations" = O(2^N) / O(N!) - typical first attempt, then optimise.

```cpp
// DP: Fibonacci bottom-up, O(N) time, O(1) space
long long fibDP(int n) { long long a = 0, b = 1; for (int i = 0; i < n; i++) { long long c = a + b; a = b; b = c; } return a; }

// DP: fewest coins for amount A (unbounded coins), O(A * #coins)
int minCoins(const std::vector<int>& coins, int A) {
    std::vector<int> dp(A + 1, INT_MAX); dp[0] = 0;
    for (int a = 1; a <= A; a++) for (int c : coins) if (c <= a && dp[a - c] != INT_MAX) dp[a] = std::min(dp[a], dp[a - c] + 1);
    return dp[A] == INT_MAX ? -1 : dp[A];
}
// DP: longest common subsequence, O(N*M)
int lcs(const std::string& x, const std::string& y) {
    std::vector<std::vector<int>> d(x.size() + 1, std::vector<int>(y.size() + 1, 0));
    for (size_t i = 1; i <= x.size(); i++) for (size_t j = 1; j <= y.size(); j++)
        d[i][j] = x[i-1] == y[j-1] ? d[i-1][j-1] + 1 : std::max(d[i-1][j], d[i][j-1]);
    return d[x.size()][y.size()];
}
// DP: 0/1 knapsack, O(N * W)
int knapsack(const std::vector<int>& wt, const std::vector<int>& val, int W) {
    std::vector<int> best(W + 1, 0);
    for (size_t i = 0; i < wt.size(); i++) for (int w = W; w >= wt[i]; w--) best[w] = std::max(best[w], best[w - wt[i]] + val[i]);
    return best[W];
}
```

## 14 Array and String Problem Patterns

> [!tip] Keywords
> **EN:** two pointers, two-sum, three-sum, counting array, majority element, palindrome, mountain, anagram, word frequency, lookup table, precomputation, Collatz, Pythagorean triplet
> **DA:** to pegepinde, optælling, flertal, palindrom, bjerg, anagram, ordhyppighed, opslagstabel, forberegning

**How to answer an algorithm-design task:** (1) state the idea in one sentence, (2) code it (simple and correct first), (3) give Big-Oh with a loop-by-loop reason, (4) discuss an improvement (sort first, counting array, hash map, precompute, early exit). Typical improvement ladder: `O(N³) -> O(N²)` (don't repeat permutations / sort + two pointers), `O(N²) -> O(N)` (two pointers on sorted data, counting array, hash set), `O(N log N) -> O(N)` (counting sort).

### 14.1 Two numbers with sum X in a sorted array (Feb 2024 Opg 1)
```cpp
bool twoSumQuadratic(const int arr[], int l, int X) {          // O(N^2): all pairs i < j
    for (int i = 0; i < l; i++) for (int j = i + 1; j < l; j++) if (arr[i] + arr[j] == X) return true;
    return false;
}
bool twoSumLinear(const int arr[], int l, int X) {             // O(N): sorted -> two pointers, each element read once
    int lo = 0, hi = l - 1;
    while (lo < hi) {
        int s = arr[lo] + arr[hi];
        if (s == X) return true;
        if (s < X) lo++; else hi--;
    }
    return false;
}
```

### 14.2 Three numbers whose sum is closest to a power of 2 (Portfolio Opg 4)
Brute force (portfolio): all triples, O(N³) (+ O(log M) per sum for the nearest power -> O(N³ log M)). Better: avoid permutations (`i<j<k`, factor 6, still O(N³)); **sort** and for each power of two P run the classic **3-sum-closest** with two pointers: O(N²) per power, O(N² log M) total, where powers up to the sum of the 3 largest.
```cpp
// nearest power of two to s (ties -> smaller), O(1) with bit tricks
long long nearestPow2(long long s) {
    long long p = 1; while (p * 2 <= s) p *= 2;                 // largest power <= s (log s steps; fine)
    return (s - p <= 2 * p - s) ? p : 2 * p;
}
std::vector<int> nearest2potent(std::vector<int> a) {           // returns {x, y, z, power}
    std::sort(a.begin(), a.end());
    int n = a.size(); long long bestDiff = LLONG_MAX; std::vector<int> best(4, 0);
    long long maxSum = (long long)a[n-1] + a[n-2] + a[n-3];
    for (long long P = 1; P / 2 <= maxSum; P *= 2)              // every power of two that can matter
        for (int i = 0; i + 2 < n; i++) {
            int lo = i + 1, hi = n - 1;
            while (lo < hi) {
                long long s = (long long)a[i] + a[lo] + a[hi];
                long long d = std::llabs(s - P);
                if (d < bestDiff) { bestDiff = d; best = {a[i], a[lo], a[hi], (int)P}; }
                if (s < P) lo++; else hi--;
            }
        }
    return best;                                                 // {23,56,22,11,65,89,3,44,87,910,45,35,98} -> 3, 35, 89 and 128
}
```
(Each number may be used once: i < lo < hi guarantees three distinct positions. Never use `std::pow` for integer powers - floating-point rounding; use shifts or multiplication.)

### 14.3 Mountains (Feb 2026 Opg 3)
Definition (from the examples): ≥ 2 rising numbers then ≥ 2 falling numbers - i.e. a **strict peak** with **≥ 1 rising step before it and ≥ 2 falling steps after it** (`{12,17,14,11}`: 12<17 then 17>14>11). Mountains may share elements. Idea: for every index i that is a local peak, walk left while strictly increasing and right while strictly decreasing. O(N) (each element is walked over a constant number of times because runs between peaks do not overlap).
```cpp
// returns the length of the mountain whose peak is at i, or 0 if none
int mountainAt(const std::vector<int>& a, int i) {
    int n = a.size();
    if (i <= 0 || i >= n - 1 || !(a[i-1] < a[i] && a[i] > a[i+1])) return 0;
    int l = i, r = i;
    while (l > 0 && a[l-1] < a[l]) l--;                         // rising part
    while (r < n - 1 && a[r] > a[r+1]) r++;                      // falling part
    return (r - i >= 2) ? r - l + 1 : 0;                         // need at least 2 falling steps
}
bool hasMountain(const std::vector<int>& a)    { for (int i = 0; i < (int)a.size(); i++) if (mountainAt(a, i)) return true; return false; }
int  countMountains(const std::vector<int>& a) { int c = 0; for (int i = 0; i < (int)a.size(); i++) if (mountainAt(a, i)) c++; return c; }
int  longestMountain(const std::vector<int>& a){ int m = 0; for (int i = 0; i < (int)a.size(); i++) m = std::max(m, mountainAt(a, i)); return m; }
```
Checks: example 1 -> none; example 2 `{6,4,11,17,19,9,5,2,99,...}` -> 1 mountain of length 7; example 3 -> 2 mountains, longest 5; `{17,29,12,6,7,12,10,8,25,...}` -> `{17,29,12,6}` and `{6,7,12,10,8}`. (The walk is O(length) per peak and the runs of different peaks overlap by at most one element, so the total is O(N).)

### 14.4 Count palindromes in a text (Jan 2026 Opg 3)
Rules: palindrome = word read the same forwards and backwards, length ≥ 3, **case-sensitive** ("Otto" is not one); legal characters: letters a-z A-Z and `. , ; ! ?` (plus the space as separator); any other character -> **return -1**. Only `at()` / index access to single characters is allowed for full points.
```cpp
int antalPalindromer(const std::string& tekst) {
    auto isLetter = [](char c) { return (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z'); };
    auto isSep    = [](char c) { return c == ' ' || c == '.' || c == ',' || c == ';' || c == '!' || c == '?'; };
    int n = tekst.size();
    for (int i = 0; i < n; i++) if (!isLetter(tekst.at(i)) && !isSep(tekst.at(i))) return -1;   // illegal char first
    int count = 0, i = 0;
    while (i < n) {
        if (isSep(tekst.at(i))) { i++; continue; }
        int start = i;
        while (i < n && isLetter(tekst.at(i))) i++;              // word = tekst[start .. i-1]
        int len = i - start;
        if (len >= 3) {
            bool pal = true;
            for (int a = start, b = i - 1; a < b; a++, b--) if (tekst.at(a) != tekst.at(b)) { pal = false; break; }
            if (pal) count++;
        }
    }
    return count;
}
```
Examples: "Min hat, den har tre buler. Tre buler har min hat!" -> 0; "Anna betalte sine regninger" -> 1 (*regninger*; "Anna" has A != a); "Olfert+ roede en tur i sin kajak" -> -1. **Complexity O(N)** (one pass to validate, one pass over the words; each character compared at most once).

### 14.5 Majority vote - more than 50 % (Portfolio Opg 11, class Opg 2)
| Approach | Time | Space |
|---|---|---|
| Counting array `count[candidate]` (candidates numbered 1..K) | O(N + K) | O(K) |
| Sort, then if a majority exists it is `a[N/2]`; count it | O(N log N) | O(1) |
| Boyer-Moore voting + verification pass | **O(N)** | O(1) |
```cpp
int majorityCounting(const std::vector<int>& votes, int K) {             // candidates 1..K
    std::vector<int> cnt(K + 1, 0);
    for (int v : votes) cnt[v]++;
    for (int c = 1; c <= K; c++) if (2 * cnt[c] > (int)votes.size()) return c;
    return -1;
}
int majorityBoyerMoore(const std::vector<int>& votes) {
    int cand = -1, c = 0;
    for (int v : votes) { if (c == 0) { cand = v; c = 1; } else if (v == cand) c++; else c--; }
    int total = std::count(votes.begin(), votes.end(), cand);          // verify
    return 2 * total > (int)votes.size() ? cand : -1;
}
int majoritySorted(std::vector<int> votes) {
    if (votes.empty()) return -1;
    std::sort(votes.begin(), votes.end());
    int cand = votes[votes.size() / 2];
    return 2 * std::count(votes.begin(), votes.end(), cand) > (int)votes.size() ? cand : -1;
}
```
(`{7,4,3,5,3,1,6,4,5,1,7,5}` -> -1; `{5,7,7,3,2,7,5,1,7,8,7}` -> **-1** (7 occurs 5 of 11 times, not > 50 %); `{7,7,7,7,7,7,1,2,3,4,5}` -> 7.) The portfolio's `isLandslide` printed 7 for the second array - see [[#16 Pitfalls and Corrections]] item 1. **Complexity note:** steps done one after the other are **added** (sort O(N log N) + scan O(N) = O(N log N)); do not multiply a loop's cost by an independent recursion cost (see [[#16 Pitfalls and Corrections]]).

### 14.6 Most frequent word (class exam, [Exercises] p27)
Split by hand (only single-character access and length from `string`), lower-case every word, count in a hash map: **O(N)** expected, O(N log N) with `std::map`.
```cpp
std::string mostFrequentWord(const std::string& text) {
    std::unordered_map<std::string, int> cnt; std::string word;
    for (size_t i = 0; i <= text.size(); i++) {
        char c = i < text.size() ? text.at(i) : ' ';
        if ((c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z')) word += (char)std::tolower(c);
        else if (!word.empty()) { cnt[word]++; word.clear(); }       // space , . end a word
    }
    std::string best; int bc = 0;
    for (auto& [w, k] : cnt) if (k > bc) { bc = k; best = w; }
    return best;                                                      // example text -> "a" (3 times)
}
```

### 14.7 Most frequent integer in an array with values 0..100 (Exercises Ex 16)
Counting array `cnt[0..100]`, one pass to count, one pass over 101 cells to find the max: **O(N)** (the 101 is a constant).
```cpp
int mostFrequent(const std::vector<int>& a) { int cnt[101] = {0}; for (int x : a) cnt[x]++; return std::max_element(cnt, cnt + 101) - cnt; }   // {5,28,7,25,7,9,28,11,67,5,33,28} -> 28
```

### 14.8 Is Z = X^Y (X>2, Y>2, Z < 100 000)? (Portfolio Opg 7)
Since `Y ≥ 3`, `X ≤ cbrt(100 000) ≈ 46`. The limits never change, so **precompute once** a table `best[Z]` (largest X wins: loop X ascending and overwrite) and answer every query in **O(1)**; precomputation is ~46 × 16 steps. Use integer multiplication, not `pow` (rounding). Return `{0,0}` for no solution/illegal Z.
```cpp
std::pair<int,int> powerForm(int z) {
    static std::vector<std::pair<int,int>> table;                    // built on the first call
    if (table.empty()) {
        table.assign(100000, {0, 0});
        for (int x = 3; (long long)x * x * x < 100000; x++)
            for (long long v = (long long)x * x * x, y = 3; v < 100000; v *= x, y++) table[v] = {x, (int)y};
    }
    if (z < 1 || z >= 100000) return {0, 0};
    return table[z];                                                 // 6561 -> {9,4}; 3125 -> {5,5}; 64 -> {4,3}; 100 -> {0,0}
}
```
(Check: 6561: X=3,Y=8 is written first, X=9,Y=4 overwrites it. Note the portfolio code starts at `x=2` - violates "X > 2".)

### 14.9 Small "project euler" tasks (Exercises Ex 7, 9, 20, 25)
- **Collatz, longest chain under 10 000** (Ex 7): chain length by simulating `n -> n/2` / `3n+1` (use `long long`: values exceed int for other bounds). **Answer: start 6171, 262 terms** (261 steps). Time ≈ N × average chain length (≈ 85) -> roughly O(N log N)-ish in practice, no clean bound is known. **Improve:** memoise the chain length of every number already seen (`cache[n]`) so each chain stops at the first cached value.
```cpp
int longestCollatzStart(int limit, int& bestLen) {
    std::vector<int> cache(limit, 0); cache[1] = 1; int bestStart = 1; bestLen = 1;
    for (long long s = 2; s < limit; s++) {
        long long n = s; int steps = 0;
        while (n >= limit || cache[n] == 0) { n = (n % 2 == 0) ? n / 2 : 3 * n + 1; steps++; }
        cache[s] = steps + cache[n];
        if (cache[s] > bestLen) { bestLen = cache[s]; bestStart = s; }
    }
    return bestStart;
}
```
- **Pythagorean triplet with a+b+c = 1000** (Ex 9): answer **200, 375, 425, product 31 875 000**. Two loops (a, b) and `c = 1000-a-b`: **O(N²)**; improvement: eliminate c and b algebraically (`b = (500000 - 1000a) / (1000 - a)`) -> **O(N)**.
```cpp
long long pythagorean(int sum) {
    for (int a = 1; a < sum / 3; a++) for (int b = a + 1; b < sum / 2; b++) {
        int c = sum - a - b;
        if (a * a + b * b == c * c) { std::cout << a << " " << b << " " << c << "\n"; return (long long)a * b * c; }
    }
    return -1;
}
```
- **Passwords of 6 ascending distinct digits from 1-9** (Ex 20): answer **C(9,6) = 84**. Algorithm: six nested loops `a<b<c<d<e<f` or recursion choosing the next larger digit; or loop over all 10^6 numbers converting to string and checking `s[i] < s[i+1]` (slower, still constant).
```cpp
int countPasswords(int len, int minDigit) {                       // countPasswords(6, 1) = 84
    if (len == 0) return 1;
    int c = 0;
    for (int d = minDigit; d <= 9; d++) c += countPasswords(len - 1, d + 1);
    return c;
}
```
- **Anagrams** (Ex 25): count letters: `cnt[c]++` for word 1, `cnt[c]--` for word 2, all zero -> anagram. **O(N)** (N = word length, 26/52-cell array; sorting both words would be O(N log N)); that is optimal because every letter must be read. For *random* words: **compare lengths first** (O(1)) - most pairs differ in length and are rejected immediately; also bail out as soon as a count becomes negative. To estimate the expected time you need the **distribution of word lengths** (probability that two random words have equal length) and letter frequencies.
```cpp
bool anagrams(const std::string& a, const std::string& b) {
    if (a.size() != b.size()) return false;
    int cnt[256] = {0};
    for (unsigned char c : a) cnt[c]++;
    for (unsigned char c : b) if (--cnt[c] < 0) return false;
    return true;
}
```

### 14.10 QuickSelect (k-th smallest, [Exercises] p8)
Partition around a pivot like quicksort but **recurse only into the side containing position k**. Average **O(N)** (proof in [[#6 Recurrences]]), worst O(N²). (Sorting first: O(N log N).)
```cpp
int quickSelect(std::vector<int>& a, int left, int right, int k) {      // k is 0-based
    if (left == right) return a[left];
    int pivot = a[right], i = left;
    for (int j = left; j < right; j++) if (a[j] < pivot) std::swap(a[i++], a[j]);
    std::swap(a[i], a[right]);                                           // pivot in final place i
    if (k == i) return a[i];
    return k < i ? quickSelect(a, left, i - 1, k) : quickSelect(a, i + 1, right, k);
}
int kthSmallest(std::vector<int> a, int k) { return quickSelect(a, 0, a.size() - 1, k - 1); }   // {8,12,6,33,9,4,7,2,5,17,23,11}, k=6 -> 8
```

### 14.11 Selection problem and other lecture items
- k-th largest by sorting: `O(N log N)`; by a min-heap of size k: `O(N log k)`; QuickSelect: avg `O(N)`.
- Linked list vs array vs hash for lookup: see [[#8 Hashing]].
- AI vs algorithms (lecture aside): algorithms are deterministic with verifiable results; AI results are probabilistic. LLMs may give wrong answers and are not available in the exam.

## 15 Exam Answer Templates

> [!tip] Keywords
> **EN:** answer template, how to answer, justify, explain, checklist
> **DA:** svarskabelon, begrund, forklar, tjekliste

| Prompt (Danish) | What to write |
|---|---|
| *Hvad er Store-O tidskompleksiteten? Begrund.* | one line per loop with its trip count and why (mention `i += i`, `j *= 2`, `break`, sqrt), multiply nested / add sequential, final boxed `O(...)`, optionally a test table |
| *Skriv en rekursiv algoritme* | base case, step that approaches it, code, one test call with the expected value |
| *Vis hvordan tabellen ser ud* (hash) | per key: hash value, each probe with formula, final table; mention `λ > 0.5` -> rehash and the new prime |
| *Find fejlen / hvorfor kan tabellen ikke være en prioritetskø* | compare each `a[i]` with `a[i/2]`; name the index and the two values; for repair give the allowed value interval |
| *Hvilke yderligere egenskaber har dette træ?* | BST?, complete?, perfect?, balanced/AVL (with the node that breaks it), #nodes, #leaves, height, IPL (with/without leaves), optimal height `floor(log2 N)` |
| *Angiv rækkefølgen i en ... traversering* | write the visited order; give the rule (pre: node-left-right, in: left-node-right, post: left-right-node, level: queue) |
| *Find MST* | name the algorithm (Prim: start vertex), list edges in the order added/accepted, mention rejected edges (Kruskal), total weight, V-1 edges |
| *Dijkstra / korteste vej* | table v / known / dv / pv, order of settled vertices, list of used edges |
| *Diskuter muligheder for at optimere* | sorting first, two pointers, counting array, hash map, precompute table, avoid recomputation (memoisation), early exit; give the new Big-Oh |
| *Løs rekurrensen* | write equations for N, N/2, N/4 .. or N-1, N-2 ..; add; cancel; conclude `O(...)` |
| *Bevis ved induktion* | base case, hypothesis, step with n+1 |

## 16 Pitfalls and Corrections

> [!tip] Keywords
> **EN:** common mistakes, corrections, review of my answers
> **DA:** almindelige fejl, rettelser

Observations on the portfolio answers (these are exactly the places where points are lost):
1. **Opg 11 (majority) is functionally wrong, not just mis-analysed.** After `erase`, `isLandslide` compares `sortedVec[0] == sortedVec[size/2]` against the *shrunken* vector, so a value with < 50 % of the **original** votes can pass. Counter-example: `{5,7,7,3,2,7,5,1,7,8,7}` has 7 five times out of 11 (45 %) -> correct answer **-1**, the portfolio prints 7. Fix: always compare against the original size N (count of the candidate `> N/2`), or use the sorted middle element `a[N/2]` and count it. Its **complexity** was also combined as `O(N log N) + O(N)·O(N²) = O(N³)`. The recursion removes the leading block each time, so the total work after the sort is `N + (N-1) + ... = O(N²)` **in the worst case, not multiplied** by the per-call cost already counted. Better: don't recurse at all - after sorting, `a[N/2]` is the only majority candidate; **O(N log N)** (or O(N) with counting / Boyer-Moore; see [[#14 Array and String Problem Patterns]]). Remember: *sequential costs add, nested costs multiply.*
2. **Opg 9 recurrence:** it is `T(n) = T(n-1) + T(n-2) + O(1)` (constant work per call, not `O(n)`), result `O(φⁿ) ⊂ O(2ⁿ)`. Write "number of calls ≈ Fibonacci number F(n+1) ≈ φⁿ/√5".
3. **Opg 7:** `X > 2 and Y > 2` means start at `x = 3` (the portfolio loop started at 2 and also tested `x < sqrt(z)`); don't use floating-point `pow` for exact equality; with fixed limits, **precompute** a table (O(1) per query).
4. **Opg 3 (additive):** `result + additive(s)` adds booleans and `s.erase(0,1)` copies the string each call (O(N²)). Use `||` (short-circuits) and an **index** parameter (O(N)).
5. **Opg 4:** nearest power of two logic with `smallestDiff` initialised from a *signed* difference is fragile; compute `min(|s-P|)` explicitly; enumerate `i<j<k` (no permutations) and use the sort + two-pointer idea for O(N² log M).
6. **Opg 2 / 5 style Big-Oh:** correct; keep stating the update rule effects (`i += i` -> log) and the final dominating term.
7. Always give **Big-Oh with justification** even when a test table is given; and never claim `O(N²)` just because there are two nested loops - check the update statements and breaks.
8. Hash tables: write **every probe**; remember `λ > 0.5` and prime table size when rehashing; hopscotch bit 0 = offset 0.
9. Heap arrays: index 0 is unused; parent of `i` is `i/2`.
10. Recursion tasks "optimise to avoid redundant calls": round down first and use the right **step** (2 or 3).

## 17 Useful C++ Code

> [!tip] Keywords
> **EN:** C++ snippets, STL, vector, string, map, set, queue, stack, priority_queue, sort, lambda, file reading, timing, random numbers, templates, pointers
> **DA:** C++ uddrag, STL, vektor, streng, map, mængde, kø, stak, prioritetskø, sortering, filindlæsning, tidtagning, tilfældige tal

### 17.1 Header block and I/O
```cpp
#include <bits/stdc++.h>     // everything (GCC); otherwise include individually:
// <iostream> <vector> <string> <algorithm> <cmath> <climits> <queue> <stack> <list> <map> <set>
// <unordered_map> <unordered_set> <numeric> <optional> <random> <chrono> <fstream> <sstream> <array>
using namespace std;

int main() {
    ios::sync_with_stdio(false); cin.tie(nullptr);
    int n; cin >> n;                          // read
    string line; getline(cin >> ws, line);    // whole line (skip leading whitespace)
    cout << n << "\n";                        // print
}
```

### 17.2 STL containers: cost cheat sheet
| Container | Access | Insert/erase | Find |
|---|---|---|---|
| `vector<T>` | O(1) | back O(1) amortised, middle O(N) | O(N) |
| `list<T>` (doubly linked) | O(N) | O(1) at an iterator | O(N) |
| `deque<T>` | O(1) | both ends O(1) | O(N) |
| `stack<T>`, `queue<T>` | top/front | O(1) | - |
| `priority_queue<T>` (max-heap) | top O(1) | push/pop O(log N) | - |
| `map<K,V>`, `set<T>` (red-black tree) | O(log N) | O(log N) | O(log N) |
| `unordered_map`, `unordered_set` (hash) | O(1) avg | O(1) avg | O(1) avg |

```cpp
vector<int> v = {5, 3, 9};  v.push_back(1);  v.pop_back();  v.size();  v.empty();  v.back();  v.front();
vector<int> sv(v.begin() + 1, v.end() - 1) // subvector from index 1 to second to last
v.insert(v.begin() + 1, 42);  v.erase(v.begin());               // O(N) in the middle
sort(v.begin(), v.end());                                          // O(N log N)
sort(v.begin(), v.end(), greater<int>());                          // descending
sort(v.begin(), v.end(), [](int a, int b) { return abs(a) < abs(b); });   // lambda comparator
auto it = lower_bound(v.begin(), v.end(), 5);                      // first >= 5, binary search O(log N) (sorted!)
bool has = binary_search(v.begin(), v.end(), 5);
auto up = upper_bound(v.begin(), v.end(), 5);                      // first > 5
int mx = *max_element(v.begin(), v.end());  int mn = *min_element(v.begin(), v.end());
int sum = accumulate(v.begin(), v.end(), 0);  // use 0LL for long long
int c = count(v.begin(), v.end(), 5);  auto f = find(v.begin(), v.end(), 5);   // f == v.end() if absent
reverse(v.begin(), v.end());  v.erase(unique(v.begin(), v.end()), v.end());      // unique needs sorted input
vector<vector<int>> grid(R, vector<int>(C, 0));                    // 2D array
iota(v.begin(), v.end(), 0);                                       // 0,1,2,...

priority_queue<int> maxHeap;                                       // largest on top
priority_queue<int, vector<int>, greater<int>> minHeap;            // smallest on top
priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;   // {dist, node}
map<string,int> m; m["a"]++; for (auto& [k, val] : m) cout << k << val;  // sorted by key
unordered_map<int,int> um; um.count(3); um.find(3) != um.end(); um.erase(3);
set<int> s; s.insert(3); s.count(3); *s.begin(); *s.rbegin();
queue<int> q; q.push(1); q.front(); q.pop();   stack<int> st; st.push(1); st.top(); st.pop();
```

### 17.3 Strings and characters
```cpp
string s = "hello";  s.size();  s[0];  s.at(0);  s.substr(1, 3);   // "ell" (start, length)
s += "!";  s.push_back('x');  s.find("ll");  /* npos if absent */  s.erase(0, 1);  s.insert(0, "ab");
to_string(42);  stoi("42");  stoll("123");  stod("3.14");
isalpha(c); isdigit(c); isalnum(c); isupper(c); islower(c); isspace(c); tolower(c); toupper(c);
int digit = c - '0';           // '7' (55) -> 7
char ch = 'a' + 3;             // 'd'
string rev(s.rbegin(), s.rend());   // reversed copy
bool pal = equal(s.begin(), s.begin() + s.size() / 2, s.rbegin());   // palindrome check
sort(s.begin(), s.end());      // sort the characters (anagram key)
// split on a delimiter
vector<string> split(const string& str, char d) {
    vector<string> out; string tok; stringstream ss(str);
    while (getline(ss, tok, d)) out.push_back(tok);
    return out;
}
```

### 17.4 Numbers
```cpp
INT_MAX; INT_MIN; LLONG_MAX; numeric_limits<double>::max();
abs(x); labs(x); llabs(x); fabs(d); sqrt(d); pow(a, b) /*double!*/; log2(x); log(x); log10(x); ceil(d); floor(d); round(d);
__gcd(a, b);  gcd(a, b) /*C++17 <numeric>*/;  lcm(a, b);
bool isPow2(unsigned x) { return x && !(x & (x - 1)); }
int floorLog2(unsigned x) { return 31 - __builtin_clz(x); }          // x > 0
int ceilDiv(int a, int b) { return (a + b - 1) / b; }
long long power(long long b, int e) { long long r = 1; while (e) { if (e & 1) r *= b; b *= b; e >>= 1; } return r; }   // O(log e)
long long modpow(long long b, long long e, long long m) { long long r = 1; b %= m; while (e) { if (e & 1) r = r * b % m; b = b * b % m; e >>= 1; } return r; }
// integer overflow: int holds up to 2 147 483 647 -> use long long for sums/products of large values
// a % m can be negative in C++ for negative a:   ((a % m) + m) % m
```

### 17.5 Random numbers and timing (experiments for Big-Oh)
```cpp
mt19937 rng(42);                                    // fixed seed = reproducible; random_device{}() for a real seed
int r = uniform_int_distribution<int>(1, 100)(rng);
shuffle(v.begin(), v.end(), rng);

auto t0 = chrono::steady_clock::now();
/* ... code ... */
auto t1 = chrono::steady_clock::now();
cout << chrono::duration<double, milli>(t1 - t0).count() << " ms\n";

// empirical growth rate: ratio x(2N)/x(N) -> 2: O(N), 4: O(N^2), 8: O(N^3), ~2.1-2.3: O(N log N)
template <class F> void growthTable(F counterFunc, int startN, int doublings) {
    long long prev = 0;
    for (int i = 0, n = startN; i < doublings; i++, n *= 2) {
        long long x = counterFunc(n);               // function that returns the operation counter x for input size n
        cout << "N=" << n << " x=" << x;
        if (prev) cout << " ratio=" << (double)x / prev;
        cout << "\n"; prev = x;
    }
}
// usage: growthTable([](int N){ long long x=0; for(int i=0;i<N;i++) for(int j=0;j<N;j++) x++; return x; }, 100, 5);
```

### 17.6 Classes, templates, pointers, memory
```cpp
class Point {
    int x, y;                                       // private by default
public:
    Point(int x = 0, int y = 0) : x(x), y(y) {}     // constructor with initialiser list
    int getX() const { return x; }
    bool operator<(const Point& o) const { return x < o.x || (x == o.x && y < o.y); }   // lets Point be a map key / sorted
    friend ostream& operator<<(ostream& os, const Point& p) { return os << "(" << p.x << "," << p.y << ")"; }
};

template <typename T> T maxOf(const T& a, const T& b) { return a < b ? b : a; }

int* arr = new int[n];  delete[] arr;               // heap array
Point* p = new Point(1, 2);  p->getX();  delete p;  // -> accesses a member through a pointer
unique_ptr<Point> up = make_unique<Point>(3, 4);    // freed automatically
void byRef(vector<int>& v);  void byConstRef(const vector<int>& v);   // pass big objects by reference (no copy!)
// pointer to pointer trick (linked-list removal): Node** pp = &head; while (*pp && (*pp)->val != x) pp = &(*pp)->next;
// struct with aggregate init:
struct Edge2 { int u, v, w; };  Edge2 e{1, 2, 5};
// structured bindings: auto [a, b] = make_pair(1, 2);  for (auto& [k, v] : map) {...}
// copy a vector by value: vector<int> b = a;   (function parameter without & makes an O(N) copy!)
// compile: g++ -std=c++17 -O2 main.cpp -o main
```

### 17.7 File reading (semicolon-separated)
```cpp
ifstream in("data.txt");
if (!in) { cerr << "cannot open\n"; return 1; }
string line;
while (getline(in, line)) {
    stringstream ss(line); string a, b, c;
    getline(ss, a, ';'); getline(ss, b, ';'); getline(ss, c, ';');
    int num = stoi(c);
}
```

### 17.8 Test harness for an algorithm (use for "gerne ved hjælp af testresultater")
```cpp
#include <cassert>
int main() {
    assert(sumOdd(9) == 25);
    assert(additive("82842605"));
    assert(logTwo(4096) == 12);                  // logTwo from section 4 (the portfolio calls it logTo)
    cout << "all tests passed\n";
}
```

### 17.9 Quick reference: time complexity of everything in the course
| Structure / algorithm | Operation | Cost |
|---|---|---|
| Array | access / search unsorted / insert middle | O(1) / O(N) / O(N) |
| Sorted array | binary search | O(log N) |
| Linked list | insert front / find | O(1) / O(N) |
| Stack, queue | push, pop, enqueue, dequeue | O(1) |
| BST | find, insert, remove | avg O(log N), worst O(N) |
| AVL tree | find, insert, remove | **O(log N) worst** |
| Heap | insert / deleteMin / buildHeap / find | O(log N) / O(log N) / **O(N)** / O(N) |
| Hash (probing, λ<0.5) | find, insert | O(1) expected (worst O(N)) |
| Cuckoo hash | find / delete | O(1) worst, insert O(1) expected |
| Hopscotch | find | O(1) (≤ H cells) |
| BFS / topological sort | | O(V+E) |
| Dijkstra | | O(E log V) |
| Prim / Kruskal | | O(E log V) / O(E log E) |
| Mergesort / heapsort | | O(N log N) always |
| Quicksort | | avg O(N log N), worst O(N²) |
| Insertion / bubble / selection | | O(N²) (bubble & insertion best O(N)) |
| Counting sort | | O(N + range) |
| QuickSelect | | avg O(N), worst O(N²) |
| Naive Fibonacci / all subsets | | O(2^N) |
| Fibonacci with DP | | O(N) |
