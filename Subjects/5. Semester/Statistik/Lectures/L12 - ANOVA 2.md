
---
**Date:** 2026-12-04

## Preparation

>[!TODO] HOMEWORK
>- [ ] 

> [!DANGER] EXERCISES
> - [ ] 14.3.1, 14.3.2, 14.3.3a-d, 14.3.7

---
# Relevant documents
[[Agenda lecture 12.pdf]]
[[Lektion 12 slides.pdf]]
[[Solutions lecture 12 v2.pdf]]

# Topics
[[ANOVA 2 - 2 faktor variansanalyse]]

# Notes

![[Pasted image 20261204100605.png]]

- a.
Eftersom vi har vores data i en 2D tabel, har vi ANOVA 2.

ANOVA 2 har tre hypotese kategorier, som er følgende:
**Hypotese for A**
Hvor A er _Glass type_
$$H_{0,A}:\quad \text{alle } \tau_i=0\rightarrow \quad \forall \tau_i=0$$
$$H_{1,A}:\quad \text{mindst en } \tau_i\neq 0\rightarrow\quad \exists \tau_i\neq 0$$
Hvis $H_{0,A}$ accepteres, har glass type _ingen indflydelse_ på lysstyrken af en fjernsyns tube (målt som strøm).

**Hypotese for B**
Hvor B er _Phosphor type_
$$H_{0,B}:\quad \forall \beta_j=0$$
$$H_{1,B}:\quad \exists\beta_j\neq0$$
Hvis $H_{0,B}$ accepteres, har phosphor type _ingen indflydelse_ på lysstyrken af en fjernsyns tube (målt som strøm).

**Hypotese for systematisk interaktion**
$$H_{0,int}:\quad \forall \gamma_{ij}=0$$
$$H_{1, int}\quad \exists \gamma_{ij}\neq 0$$
Hvis $H_{0,int}$ accepteres, kan vi fjerne $\gamma_{ij}$ fra vores udregninger og gøre det hele meget mere simpelt.

- b.
![[Pasted image 20261204102759.png]]

`Prob>F` må være p-værdien...
Standard for en lille p-værdi er 5%.

Eftersom $p_\beta=0.0044<0.05$ forkaster vi $H_{0,B}$
Eftersom $p_\tau=0<0.05$ forkaster vi $H_{0,A}$
Eftersom $p_{INT} =0.3178>0.05$ accepterer vi $H_{0,INT}$

Eftersom både $H_{0,A}$ og $H_{0,B}$ _forkastes_, betyder det at **både glass og phosphor type har en indlydelse** på lysstyrken af en fjernsyns (målt i strøm).
Eftersom $H_{0,INT}$ accepteres, betyder det at interactionen af de to ikke har nogen indflydelse.

- c.
![[Pasted image 20261204104556.png]]

![[Pasted image 20261204100618.png]]


![[Pasted image 20261204100638.png]]
![[Pasted image 20261204100712.png]]


![[Pasted image 20261204100731.png]]



---
#lecture 