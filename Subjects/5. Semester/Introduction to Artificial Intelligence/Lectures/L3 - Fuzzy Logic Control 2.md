
---
**Date:** 2026-09-17

## Preparation

>[!TODO] HOMEWORK
>- [ ] Sections 2.1 - 2.2 in [[Passino - FLC.pdf|Fuzzy Control]]

> [!DANGER] EXERCISES
> - [ ] 

---
# Relevant documents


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

Vi skal nu beslutte hvad __


---
#lecture 