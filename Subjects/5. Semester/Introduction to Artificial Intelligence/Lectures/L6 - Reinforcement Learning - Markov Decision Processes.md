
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

Miljøet giver _rewards_ som agenten forsøger at maximere over tid gennem valg af actions.
![[Pasted image 20261214111008.png]]

Til hvert tidsskridt $t$ modtager agenten en repræsentation af miljøets _state_
$$S_t\in\mathcal S$$
og på den basis tages en _action_
$$A_t\in\mathcal A(s)$$
Et tidsskridt senere, som en konsekvens af dens action modtager agenten en _reward_
$$R_{t+1}\in\mathcal R\subset \mathbb R$$
og er så i en ny state $S_{t+1}$.

Så giver agenten og MDP tilsammen en sekvens eller _trajectory_: $S_0,A_0,R_1,S_1,A_1,R_2,S_2,A_2,R_3,...$.

I _finitie_ MDP har sættene af states, actions, og rewards ($\mathcal S$, $\mathcal A$, og $\mathcal R$) alle et _afgrænset antal elementer_.
- I såfald har de tilfældige variable $



---
#lecture 