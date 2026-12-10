
---
**Date:** 2026-09-23

## Preparation

>[!TODO] HOMEWORK
>- [x] Sections 2.3.1 - 2.3.2 in [[Passino - FLC.pdf|Fuzzy Control]]
>- [x] Sections 2.3.7 - 2.4 in [[Passino - FLC.pdf|Fuzzy Control]]

> [!DANGER] EXERCISES
> - [ ] 

---
# Relevant documents
[[2026-09-23 - Fuzzy Logic Control 3.pdf]]

# Topics


# Notes
Det antages at fuzzy systemet har inputs
$$u \in\huge u_i$$
hvor $i=1,2,...,n$
samt outputs
$$y_i\in\huge y_i$$
hvor $i=1,2,...,m$ 

Inputs og outputs er _crisp_
De crisp sæt $\huge u_i$ og $\huge y_i$ hedder _universes of discourse_ for hhv. $u_i$ og $y_i$.
- Er ofte bare et sær af reele tal eller et interval eller subset af reele tal.

![[Pasted image 20261209094027.png]]

Noglegange refereres der til et _effective universe of discourse_ $[\alpha,\beta]$
$\alpha$ og $\beta$ er steder hvor de yderste membership functions dør ud for input universes of discourse. For output universes of discourse er det grænserne for hvor output vil bevæge sig hen.

Man kan sige at _bredden på universe of discourse_ er $|\beta - \alpha|$.

Vi beskriver _linguistic variables_ med en tilde henover. Så en linguistic variable for sættet $\huge u_i$ kunne være
$$\tilde u_i$$
Ligesom at vi har linguistic variables, må vi også have _linguistic values_ for faktisk at beskrive variablene.
Vi lader $\tilde A_i^j$ være den $j^{th}$ linguistic value af en lignuistic variabel $\tilde u_i$ defineret over universe of discourse $\huge u_i$.
Hvis vi antager at der er mange linguistic values defineret over $\huge u_i$, så kan $\tilde u_i$ have elementer fra sættet af linguistic values defineret af
$$\tilde A_i=\left\{\tilde A_i^j:j=1,2,...,N_i\right\}$$
Nogle gange kan $j$ godt have negative heltal værdier, som for eksempel i [[L3 - Fuzzy Logic Control 2|inverteret pendul]] hvor der var en hvis symmetri.

Det samme kan siges om $\tilde y_i$
$$\tilde B_i=\left\{\tilde B_i^p:p=1,2,...,M_i\right\}$$
Linguistic values har ofte en beskrivende værdi i stedet for en crisp talværdi. Så for eksempel
$$\tilde A_1^1=\text{"slow"}$$
Vi har linguistic rules, som skrives
- **Hvis** _premise/antecedent_ **så** _consequent_

Hvis vi har flere inputs og/eller outputs, kan vi have en _multi-input multi-output_ (**MIMO**) eller _multi-input single-output_ (**MISO**)
**MISO** formen skrives
- **hvis** $\tilde u_1$ er $\tilde A_1^j$ **og** $\tilde u_2$ er $\tilde A_2^k$ **og** ... **og** $\tilde u_n$ er $\tilde A_n^l$ **så** er $\tilde y_q$ $\tilde B_q^p$

**MIMO** reglerne skrives næsten ligesådan, med den tilføjelse at consequents også kan fortsætte i **og**.
- **MIMO** regler kan omskrives til et sæt af **MISO** regler
	- For eksempel:
	- **hvis** $\tilde u_1$ er $\tilde A_1^j$ **og** $\tilde u_2$ er $\tilde A_2^k$ **og** ... **og** $\tilde u_n$ er $\tilde A_n^l$ **så** er $\tilde y_1$ $\tilde B_1^r$ **og** $\tilde y_2$ er $\tilde  B_2^s$
	- Omskrives:
		- **hvis** $\tilde u_1$ er $\tilde A_1^j$ **og** $\tilde u_2$ er $\tilde A_2^k$ **og** ... **og** $\tilde u_n$ er $\tilde A_n^l$ **så** er $\tilde y_1$ $\tilde B_1^r$
		- **hvis** $\tilde u_1$ er $\tilde A_1^j$ **og** $\tilde u_2$ er $\tilde A_2^k$ **og** ... **og** $\tilde u_n$ er $\tilde A_n^l$ **så** er $\tilde y_2$ $\tilde  B_2^s$

