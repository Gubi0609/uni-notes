
---
**Date:** 2026-12-04

## Preparation

>[!TODO] HOMEWORK
>- [ ] 

> [!DANGER] EXERCISES
> - [ ] 

---
# Relevant documents
[[Agenda lecture 12.pdf]]
[[Lektion 12 slides.pdf]]
[[Solutions lecture 12 v2.pdf]]

# Topics


# Notes

# ANOVA 2 - 2 faktor variansanalyse

> Hver population karakterieseres ved to _kategorier/faktorer_.
- E.g. en måling har en nationalitet og en alder der definerer den.
- Vi får så en 2D tabel

| Faktor A \ Faktor B | $j=1$ | $j=2$ | $...$ | $j=b$ |
| ------------------- | ----- | ----- | ----- | ----- |
| $i=1$               | n obs | n obs | ...   | ...   |
| $i=2$               | ...   | ...   | ...   | ...   |
| $...$               | ...   | ...   | n obs | ...   |
| $i=a$               | ...   | ...   | ...   | ...   |

**Antagelser**
$$X_{ijk}\sim N(\mu_{ij}, \sigma^2)$$
hvor $i$ er faktor a _level_, $j$ er faktor b _level_, og $k$ er _observationsindeks_ (\#obs). Variansen $\sigma^2$ er _konstant_.

Vi laver modelcheck på vores model
$$X_{ijk}\sim N(\mu_{ij}, \sigma^2),\quad k=1,..., n$$

Total antal observationer $N$ må så være
$$N=a\cdot b \cdot n$$

Middelværdien for hver population ($\mu_{ij})$ kan bruges til en _overall mean_
$$\mu_{ij}=\


---
#lecture 