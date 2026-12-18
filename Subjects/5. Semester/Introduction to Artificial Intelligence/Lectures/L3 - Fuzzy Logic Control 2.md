
---
**Date:** 2026-09-17

## Preparation

>[!TODO] HOMEWORK
>- [x] Sections 2.1 - 2.2 in [[Passino - FLC.pdf|Fuzzy Control]]

> [!DANGER] EXERCISES
> - [ ] 

---
# Relevant documents
[[2026-09-17 - Fuzzy Logic Control 2.pdf]]
[[2026-09-17 - Fuzzy Logic Control 2_with_notes.pdf]]
[[Fuzzy control 2 - Exercises.pdf]]

# Topics


# Notes

Målet med control engineering er at bruge ens viden om hvordan man kontrollerer en process således at det resulterende kontrolsystem vil opnå højeffektiv, pålidelig, og sikker operation.

En fuzzy controller består af følgende:
- En **rule-base**: Dette er en database af _If_-_Then_ regler, der indeholder fuzzy logic quantification af en eksperts sproglige forklaring af hvordan man opnår god kontrol.
- En **inference mechanism**: Simulerer ekspertens beslutnings-tagnings process ved at tolke og bruge viden om hvordan systemet bedst kontrolleres.
- En **fuzzification interface**: Konverterer inputs til kontrolleren til information, som inference mechanism kan forstå og nemt bruge til at tolke reglerne fra regel-basen.
- En **defuzzification interface**: Konverterer konklusionerne fra inference mechanism til et input til systemet.

Tag eksemplet her med et inverteret pendul
![[Pasted image 20261202092635.png]]

Her er den ønskede vinkel $r=0$, den aktuelle vinkel $y$, længden af pinden $2l$ og input-kraften er $u$.
Hvis vi skulle designe en fuzzy controller til dette system, skulle vi først beslutte hvad inputs til controlleren skulle være. Det kunne være:
$$e(t)=r(t)-y(t)$$
og
$$\frac d {dt} e(t)$$

Output fra controlleren er nem at vælge, da vi kun har et valg. Det er $u$.

Vi har nu en _human in the loop_ til at beslutte hvordan processen skal bygges op
![[Pasted image 20261202092846.png]]

Vi skal nu beslutte hvad _reference input_ er. Eftersom vi allerede har $r=0$ til dette formål, er valget klart.

Vi har nu bygge-stenene til vores fuzzy controller
![[Pasted image 20261202093148.png]]

Det er vigtigt at pointere, at hvis controlleren ikke har brugbare inputs, kan den ikke producere et brugbart output. Samtidig, hvis den ikke har fin-tunet regler i dens regelbase, kan den heller ikke opnå ordentlig kontrol af systemet.

### Sproglig forklaring
Vores human expert kommer nu med en forklaring af systemet.

Han forklarer først, vores **linguistic variables** som i dette tilfælde beskriver alle de tids-afhængige fuzzy controller inputs og outputs
- "_error_" beskriver $e(t)$
- "_change-in-error_" beskriver $\frac d {dt} e(t)$
- "_force_" beskriver $u(t)$

Vores variable såsom $e(t)$ kan godt nok ændre sig numerisk med tiden, men ligesom at vi har _sproglige variable_ må vi også have en _sproglig beskrivelse_ (**linguistic value**) af dem. For pendulet, kunne vores sproglige variable for eksempel have følgende værdier
- "_neglarge_" som vi skriver "_-2_"
- "_negsmall_" som vi skriver "_-1_"
- "_zero_" som vi skriver "_0_"
- "_possmall_" som vi skriver "_1_"
- "_poslarge_" som vi skriver "_2_"


Læg mærke til at tallene her ikke har nogen sammenhæng med for eksempel radianerne i $e(t)$, men blot bruges som **linguistic-numeric value** til at beksrive hvordan de forskellige sproglige beskrivelser ligger i forhodl til hinanden.

Eftersom $r=0$, kan vi skrive
$$e(t)=-y\rightarrow\frac d {dt} e(t)=-\frac d {dt} y(t)$$


Ved at kigge på vores _linguistic variables_ og deres beskrivelser, kan vi tolke følgende mening
- Hvis _error_ er _poslarge_, repræsenterer det en situation, hvor pendulet er i en _signifikant_ vinkel til _venstre_ for vertikal
- Hvis _error_ er _negsmall_, repræsenterer det en situation, hvor pendulet er _en smule_ til _højre_ for vertikal, men samtidig ikke så tæt på vertikal, at det ville være zero, samt ikke så langt væk fra vertikal, at det ville være negsmall. Altså _i mellem zero og negsmall_.
- Hvis _error_ er _zero_, repræsenterer det en situation, hvor pendulet står lige op, eller i hvert fald så lige, at vi vil acceptere $e(t)=0$.
- Hvis _error_ er _negsmall_ **og** _change-in-error_ er _possmall_, repræsenterer det en situation, hvor pendulet er er lidt til _højre_ for vertikal, og siden $\frac d {dt}e(t)>0\rightarrow \frac d {dt} y<0$, må pendulet _bevæge sig mod vertikal_.
- Hvis _error_ er _poslarge_ **og** _change-in-error_ er _possmall_, repræsenterer det en situation, hvor pendulet er til _venstre_ for vertikal, og siden $\frac d{dt}y<0$ bevæger pendulet sig _væk fra vertikal_.