Vi antager at der er et totalt antal $R$ regler i regelbasen, nummeret som $1,2,...,R$ og vi antager at reglerne i regelbasen er _distinct_ (det vil sige at der ikke er to regler med præcis de samme antecedents og consequents).
Det behøver dog ikke altid at være sagen. Vi kan for nemhedens skyld bruge _tuples_
$$(j,k,...,l;p,q)_i$$
til at skrive den $i^{th}$ **MISO** regel.
Så kan vi altså bruge tuplen til at skrive en MISO regel op ved at indskrive eller undlade alle de termer associeret med alle de inputs der skal bruges til netop den regel. (Se hvordan bogstaverne bruges ved at kigge på opsætningen af MISO regler oppe over)

Til sidst kan vi sige at hvis _hver eneste antecedent term_ bruges til _hver eneste regel_ og en regel er lavet for _alle mulige kombinationer af antecedent elementer_, så er der
$$\prod_{i=1}^n N_i=N_1\cdot N_2\cdot...\cdot N_n$$
regler i regelbasen.
- Hvis vi for eksempel har $n=2$ inputs og $N_i=11$ membership functions i hvert universe og discourse, så er der $11\cdot 11=121$ mulige regler.

Lad $\huge u_i$ være en universe of discourse og $\tilde A_i^j \in \tilde A_i$ beskrive en specific linguistic value for den linguistiske variable $\tilde u_i$
Funktionen $\mu(u_i)$ associeret med $\tilde A_i^j$ som mapper $\huge u_i$ til intervallet $[0,1]$ hedder en **membership function**.
- En membership function beskrvier _sikkerheden_ på at et element af $\huge u_i$ skrevet $u_i$ med en linguistic beskrivelse $\tilde u_i$ må siges at vlre linguistisk klassificeret som $\tilde A_i^j$.
- Membership functions er subjektivt beskrevet ad hoc (_heuristisk_) via erfaring eller intuition.

Her ses en samling af membership functions, hvor hver kurve er en membership function. Vi ser at membership functions kan have mange former
![[Pasted image 20261209101508.png]]

Givet en linguistic variabel $\tilde u_i$ med en linguistic value $\tilde A_i^j$ defineret på universe of discourse $\huge u_i$, og med en membership function $\mu_{A_i^j}(u_i)$ (membership function associeret med fuzzy set $A_i^j$) som mapper $\huge u_i$ til $[0,1]$, så kan et **fuzzy set** beskrevet med $A_i^j$ defineres som
$$A_i^j=\left\{(u_i,\mu_{A_i^j}(u_i))\,:\, u_i\in\huge u_i\normalsize\right\}$$
Læg mærke til at _fuzzy sættet_ bare er et _crisp set_ af parringer af elementer af universe of discourse sammensat med deres associeret _membership values_.
- For eksempel hvis vi har en linguistic variabel $\tilde u_1=\text{"temperatur"}$ og en linguisti value $\tilde A_1^1=\text{"hot"}$, så er $A_1^1$ et _fuzzy set_ hvis membership function beskriver sikkerheden på at en numerisk værdi af temperaturen $u_1\in \huge u_1$ har egenskaberne karakteriseret af $\tilde A_1^1$.

**Fuzzy Subset**
Givet fuzzy sættene $A_i^1$ og $A_i^2$ associeret med et universe of discourse $\huge u_i$ ($N_i=2$) med membership function skrevet $\mu_{A_i^1}(u_i)$ og $\mu_{A_i^2}(u_i)$. $A_i^1$ er defineret som at være et _fuzzy subset_ af $A_i^2$ skrevet som $A_i^2 \subset A_i^2$ hvis $\mu_{A_i^1}(u_i)\leq \mu_{A_i^2}(u_i)$ for alle $u_i\in \huge u_i$.

