
---
**Date:** 2026-10-01

## Preparation

>[!TODO] HOMEWORK
>- [ ] Chapter 1 - 2 in [[RLbook2020.pdf]]

> [!DANGER] EXERCISES
> - [ ] 

---
# Relevant documents
[[2026-10-01 - Reinforcement Learning 1 - Bandits.pdf]]

# Topics


# Notes

Reinforcement learning er en _computational_ tilgang til at lære fra ens miljø og interaktioner.
- Vi vil gerne maximere en numerisk _reward_

_Markov decision processes_ kommer fra _optimal control_ og er incompletely-known
- Indeholder _state_, _action_, og _goal_

En _learning agent_ skal kunne sanse sin _state_ til en hvis grad, og skal kunne tage _actions_ for at påvirke den state.
- Skal også have et eller flere _goal(s)_

Reinforcement learnign er anderledes fra supervised learning, i det supervised learning gør brug af et træningssæt med _merkater_ sat på af en _external supervisor_.
- Reinforcement learning lærer agenten selv hvad der er rigtigt og forkert
- I nogle situationer er det svært at have eksempler på korrekte svar i alle situationer. Her er reinforcement learning godt, da agenten selv lærer ved at udforske miljøet

Et af problemerne der kan opstå ved reinforcement learning er _balancen mellem exploitation og exploration_.
- En agent vil gerne maximere sin reward. For at gøre dette, skal den _tage de bedste valg_ (**Exploitation**)
- For at vide hvad de bedste valg er, skal agenten udforske andre muligheder for actions (**Exploration**)
- Der må altså være en balance, hvor man samtidig undersøger om der er bedre valg, samt udnytter de valg man i forvejen ved er gode.





---
#lecture 