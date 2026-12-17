
---
**Date:** 2026-11-05

## Preparation

>[!TODO] HOMEWORK
>- [ ] Chapter 6 of [[RLbook2020.pdf]]

> [!DANGER] EXERCISES
> - [ ] 

---
# Relevant documents
[[2026-11-05 - Reinforcement Learning 6 - Temporal Difference.pdf]]

# Topics


# Notes
**Importance Sampling Intuition**
Vi antager at $f(x)$ er virkelig svær eller umilig at udregne, men vi kan nemt udregne $g(x)$. Vi kender ratioen mellem $f$ og $g$.
Hvis $f$ og $g$ altid er positive, can vi udregne $f(x)$ som
$$f(x)=f(x)\frac {g(x)}{g(x)}=\frac {f(x)}{g(x)}g(x)$$
Ligesom hvis vi nu ved hvor hurtigt jeg løber i forhold til underviseren, kan _jeg_ løbe 5km og på den måde kan vi estimere hvor hurtigt underviseren kan løbe samme distance.
Se også [[L7 - Reinforcement Learning - Dynamic Programming#Off-policy Prediction via Importance Sampling]]

## Temporal-Difference Learning
Temporal Difference (TD) learning er 


---
#lecture 