**Fuzzy Complement**
Complement (_not_) af et fuzzy set $A_i^1$ med en membership function $\mu_{A_i^1}(u_i)$ har en membership function givet ved $1-\mu_{A_i^2}(u_i)$.

**Fuzzy Intersection (AND)**
Intersection af fuzzy sættene $A_i^1$ og $A_i^2$ som er defineret på universe of discourse $\huge u_i$, er et fuzzy set noteret af $A_i^1 \cap A_i^2$ med membership function defineret af en af følgende to metoder:
- 1. _Minimum_. Her finder vi minimum af _membership values_ i
$$\mu_{A_i^1\cap A_i^2}=\min\left\{\mu_{A_i^1}(u_i),\mu_{A_i^2}(u_i)\, :\, u_i \in \huge u_i\normalsize\right\}$$
- 2. _Algebraic Product_. Her finder vi produktet mellem membership values i
$$\mu_{A_i^1\cap A_i^2}=\left\{\mu_{A_i^1}(u_i)\mu_{A_i^2}(u_i=\, :\, u_i\in \huge u_i\normalsize\right\}$$
Hvis $*$ kaldes _triangular norm_ og bruges til at beskrive intersection, kan vi mere generelt skrive
$$x*y=\min\{x,y\}\vee x*y=xy$$
En visuel beskrivelse af en intersection mellem to membership functions kan ses her
![[Pasted image 20261209104404.png]]

**Fuzzy Union (OR)**
Union af fuzzy sættene $A_i^1$ og $A_i^2$ som er defienret på universe of discourse $\huge u_i$ er et fuzzy set beskrevet af $A_i^1\cup A_i^2$ med en membership function beskrevet af en af følgende to metoder
- 1. _Maximum_. Her finder vi maximum af membership værdierne i
$$\mu_{A_i^1\cup A_i^2}(u_i)=\max\left\{\mu_{A_i^1},\mu_{A_i^2}\, :\, u_i\in \huge u_i\normalsize \right\}$$
- 2. _Algebraic Sum_. Her finder vi summen af membership values i
$$\mu_{A_i^1\cup A_i^2}(u_i)=\left\{\mu_{A_i^1}(u_i)+\mu_{A_i^2}(u_i)-\mu_{A_i^1}(u_i)\mu_{A_i^2}(u_i)\, :\, u_i\in \huge u_i\normalsize\right\}$$
Hvis $\oplus$ kaldes _triangular co-norm_ og bruges til at beskrive union, kan vi mere generelt skrive
$$x\oplus y=\max\{x,y\}\vee x\oplus y=x+y-xy$$
En visuel beskrivelse af en union mellem to membership functions kan ses her
![[Pasted image 20261209105228.png]]

**Fuzzy Cartesian Product**
De ovenstående intersection og union har været brugt, når fuzzy sættene har samme universe of discourse. Fuzzy Cartesian Product bruges når der er tale om _flere universe of discourse_. Hvis $A_1^j,A_2^k,...,A_n^l$ er fuzzy sets defineret på universe*s* of discourse hhv $\huge u_1, u_2, ..., u_n$, er deres _cartersian product_ et fuzzy set (nogle gange kaldet _fuzzy relation_) givet af $A_1^j\times A_2^k\times ... \times A_n^l$ med membership function defineret som
$$\mu_{A_1^j\times A_2^k\times ... \times A_n^l}(u_1, u_2, ..., u_n))\mu_{A_1^j}(u_1)*\mu_{A_2^k}(u_2)*...*\mu_{A_n^l}(u_n)$$
Læg mærke til at vi bruger $*$ fra ovenstående intersection beskrivelse.