Det vi lægger mærke til her, er at hvis pendulet er til _venstre_ for vertikal, og _change-in-error_ samtidig er _positiv_, **bevæger pendulet sig væk fra vertikal**. Det modsatte er sandt for hvis pendulet er til højre for vertikal.

Vi kan så få følgende regler
- **Hvis** _error_ er _neglarge_ **og** _change-in-error_ er _neglarge_ **så** er _force poslarge_
	- Repræsenterer hvor pendulet er til højre og bevæger sig væk fra vertikal. Vi skal så pålægge en stor positiv kraft, for at rejse pendulet.
- **Hvis** _error_ er _zero_ **og** _change-in-error_ er _possmall_ **så** er _force negsmall_
	- Repræsenterer hvor pendulet er vertikal (eller tæt på) og bevæger sig mod uret væk fra vertikal. Vi skal så pålægge en lille negativ kraft for at modvirke bevægelsen.
- **Hvis** _error_ er _poslarge_ **og** _change-in-error_ er _negsmall_ **så** er _force negsmall_
	- Repræsenterer situationen hvor pendulet er til venstre for vertikal og allerede på vej mod vertikal. Vi skal så pålægge en lille negativ kraft for at hjælpe den med at komme op.

De ovenstående situation, kan ses her
![[Pasted image 20261202100910.png]]

En regel er normalt sat op som følgende
**hvis** _premise/antecedent_ **så** _konsekvens/actions_

Vi ser på reglerne oppe over, at en _antecedent_ sagtens kan bestå af flere ting. Det samme gælder _consequent_.

Når vi kun har få regler, kan vi opsætte vores regelsæt i en tabel. Læg mærke til, at vi bruger _linguistic-numerical value_
![[Pasted image 20261202101328.png]]

Eftersom pendulet og hvordan man kontrollerer det har en bestemt symmetri, kan vi også se at vores regelsæt har en lignende symmetri.

Vi kan nu begynde at give vores _sproglige variable_ og _sproglige beskrivelser_ en hvis sammenhæng med tal, så vi kan vurdere hvilken tilstand pendulet er i ud fra dets vinkel.
Her introducerer vi **membership functions**
For error $e(t)$ har vi følgende
- Hvis $e(t)=-\pi/2$ så er membership function $\mu(-\pi/2)=0$, hvilket indikerer at vi er sikre på at $e(t)=-\pi/2$ _ikke_ er possmall.
- Hvis $e(t)=\pi/8$ så er membership function $\mu(\pi/8)=0.5$, hvilket indikerer at vi er halvt sikre på at $e(t)=\pi/8$ er _possmall_.

Og sådan kunne vi fortsætte. Det er op til designeren at lave ordenlige intervaller til variablene.
Til slut får man sin membership function, der kan se således ud
![[Pasted image 20261202101937.png]]

Dette gør man for alle sine _sproglige beskrivelser_ og _sproglige variable_ for at ende med at få et form for pyramide-landskab.

Det er vigtigt her at pointere, at membership functions _ikke behøver_ bestå af lige-benede trekanter. Her er nogle andre eksempler på hvrodan de kan se ud
![[Pasted image 20261202102110.png]]

Sættet af værdier der ligger inden for en bestemt sproglig beskrivelse (såsom _possmall_) kaldes for **fuzzy set**.

Hvis vi i stedet for de ovenstående **fuzzy** beskrivelser af hvor sikre vi er på at en værdi er en del af _fuzzy set_, bruger en _firkantet form_ kaldes dette **crisp**, og er ligesom et normalt matematisk interval $\pi/8 \leq e(t) \leq 3\pi/8$.
![[Pasted image 20261202102520.png]]

De vertikale kanter her kaldes _universe of discourse_, og er egentlig bare bredden af værdier som inputs og outputs kan have.

Så kan vi lave _membership functions_ for alle vores _sproglige beskrivelser_ af vores sproglige variable
![[Pasted image 20261202102905.png]]

**Fuzzification** er bare at tage en numerisk værdi for for eksemepl $e(t)$ og bruge den til at finde den numeriske værdi af en membership function. Eksempel:
$$\mu_{possmall}(e(t))=1,\quad e(t)=\pi/4$$
Vores _inference mechanism_ bruger nu disse _fuzzification_ værdier til at **matche**. Altså _bestemme hvilke(n) regler der gælder i en given situation_.
Typisk bruger den kun de regler, den er mest _sikker_ på gælder i en given sitation (altså hvor _sikkerheden_ af fuzzified værdier er højst).

