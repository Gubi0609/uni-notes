
---
**Date:** 2026-11-05

## Preparation

>[!TODO] HOMEWORK
>- [x] Chapter 6 of [[RLbook2020.pdf]]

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
Temporal Difference (TD) learning er en af de centrale ideer bag reinforcement learning.
- Er en kombination af Monte Carlo ideer og DP ideer.

Ligesom med Monte Carlo, kan TD lære direkte fra erfaring uden en model af miljøets dynamik
Ligeom DP _bootstrapper_ TD, hvilket vil sige at de opdaterer estimater til dels baseret på andre lærte estimater uden at vente på endeligt udfald.

Vi starter med at fokusere på _evaluation_ eller sagt med andre ord _prediction_.
- At esstimere value function $v_\pi$ for en given policy $\pi$.

For _control_ problemet, bruger DP, TD, og Monte Carlo alle en variation af GPI.
- Forskellen liggeer primært i deres tilgang til prediction problemmet.

### TD Prediction
Bruger _experience/erfaring_ ligesom Monte Carlo.
- Givet noget erfaring ved at følge en policy $\pi$ opdateres estimatet $V$ af $v_\pi$ for de states, der ikke er terminal, $S_t$, som opstår i den erfaring.
	- Groft sagt så venter Monte Carlo på at få return der følger efter besøget af state, og bruger så den return som et mål for $V(S_t)$. (se [[L7 - Reinforcement Learning - Dynamic Programming#Monte Carlo Prediction]])
	- Monte Carlo venter til slutningen af en episode for at inkrementere $V(S_t)$ (da $G_t$ først er kendt der), mens _TD metoder venter kun indtil næste tidsskridt før estimatet $V(S_t)$ inkrementeres_.

Den simpleste TD metode opdaterer sit estimat ved tiden $t+1$ ved at bruge den observerede reward $R_{t+1}$ og estimatet for $V(S_{t+1})$
$$V(S_t)\leftarrow V(S_t)+\alpha[R_{t+1}+\gamma V(S_{t+1})-V(S_t)]$$
med det samme når den går til $S_{t+1}$ og modtager $R_{t+1}$-
Denne TD metode kaldes **one-step TD** eller _TD(0)_.
Vi kan se TD(0) algoritmen herunder
![[Pasted image 20261217092022.png]]

Fordi TD(0) baserer dens opdatering på et eksisterende estimat, siger vi at det er en _bootstrapping method_ ligesom DP.

Vi ser her et backup diagram af TD(0)
![[Pasted image 20261217092400.png]]

Både TD og Monte Carlo er _sample updates_ fordi de involverer at kigge fremad på en sample efterfølgende state (eller state-action par) og bruger værdien af efterfølgeren og reward langs vejen til at udregne backed-up value og derfra opdatere value af den original state (eller state-action par).
- _Sample updates_ er anderledes fra expected updates som DP bruger, idet de er baseret på en _enkel efterfølger_ i stedet for en komplet distribution af alle mulige efterfølgere.

Vi lægger mærke til at udtrykket i parantes i ovenstående algoritme er en form for forskel eller error mellem den estimerede værdi af $S_t$ og det bedre estimat $R_{t+1}+\gamma V(S_{t+1})$. Vi kalder denne størrelse **TD error** og den opstår i flere formater i reinforement learning
$$\delta_t\overset \cdot = R_{t+1}+\gamma V(S_{t+1})-V(S_t)$$
Fordi TD error udregnes med den næste state og den næste reward, er den faktisk først tilgengælig efter ét tidsskridt senere.
- Altså er $\delta_t$ tilgengælig ved tidsskridt $t+1$.

Det skal også pointeres at hvis arrayet $V$ ikke ændres i løbet af en episode (som det jo ikke gør ved Monte Carlo), så kan Monte Carlo fejlen beskrives som en sum af TD errors
$$\begin{align}
G_t-V(S_t)&=R_{t+1}+\gamma G_{t+1}-V(S_t)+\gamma V(S_{t+1})-\gamma V(S_{t+1}) \\
&= \delta_t+\gamma(G_{t+1}-V(S_{t+1})) \\
&= \delta_t+\gamma \delta_{t+1}+\gamma^2(G_{t+2}-V(S_{t+2})) \\
&= ... \\
&= \sum_{k=t}^{T-1}\gamma^{k-t}\delta_k
\end{align}$$
For den fulde udledning se [[RLbook2020.pdf#page=143]].
Ovenstående identetitet er ikke præcis hvis $V$ opdateres i løbet af en episode (som for eksempel ved TD(0)), men hvis step-size er lille nok, så holder det approksimativt.
Genneraliseringer af denne identitet spiller en vigtig rolle i teorierne og algoritmerne af TD learning.

### Advantages of TD Prediction Methods
TD metoder har en fordel over DP fordi de ikke kræver en model af miljøet, af dets rewards og next-state sandsynligheds fordeling.

TD metoder har en fordel over Monte Carlo idet de er naturligt implementerert på en online, fult inkrementel måde.
- Ved Monte Carlo må man vente til episoden er slut, da man først kender return der, men med TD opdateres estimatet langs vejen (vi skal kun vente ét tidsskridt).

Det er bevist at TD(0) konvergerer mod $v_\pi$ for en hver fastsat policy $\pi$, _så længe step-size parametren er lille nok_.

Det er ikke matematisk bevist, men observeres ofte at TD konvergerer hurtigere end constant-$\alpha$ Monte Carlo.
Det kan ses på dette eksempel også
![[Pasted image 20261217094546.png|715]]

### Optimality of TD(0)
Hvis vi kun har et bestemt antal erfaring for eksempel 10 episoder, eller 100 tidsskridt, så ville en normal tilgang ved inkremental læring være at _præsentere erfaringen gang på gang indtil metoden konvergerer på et svar_.
- Givet en approksimativ value function $V$, udregnes inkrementeringerne ([[#TD Prediction]]) for hvert tidsskridt $t$ hvor en ikke-terminal state er besøgt, _men value functionen ændres kun én gang_ af summen af alle inkrementeringerne.
- Efter dette processeres alt den tilgængelige erfaring igen med den nye value function for at producere nye inkrementeringer, og sådan fortsætter det indtil værdien konvergerer.
- Dette kaldes **batch updating** fordi opdateringerne kun laves efter at have processeret hver komplette _batch_ af trænings data.

Under batch updating konvergerer TD(0) deterministisk mod et enkelt svar uanset hvad step-size parametren $\alpha$ er, _så længe $\alpha$ er tilpas lille_.
- Constant-$\alpha$ MC konvergerer også under de samme forhold til et deterministisk svar, _men ikke det samme svar_-

Batch MC finder altid estimater der _minimerer mean square error_ på træningsdataen
Batch TD(0) finder altider estimater der _ville være præcist rigtige for **maximum-likelihood** model_ af Markov processen.

### Sarsa: On-policy TD Control
Vi følger som sædvanligt mønsteret fra GPI, denne gang bruger vi bare TD metoder til evaluation delen.

Ligesom med Monte Carlo skal vi balancere exploration og exploitation, og vi lander igen i de to kategorier **On-policy** og **off-policy** (se [[L7 - Reinforcement Learning - Dynamic Programming#Monte Carlo Control _without Exploring Starts_|Monte Carlo Control without ES]]).
Vi kigger først på en _on-policy TD_ metode.

Vi starter med at skulle lære en _action-value_ function $q_ \pi(s,a)$ for den nuværende behaviour policy $\pi$ og for alle states $s$ og actions $a$.
- Vi kan gøre dette på næsten samme måde som vi lige har brugt til at lære $v_\pi$.

En episode består af en skiftende sekvens af sates, actions, og rewards
![[Pasted image 20261217101244.png]]

Før kiggede vi på skfit fra state til state, nu kigger vi på skift fra state-action par til state-action par og at lære values af state-action par.
- Formelt set er disse processer ens idet de begge er Markov kæder med en reward process.
- Teorien om konvergering af state-values under TD(0) gælder også her
$$Q(S_t,A_t)\leftarrow Q(S_t, A_t)+\alpha [R_{t+1}+\gamma Q(S_{t+1}, A_{t+1}) - Q(S_t,A-t)]$$
Denne opdatering gøres efter hver skift fra en ikke-terminal state $S_t$
Hvis $S_{t+1}$ er en terminal er $Q(S_{t+1},A_{t+1})\overset \cdot = 0$.

Vi lægger så mærke til den sekvens vi kigger på $(S_t, A_t, R_{t+1}, S_{t+1}, A_{t+1})$, som giver navnet **SARSA**.

Backup diagrammet kan ses her
![[Pasted image 20261217101522.png]]
Læg mærke til at vi før kiggede på states i backup diagrammet, og nu kigger vi på state-action par.

Som for alle on-policy metoder estimerer vi konstant $q_\pi$ for behaviour policy $\pi$ og opdaterer samtidig $\pi$ mod _greedines_ i henhold til $q_\pi$.

Man kan bruge både $\varepsilon$-greedy og $\varepsilon$-soft policies til SARSA.

SARSA er garanteret at konvergere til en optimal policy og action-values under de sædvanlige antagelser om step size, så længe state-action par er besøgt et uendeligt antal gange og policy konvergerer i limit mod en greedy policy (hvilket kan garanteres med $\varepsilon$-greedy).

Herunder ses pseudo kode for SARSA
![[Pasted image 20261217102020.png]]

### Q-learning: Off-policy TD control
Q-learning er en off-policy metode for TD control
$$Q(S_t,A_t)\leftarrow Q(S_t, A_t)+\alpha[R_{t+1}+\gamma \underset a \max Q(S_{t+1}, a)- Q(S_t, A_t)]$$
I dette tilfælde vil den lærte action-value function $Q$ direkte approksimere $q_*$ uanset af hvilken policy der følges.
- Policy har stadig en effekt i det den bestemmer hvilke state-action par der besøges og opdateres.
- Alt der skal til for at garantere konvergering er at alle state-action par hele tiden bliver besøgt og opdateret.

Q-learning algoritmen vises her
![[Pasted image 20261217102349.png]]

Backup diagrammet ses her
![[Pasted image 20261217102530.png]]

### Expected SARSA
Vi forestiller en algoritmer der er ligesom Q-learning, men i stedet for at bruge max over det næste state-action par, bruger vi _expected value_ og tager højde for hvor sandsynlig hver action er under den nuværende policy.
Denne algoritme har følgende update rule
$$\begin{align}
Q(S_t, A_t) &\leftarrow Q(S_t, A_t) + \alpha [R_{t+1} + \gamma \mathbb E_\pi[Q(S_{t+1},A_{t+1})\, | \, S_{t+1}]-Q(S_t, A_t)] \\
&=Q(S_t,A_t)+\alpha[R_{t+1}+\gamma \sum_a \pi(a\,|\, S_{t+1})Q(S_{t+1},a)-Q(S_t,A_t)]
\end{align}$$
Ellers følges skemaet fra Q-learning.
Givet en næste state $S_{t+1}$ bevæger denn algoritme sige _deterministisk_ i samme retnign som SARSA bevæger sig _in expectation_ og hedder derfor **Expected SARSA**.

Backup diagrammet ses her
![[Pasted image 20261217103210.png]]

Expected SARSA er mere kompleks end SARSA, men eliminerer tilgengæld variansen der er på grund af tilfældigt valg af $A_{t+1}$.

### Maximization Bias and Double Learning
I alle de eksempler vi har kigget på indtil videre har _max_ været en del på en eller anden måde.
- For Q-learning indgik max direkte i valget
- For SARSA og Expected SARSA var max en del af epsilon-greedy.
- _Dette kan føre til en signifikant positivt bias_. Dette kaldes **maximization bias**

For dette eksempel er det en dårlig ide at vælge at gå til venstre. På trods af dette går der lang tid før vores Q-learning algoritme lærer dette. Det er på grund af _maximization bias_
![[Pasted image 20261217104018.png]]

Lad os forestille os et bandit problem hvor vi har et usikkert estimat af values af hver action, som vi har fået gennem sample averages af rewards modtaget på alle valg af hver action.
- Der vil så være et positivt maximization bias hvis vi bruger maximum af estimaterne som et estimat for den maxmimum værdi af de sande values.

En måde at se dette problem er at det er fordi vi bruger de samme samples (valg) til både at bestemme maximizing action og til at bestemme dens value.
- Hvis vi nu delte samples op i to sæt og brugte dem til at lære to uafhængige estimater, som vi kalder $Q_1(a)$ og $Q_2(a)$. Begge to er et estimat af den sande værdi $q(a)$ for alle actions $a\in \mathcal A$.

Vi kunne så bruge et estimat ($Q_1$) til at bestemme maximizing action $A^*=\underset a \max Q_1(a)$ og den anden ($Q_2)$ til at give et estimat på dens værdi $Q_2(A^*)=Q_2(\underset a \max Q_1(a))$.
- Så vil dette estimat være unbiased, idet $\mathbb E[Q_2(A^*)]=q(A^*)$.
- Dette er ideen bag **double learning**

Selvom vi lærer to estimater er kun det ene af dem opdateret på hver sample.

_Double learning_ algoritmen for Q-learning hedder **Double Q-learning**.
Herunder ses algoritmen
![[Pasted image 20261217104845.png]]

Det er denne algoritme der er brugt i ovenstående graf.

### Games, Afterstates, and Other Special Cases
Hvis vi foreksempel spiller mod en modstander, kunne det være praktisk at tage højde for hvad modstanderen spiller baseret på vores træk. Vi kalder denne form for at _kigge på states efter nuværende state_ for **afterstate** og man kan fra disse udregne **aftestate value functions**.





---
#lecture 