**Fuzzy Quantification of Rule: Fuzzy Implications**
Forestil at vi har fået Hvis-Så regel i MISO form, vi kan så definere fuzzy sets som følgende
$$\begin{array}{}A_1^j=\left\{(u_1,\mu_{A_1^j}(u_1))\,:\, u_1\in \huge u_1\normalsize\right\} \\ A_2^k=\left\{(u_2,\mu_{A_2^k}(u_2))\,:\, u_2\in \huge u_2\normalsize\right\} \\ ... \\ A_n^l=\left\{(u_n,\mu_{A_n^l}(u_n))\,:\, u_n\in \huge u_n\normalsize\right\}  \\ B_q^p=\left\{(y_q,\mu_{B_q^p}(y_q))\,:\, y_q\in \huge y_q\normalsize\right\}\end{array}$$
Disse fuzzy sets kvantificerer termerne i antecedent og consequent af den givne Hvis-Så regel for at lave en _fuzzy implication_ (hvilket er en _fuzzy relation_).
- **Hvis** $A_1^j$ **og** $A_2^k$ **og** ... **og** $A_n^l$ **så** $B_q^p$

Så beskriver fuzzy sættet $A_1^j$ altså den linguisticiske statement "$\tilde u_1$ er $\tilde A_1^j$" og så videre for de andre fuzzy sets.


Der er to generelle egenskaber af fuzzy logic regelbaser som nogle gange studeres
- **Completeness**: Er der en konklusion for hver _mulig_ input til fuzzy controlleren?
- **Consistency**: Om konklusionerne som én regel tager er i konflikt med andre reglers konklusioner.

## Takagi-Sugeno Fuzzy Systems
Tidligere defineret fuzzy system var _standard fuzzy system_. Vi kigger nu på _funktionel fuzzy system_ hvoraf takagi-sugeno er en af dem.

Vi bruger _singleton fuzzification_ og den i'ende MISO regel har følgende form
- **Hvis** $\tilde u_1$ er $\tilde A_1^j$ **og** $\tilde u_2$ er $\tilde A_2^k$ **og** ... **og** $\tilde u_n$ er $\tilde A_n^l$ **så** $b_i=g_i(\cdot)$.
	- "$\cdot$" repræsenterer bare det argument som $g_i$ skal have
	- $b_i$ er _ikke output membership function centers_

Vi ser at antecedent er det samme som for de tidligere MISO regler.
Consequent er tilgengæld anderledes. I stedet for at bruge linguistisk termonilogi med en membership function, gør vi her brug af en _function_ ($b_i=g_i(\cdot)$). Det er også herfra at **funktionelt fuzzy system** kommer.
- Vi bruger _ikke_ en membership function som før
- Input til $g_i$ er ofte $u_i,\, i=1,2,...,n$, men man kan også bruge andre variable

$g_i$ kan have flere former. Her er to eksempler
- $b_i=g_i(\cdot)=a_{i,0}+a_{i,1}(u_1)^2+...+a_{i,n}(u_n)^2$
- $b_i=g_i(\cdot)=\exp[a_{i,1}\sin(u_1)+...+a_{i,n}\sin(u_n)]$

Vi kan bruge en passende operation til at repræsentere atencedent (for eksempel minimum eller produkt).

Defuzzification opnås ved
$$y=\frac {\sum_{i=1}^R b_i \mu_i}{\sum_{i=1}^R \mu_i}$$
Hvor $\mu_i$ er de regler, der er i brug. Det antages at $\forall \sum_{i=1}^R \mu_i\neq 0$.

Hvis man har
$$b_i=g_i(\cdot)=a_{i,0}+a_{i,1}u_1+...+a_{i,n}u_n$$
hvor $a_{i,j}$ er reele tal, så har man et _Takagi-Sugeno_ fuzzy system.
- Hvis $a_{i,0}=0$ har man _linear mapping_
- Hvis $a_{i,0}\neq 0$ har man _affine mapping_
	- Vi referer dog bare til linear mapping for begge tilfælde