> Men hvad nu, når vi har _to_ **antecedents** til en regel? Hvordan bestemmer vi hvorvidt reglen gælder?

Der er to måder at gøre dette på. Vi har en _membership function_ for hvorvidt vi er sikre på denne _antecedent_, $\mu_{antecedent}$
Tag eksemplet med _antecedent_: "error is zero" **og** "change-in-error is possmall".
I dette eksempel har $e(t)$ og $\frac d {dt} e(t)$ følgende værdier
$$e(t)=\pi/8 \Rightarrow \mu_{zero}(e(t))=0.5,\quad \frac d{dt} e(t)=\pi/32 \Rightarrow \mu_{possmall}\left(\frac d{dt} e(t)\right)=0.25$$

- **Metode 1:** _Minimum_ Vi vælger den mindste værdi $\mu_{antecedent}=\min\{0.5, 0.25\}=0.25$.
- **Metode 2:** _Product_ Vi finder produktet af de to membership værdier $\mu_{antecedent}=0.5\cdot 0.25=0.125$.
	- Vi lægger mærke til at $0<\mu \leq \min\{a,b\}$ for metode 2

Vi ser at begge metoder må føre til en _multi-dimensionel_ membership function for $\mu_{antecedent}$.
![[Pasted image 20261202104357.png]]

Vi siger, at en _regel er tændt_ (altså ved at bruge _matching_), hvis $\mu_{antecedent}>0$.
Altså kan der godt være flere regler tændt samtidig, som begge bruges til at konkludere hvordan systemet skal påvirkes.


Lad os kigge på reglen
**Hvis** error is zero **og** change-in-error is zero **så** er force zero.
Vi kalder den fremover for _regel 1_

Vi kan sige hvor sikker vi er på denne regle ved at bruge metode 1 fra ovenover
$$\mu_{antecedent_{(1)}}=\min\{0.25, 1\}=0.25$$
Konklusionen (altså kraft) som vi drager ud fra regel 1 er
$$\mu_{(1)}(u)=\min\{0.25, \mu_{zero}(u)\}$$
Denne membership function beskriver **implied fuzzy set** for regel 1. Læg mærke til at vi bruger $\mu_{zero}(u)$ der kommer af regel 1's consequent.
Grunden til at vi bruger minimum er _at vi ikke kan være mere sikker på vores consequent end vi kan være på vores antecedent_. Vi kan dog godt bruge produkt metoden eftersom resultatet af produkt-metoden er $0<\mu \leq \min\{a,b\}$.

![[Pasted image 20261202105804.png]]


Vi kigger nu på endnu en regel, der er tændt samtidig med regel 1. Denne bliver _regel 2_
**Hvis** error is zero **og** change-in-error is possmall **så** er force negsmall.
$$\mu_{antecedent_{(2)}}=\min\{0.75, 1\}=0.75$$
$$\mu_{(2)}=\min\{0.75, \mu_{negsmall}(u)\}$$
![[Pasted image 20261202110136.png]]

Vi ser at vi er _mere sikre på at regel 2 gælder_.

### Defuzzification

Defuzzification bruger de _implied fuzzy sets_ vi fandt via inference mechanism (se ovenover) for at finde det _mest sikre_ input til systemet (controller output).

Vi vil som sagt finde det _ene_ output vi vil producere. Vi kalder dette $u^{crisp}$.
Vi starter med at sætte alle vores _implied fuzzy sets_ op
![[Pasted image 20261202110509.png]]

Der er flere metoder til defuzzification. Vi kigger her på to
#### Combining recommendations (Center Of Gravity (COG))
Mest populær

Vi lader $b_i$ være _center af en membershipfunction_. For ovenstående implied fuzzy sets har vi
$$b_1=0.0,\quad b_2=-10$$
Vi lader 
$$\int \mu_{(i)}$$
være arealet under en membership function $\mu_{(i)}$.

Så får vi $u^{crisp}$ til at være
$$u^{crisp}=\frac {\sum_i b_i \int \mu_{(i)}} {\sum_i\int \mu_{(i)}}$$

Vi ser ud fra dette at nævneren _aldrig må være nul_. Dette betyder at vi skal have **en regel for alle situation vi kan komme i** om reglen så producerer et output andet end 0 eller ej.

Vi får så
![[Pasted image 20261202111253.png]]

En ulempe ved COG metoden er, at den aldrig kan gå til yderkanterne af outputtets membershp function. Herunder er en repræsentation af hvor langt metoden kan nå
![[Pasted image 20261202111402.png]]

Vi kan dog også bruge dette til vores fordel, ved at kunne skære minimum og maximum output af ved en bestemt værdi.

#### Center average
Vi kan bruge en meget lignende meetode til defuzzification, der hedder center average.
$$u^{crisp} = \frac {\sum_i b_i\mu_{antecedent_{(i)}}} {\sum_i \mu_{antecedent_{(i)}}}$$
Vi bruger her ikke formen af vores implied fuzzy sets, men kun deres center værdi og vores sikre vi er på dem.






---
#lecture 