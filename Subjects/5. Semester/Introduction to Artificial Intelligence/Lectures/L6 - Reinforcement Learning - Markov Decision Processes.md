
---
**Date:** 2026-10-07

## Preparation

>[!TODO] HOMEWORK
>- [ ] Chapter 3 - 4 in [[RLbook2020.pdf]]

> [!DANGER] EXERCISES
> - [ ] 

---
# Relevant documents
[[2026-10-07 - Reinforcement Learning 2 - MDPs.pdf]]

# Topics


# Notes

## Finite Markov Decision Processes (finite MDPs)
Er en klassisk formalisering af _sequential decision making_ hvor actions ikke kun påvirker en hurtig reward men også efterfølgende situationer eller states (og gennem disse, fremtidige rewards).
- Altså indeholder MDPs _delayed reward_ og en nødvendighed at bytte hurtig og delayed reward.

I modsætning til [[L5 - Reinforcement Learning Bandits#k-armed bandits|bandits]] estimerer vi ikke kun en value $q_*(a)$ for hver action, men en value $q_*(s,a)$ for hver _state action par_.
Vi estimerer også værdien $v_*(s)$ af _hver state_ givet en optimal action.
- State-afhængige størrelser er _essentielle_ til at præcist kunne tildele credit for langtidsvarende konsekvenser til individuelle actions.

### The Agent-Environment Interface
Den der lærer er _Agenten_. Alt det der ikke er agenten er _Miljøet_, hvilket er det agenten interagerer med.





---
#lecture 