Takagi-Sugeno fuzzy systemet udfører egentlig bare _nonlinear interpolation between linear mappings_.

> [!example]
> Vi antager at $n=1$ og $R=2$. Vi har reglerne
> - **Hvis** $\tilde u_1$ er $\tilde A_1^1$ **så** $b_1=2+u_1$
> - **Hvis** $\tilde u_1$ er $\tilde A_1^2$ **så** $b_2=1+u_1$
>
>Universe of discourse for $u_1$ er givet af nedenstående figur hvor $\mu_!$ repræsenterer $\tilde A_1^1$ og $\mu_2$ repræsenterer $\tilde A_1^2$ 
>![[Pasted image 20261210094339.png]]
>
>Vi har så
>$$y=\frac {b_1\mu_1 + b_2\mu_2}{\mu_1 + \mu_2}=b_1\mu_1+b_2\mu_2$$
>Vi kan se på figuren at for $u_1>1$, $\mu_1=0$ så $y=1+u_1$ er en linje.
>Hvis $u_1<-1$ så er $\mu_2=0$, så $y=2+u_1$ hvilket er en anden linje.
>
>I mellem $-1\leq u_1 \leq 1$ er outputtet $y$ en _interpolation_ mellem to linjer
>
>Det er sjovt at lægge mærke til, at hvis man vælger
>$$g_i=a_{i,0}$$
>Så er Takagi-Sugeno fuzzy systemet _det samme som et standard fuzzy system_. Det er med denne tanke, at Takagi-Sugeno fuzzy systemet nogle gange referres til som _general fuzzy system_.


En mapping der har vist sig særlig brugbar, er at have et _linear dynamic system_ som output funktion så den i'ende regel har formen
- **Hvis** $\tilde z_1$ er $\tilde A_1^j$ **og** $\tilde z_2$ er $\tilde A_2^k$ **og** ... **og** $\tilde z_p$ er $\tilde A_p^ll$ **så** er $\dot x^i(t)=A_ix(t)+B_iu(t)$

hvor $x(t)=[x_1(t),x_2(t),...,x_n(t)]^T$ er den $n$-dimensionelle state ($n$ er ikke nødvendigvis antallet af inputs i dette tilfælde), og $u(t)=[u_1(t),u_2(T),...,u_m(t)]^T$ er den $m$-dimensionelle model input. $A_i$ og $B_i$ $i=1,2,...,R$ er _state_ og _input matricer_ af passende dimensioner. $z(t)=[z_1(t), z_2(t),..., z_p(t)]^T$ er $p$-dimensionelle input til fuzzy systemet.
Dette fuzzy system kan ses som en _nonlinear interpolator mellem $R$ lineare systemer_.
Outputtet er så
$$\dot x(t)=\frac {\sum_{i=1}^R(A_ix(t)+B_iu(t))\mu_i(z(t)))} {\sum_{i=1}^R \mu_i(z(t))}$$
eller
$$\dot x(t)=\left(\sum_{i=1}^R A_i\xi(z(t))\right)x(t)+\left(\sum_{i=1}^R B_i\xi(z(t))\right)u(t)$$
hvor
$$\xi^T=[\xi_1,...,\xi_R]=\left[\frac 1 {\sum_{i=1}^R \mu_i}\right][\mu_1,...,\mu_R]$$


## Tuning
For for eksempel det inverterede pendul kan vi tune vores fuzzy controller lidt ligesom en PID controller ved at indføre et proportional-, differential-, og integral led. Vi kan ved at skrue på disse led opnå en hurtigere virkning på systemet.

For denne controller
![[Pasted image 20261210103453.png]]

Og disse membership functions
![[Pasted image 20261210103507.png]]

Kan vi skrue på $g_1$ for at observere følgende
- $g_1=1$ ingen effekt
	- Heller ingen effekt på linguistic values
- $g_1<1$ membership functions bliver ligeligt _spredt ud_ med en faktor $1/g_1$
	- Ændrer betydningen af linguistic values således af for eksempel "poslarge" nu er karakteriseret af en membership function der repræsenterer _større_ værdier.
- $g_1>1$ membership functions bliver ligeligt _trukket sammen_
	- Ændrer betydningen af linguistic values således at for eksempel "poslarge" nu er karakteriseret af en membership function der repræsenterer _mindre_ værdier

Det samme gør sig gældene for $g_0$ og membership functions der er afhængig af den. (Læg mærke til at ovenstående membership functions er afhængig af $d/dt\, e(t)$, som $g_1$ også påvirker)

Vi kan se at for _input scaling gains_ er sammenhængen med membership functions _omvendt_ idet at desto større $g_1$ bliver, desto mindre værdier repræsenterer membership functions. **Det omvendte er gældende for output scaling gains**

- $h=1$ ingen effekt
- $h<1$ membership functions bliver _trukket sammen_
	- Linguistics repræsenterer så _mindre_ værdier
- $h>1$ membership functions bliver _spredt ud_
	- Linguistics repræsenterer så _større_ værdier

Når man _tuner scaling gains_ hedder det at man **scaler et fuzzy system**

Hvis _alle_ universes of discourse for all inputs og outputs ligger i intervallet $[-1,+1]$, så siges det at fuzzy controlleren er _normaliseret_.
- Dette kan opnås ved at skrue på scaling gains.

### Tuning membership functions
Nogle gange kan vi ikke opnå den performance vi gerne vil, ved blot at skrue på scaling gains.
- Her skal vi overveje om vi skal _justere på membership functions_ eller _tilføje ekstra regler_

Vi kan tune på output membership functions.
Hvis vi antager at vores output membership functions er symmetriske og kun er lig med 1 i ét punkt, så skriver vi centrum
$$c^i$$
for den i'ende membership functions (ikke i sammenhæng med regler, men linguistic-numeric values (se [[L3 - Fuzzy Logic Control 2#Sproglig forklaring]])).
Vi kan så scalere på centrum af disse ved for eksempel
$$c^i=10i$$
eller
$$c^i=5\cdot h\cdot sign(i)\cdot i^2$$
hvis vi ønsker en ikke linear skalering. ($sign(i)$ returnerer fortegnet af tallet, hvor $0$ er positivt).
Den ikke lineare metode vil have membership functions tættere på origo, som bliver mere tæt fordelt, mens det er mere spredt længere væk fra origo.
- På den måde er "gain" fra fuzzy controlleren mindre når signalet er lille, og større når det gror større.
	- For et inverteret pendul, betyder det at desto tættere vi er på at være balanceret, desto mindre er vores "gain"
- Det kan bruges til hurtigere (og bedre) at returnere et inverteret pendul til opadstående hvis man f.x banker til vognen den balancerer på

### Control surface of fuzzy controller
Man kan via. tuning opnå bedre kontrol over systemet.

For at danne sig et overblik over hvad ens output fra systemet vil være ved forskellige inputs, kan man lave en _control surface_ af fuzzy controlleren. Den viser egentlig bare hvad output vil være ved forskellige inputs.

Tag eksemplet herunder
![[Pasted image 20261210144733.png]]

Den viser output $u$ for et inverteret pendul, når $e$ og $d/dt\, e$ ændrer sig.

Ved at skrue på ens gains (e.g. $g_0$,  $g_1$, og $h$) kan man ændre hældningen af ens control surface

De bølger og ripler vi kan se i control surface er _skabt af membership functions og regler_ via **interpolation**

Hvis vi ændrer fordelingen af membership funcitons ved brug af ovenstående metode, kan vi ændre formen af vores control sruface, som set herunder
![[Pasted image 20261210145236.png]]
(Det kan godt være ret svært at se forskel på denne figur og den ovenover, men hvis du kigger omkring $0.5\leq e \leq 1$ og $d/dt\, e = -10$ kan du se, at hældningen ikke er lige så stejl)




---
#lecture 