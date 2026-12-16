
---
**Date:** 2026-10-01

## Preparation

>[!TODO] HOMEWORK
>- [x] Chapter 1 - 2 in [[RLbook2020.pdf]]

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

For at opnå et goal, er det ofte nødvendigt med _subgoals_.
- For at få morgenmad for eksempel, skal man først have en skål, så en ske, så havregryn, så mælk. Så skal man vurdere om man kan bære det hele et sted hen, eller om man skal lave det ved køkkenbordet. Så skal man lave det, og så videre og så videre....

En agent lærer på baggrund af tidligere erfaring, og tager valg baseret på dette. Men det er ikke altid muligt at forudse alt hvad ens handling vil medføre (der kunne for eksempel slå et lyn ned i agenten, og bum, så er han død...). Derfor er det vigtigt at agenten stadigvæk er opmærksom på dens omgivelser og er klar til at agere på disse.

Udover en agent og miljøet er der _fire subelementer_ af reinforcement learning, der er vigtige at have med
- En **policy**: Definerer hvordan agenten skal opføre sig på et givent tidspunkt.
	- Mapping fra state til action
	- Kan være en simpel funktion, et lookup table, eller noget der kræver en del computer kraft (e.g. søgning).
	- Er generelt set _stokastisk_ idet den giver _sandsynligheder_ for hver action
- Et **reward signal**: Definerer mål for et reinforcement learning problem.
	- Til hvert tidsstep sender systemet en numerisk værdi til agenten. Dette er dens _reward_
	- Agentens eneste mål er at maximere dens reward over tid.
	- Reward signalet definerer altså hvad der er godt og skidt at gøre
- En **value function**: I modsætning til reward, som siger hvad der er godt i øjeblikket, bruges value function til at sige hvad der er _godt i det lange løb_.
	- Groft sagt; _value af en state_ er den _totale reward_ som agenten kan forvente at samle i fremtiden, hvis den starter fra den state.
	- En state kan for eksempel godt have en lav _immediate reward_, men have _høj value_ fordi states der kommer efter har en høj reward.
- Valgfrit, en **model** af miljøet: Bruges til at efterligne miljøet og forstå hvordan miljøet vil opføre sig.
	- Modeller bruges til _planlægning_. Altså at beslutte en kurs/retning ved at overveje fremtidige situationer før de faktisk opleves.

_Values_ er det der er vigtigst for os, da de kan maximere rewards _i det lange løb_.
- Values kan dog godt være svære at finde, da de i modsætning til rewards ikke bliver givet direkte af miljøet. Vi må altså _selv udregne dem_ ved at justere over tid ud fra agentens handlinger.

Reinforcement learning, der gør brug af modeller kaldes _model-based methods_.
Hvis ingen model bruges er det _model-free methods_.
- Model-free er nærmest der modsatte af planning, da man blot gør brug af _trial-and-error_

En **state** fortæller basalt set agenten _hvordan miljøet er på et givet tidspunkt_.

**Policies** som får størst _reward_ (samt _tilfældige variationer af dem_) bliver overbragt til _næste generation_ af poilcies, og processen gentages.
- Dette kaldes **evolutionary methods**
- Hvis det er "nemt" at finde gode policies, så bliver evolutionary methods bedre.
- Evolutionary methods har _fordel_ i miljøer hvor agenten _ikke_ kan sanse _complete state_ af miljøet
- _Lærer ikke_ mens de interagerer med miljøet, så bogen fokuserer ikke rigtig på dem.
- Kører med den samme policy mange gange og bruger sandsynlighed for at nå sit mål til at justere og vælge næste policy.

Hvis den nuværende state er $S_t$ og den næste state er $S_{t+1}$, kan _value af nuværende state_ $V(S_t)$ skrives
$$V(S_t)\leftarrow V(S_t)+\alpha\left[V(S_{t+1})-V(S_t)\right]$$
hvor $\alpha$ er en lille positiv brøk kaldet _step-size parameter_ som påvirker _learning rate_.
Ovenstående er et eksempel på **temporal difference** learning
- Hedder temporal difference, fordi Value af en state opdateres på baggrund af _forskellen_ $V(S_{t+1})-V(S_t)$.

**Value functions** vurderer individuelle states. _Evolutionary methods_ vurderer helheden af alle spil med en policy, og states der aldrig nåes, bliver altså også taget med i betragtning :(

Den mest betydningsfulde _forskel_ mellem reinforcement learning og andre typer at lære, er at det bruger trænings information til at _evaluere_ actions, i stedet for at man _instruerer_ ved at give korrekte actions.
- Supervised learning er et eksempel på instructive learning

_nonassociative_ betyder at den bedste handling ikke er afhængig af situationen.
- _associative_ er det omvendte...

## k-armed bandits
Et _k-armed bandit_ problem er et hvor man har $k$ antal arme man kan trække i, som returnerer en reward baseret på en sandsynlighedsfunktion. Det er så agentens opgave at finde den bedste arm. _Altså den arm med højest value_.
Dette kan opstilles som følgende ligning
$$q_*(a)\overset \cdot =\mathbb E[R_t|A_t=a]$$
hvor $t$ er et givent tidspunkt, $A_t$ er den _action_ taget på det givne tidspunkt, $R_t$ er den reward man får fra sin action, $\mathbb E$ er _expected/expectation_, og $q_*(a)$ er _value_ af en arbitrer action $a$. Alt i alt viser ligningen _expected reward givet at $a$ er valgt_.

Man kender selvfølgelig ikke value for hver arm i forvejen, men man har måske et estimat. Dette _estimat_ skrives $Q_t(a)$, og er altså _estimatet på et givent tidspunkt_. Vi vil gerne have at $Q_t(a)$ er _tæt på_ $q_*(a)$.

Hvis man opretholder estimater for hvert tidsskridt og for hver arm, er der et estimat der er _bedst_. Dette er det **greedy** valg.
- Vælger man dettte siges det at man **exploiter** udfra nuværende viden.
- Hvis man vælger en _nongreedy_ action kaldes det **exploring**, fordi man udforsker om en anden arm måske kunne ende med at have et bedre estimat end den nuværende bedste.

Man skal altså både exploite og explore, for at _optimere ens reward over tid_. Det kræver derfor en form for balance, at vælge hvornår man burde det ene og det andet.

### Action-value Methods
En metode til at estimere _values af actions_ og til at _bruge estimaterne_ til at tage action selections decisions.

Den sande værdi af en action er _mean reward_ når den action tages. Det kan udregnes via
$$Q_t(a)\overset \cdot = \frac {\text{sum of rewards when } a \text{ taken prior to } t}{\text{number of times } a \text{ taken prior to } t} = \frac {\sum_{i=1}^{t-1} R_i\cdot \mathbb 1_{A_i=a}}{\sum_{i=1}^{t-1} \mathbb 1_{A_i=a}}$$
Hvor $\mathbb 1_{predicate}$ er den _tilfældige variabel_, der er $1$ hvis predicate er True, og $0$ hvis false. Husk at $R_i$ er _reward_ og $A_t$ er _action_.
Hvis nævneren er nul, defineres $Q_t(a)$ i stedet som en default værdi, e.g. $0$.
- Som tælleren går mod uendelig, vil $Q_t(a)$ konvergere mod $q_*(a)$. 
- Dette kaldes **sample-average** method til at estimate action values.

Hvis man så vælger _greedily_ ud fra $Q_t(a)$ kan det findes ved at tage den højeste værdi af $a$ i $Q_t(a)$
$$A_t=\underset a\max Q_t(a)$$
Men dette vælger _altid greedy_ og bruger ikke tid på at udforske om et andet valg ville være bedre.
En bedre mulighed ville være en metode der er _near-greedy_. Et eksempel på dette er $\varepsilon$-greedy (**epsilon-greedy**).
- Man vælger så den _greedy action_ $\varepsilon$ af gangene, hvor $0\leq \varepsilon \leq 1$.

Her ses en graf af hvordan forskellige epsilon værdier klarede sig på en 10-armed bandit test case
![[Pasted image 20261211151027.png|506]]


I ovenstående eksempel har outputtet fra hver bandit en _hvis tilfældighed_ idet outputtet er baseret på en normalfordeling. _Hvis outputtet for hver bandit var konstant_ ville man kende den bandits _sande værdi efter første gang_, og en **greedy** metode ville så måske være **bedre**.

### Incremental Implementation
Ovenstående metode til at udregne $Q_t(a)$ kræver en del computer kraft idet den skal omregnes for hvert tidsskridt. Mon der er en nemmere metode, som bruger _constant memory_ og _constant_ per-time-step _computation_?

Hvis vi starter med at fokusere på én action
$$Q_n\overset \cdot = \frac {R_1+R_2+...+R_{n-1}}{n-1}$$
hvor $R_i$ er _reward_ efter den _i'ende_ gang vi vælger denne action. $Q_n$ er estimatet for dens _action value_ efter den action er blevet valgt 
$n-1$ gange.

Vi kan så udregne reward for næste tidsskridt $Q_{n+1}$ som [[RLbook2020.pdf#page=53|se bog]]
$$Q_{n+1}=Q_n+\frac 1 n \left[R_n-Q_n\right]$$
For $n=1$ bliver det så $Q_2=R_1$ for en arbitrær $Q_1$.
Dette fremkommer åbenbart mange gange i bogen, og den generelle form er 
$$NewEstimate\leftarrow OldEstimate + StepSize[Target-OldEstimate]$$
og $[Target - OldEstimate]$ kan generaliseres til at være en _error_ i estimatet.
Det er også vigtigt lige at sige, at generelt set er _step-size_ ikke $1/n$ som ses her, men i stedet $\alpha$.

Nedenfor ses pseduo kode for en bandit algoritme der tager $\varepsilon$-greedy valg
![[Pasted image 20261211152542.png]]

### Tracking a Nonstationary Problem
Ovenstående metoder er godt hvis vi har _stationary bandit problems_, hvilket vil sige at _reward probabilities ikke ændres over tid_.
- Dette er dog ikke altid tilfældet i reinforcement learning, idet mange af problemerne er _nonstationary_.

Når man har nonstationary problemer, giver det mere mening at give _større vægt til nyere rewards en ældre_.
- Den mest populære metode til dette er at bruge en _konstant step-size parameter_ $\alpha$.
$$Q_{n+1}=Q_n+\alpha[R_n-Q_n]$$
hvor $\alpha \in [0,1]$ er _konstant_. [[RLbook2020.pdf#page=54|se bogen]] for forklaring på hvordan dette fører til vægtet new rewards.
Dette kaldes **weighted average**.

Nogle gange er det godt at _variere i step-size_ som vi forksempel så før med [[#Incremental Implementation]], hvor $\alpha_n(a)=1/n$.  I det forrige tilfælde ville værdien $Q_{n+1}$ jo konvergere mod den sande værdi.
- Konvergering er dog ikke altid garanteren for alle valg af sekvensen $\{\alpha_n(a)\}$.
- Vi kan _garantere konvergering_ med sandsynlighed på 1 ved brug af følgende to regler
$$\sum_{n=1}^\infty \alpha_n(a)=\infty \quad \text{ and }\quad \sum_{n=1}^\infty \alpha_n^2(a)<\infty$$
Den første regel garanterer at _skridtene er store nok_ til med tiden at overkomme start betingelser eller tilfældighed.
Den anden regel garanterer at _skridtene med tiden bliver små_ nok til at garantere konvergering.
- For sample-average case [[#Incremental Implementation]] gælder begge regler
- For konstant step size $\alpha$ gælder kun den første regel.

### Optimistic Initial Values
De metoder vi har kigget på indtil videre er afhægngige af et _start gæt på action-value_ $Q_1(a)$. Dette kaldes **biased*.
- Godt nok bliver påvirkelsen af vores start gæt mindre desto længere tid der går, men det er stadigvæk til stede.
	- Man kan bruge dette til ens fordel ved for eksempel at sætte et højt/optimistisk start gæt, for at få mere _exploration_.
		- Kaldes **Optimistic initial values**
		- Bedst til _stationary problems_ og ikke så meget til nonstationary, fordi den ekstra exploration er midleritidig og ligger i starten, mens nonstationary problems kan ændre sig med tiden og kræve mere exploration.

Her ses et eksempel hvor et højt start-gæt sammenlignes med et lavt startgæt for 10-armed bandit test
![[Pasted image 20261213091119.png]]


### Upper-Confidence-Bound Action Selection (UCB)
$\varepsilon$-greedy metoden er en near-greedy metode, der vælger den greedy action det meste af tiden, men også vælger en non-greedy action en gang i mellem. Den vælger dog ikke baseret på hver sandsynligt det er at det non-greedy valg vil føre til et nyt bedste valg, men bare tilfældigt i stedet. _Ville det ikke være bedre, hvis man kunne vælge baseret på potentiallet for at være optimalt_ hvor man tager højde for både _usikkerhed_ og _hvor tæt estimatet er på at være maximal_.
$$A_t\overset \cdot = \underset a \max \left[Q_t(a)+c\sqrt{\frac {\ln t}{N_t(a)}} \right]$$
hvor $N_t(a)$ er _number of times that action $a$ has been selected prior to time $t$_, og $c>0$ kontrollerer _degree of exploration_.
Hvis $N_t(a)=0$, så er $a$ antaget at være en _maximizing action_.
- Kvadratrods-leddet er en _måling af usikkerhed_ eller _varians i estimatet af_ $a$'s værdi.
- At man tager max fungerer som _upper bound_ på den mulige sande værdi af action $a$
- $c$ er _confidence level_

Hver gang $a$ vælges, bliver usikkerheden formindsket.
- Hver gang $a$ _ikke vælges_ bliver usikkerheden større
- Se at når $a$ vælges stiger $N_t(a)$ (nævneren), mens når den ikke vælges, stiger $\ln t$ (tælleren)


Herunder ses hvordan UCB ser ud i forhold til $\varepsilon$-greedy
![[Pasted image 20261213095450.png]]

_UCB kan godt være sværer at udvide til andre tilfælde end k-armed bandits end epsilon-greedy er_

### Gradient Bandit Algorithms
I stedet for at estimere action-values, kan vi tage en anden mulighed; en _numerical preference_ for hver action $a$, som vi skriver 
$H_t(a)\in\mathbb R$.
- Desto større preference, desto mere tages den action.
- Preference har ingen betydning ift reward.
	- Kun den relative preference af en action over en anden er relevant.

Action probabilities bestemmes ved at bruge _soft-max distribution_ (Gibbs eller Boltzmann distribution)
$$\text{Pr}\{A_t = a\}\overset \cdot = \frac {e^{H_t(a)}}{\sum_{b=1}^k e^{H_t(b)}}\overset \cdot = \pi_t(a)$$
hvor $\pi_t(a)$ er _sandsynlighed for at tage action $a$ på tidspunkt $t$_.
- Til at starte med er alle preferencer den samme ($H_1(a)=0$) så alle er lige sandsynlige at vælge.

For hvert tidsskridt, når man vælger action $A_t$ og får reward $R_t$ opdateres preferences via
$$H_{t+1}(A_t)\overset \cdot = H_t(A_t)+\alpha(R_t-\bar R_t)(1-\pi_t(A_t))$$
og
$$H_{t+1}(a)\overset \cdot = H_t(a)-\alpha(R_t-\bar R_t)\pi_t(a),\quad \forall a\neq A_t$$
hvor $\alpha >0$ er en step-size parameter og $\bar R_t\in \mathbb R$ er _average af rewards op til, men ikke inklusiv tidspunktet $t$_.
- $\bar R_t$ er en form for baseline, som vi sammenligner med.
	- Hvis nuværende reward er højere end $\bar R_t$ bliver sandsynligheden for at tage action $A_t$ større i fremtiden
	- De actions der ikke bliver taget rykker i modsat retning


Herunder ses resultat fra gradient bandit algorithm med og uden en baseline på $\bar R_t\neq 0$.
![[Pasted image 20261214105009.png]]

### Associative Search (Contectual Bandits)
Indtil videre har vi bare kigget på situationer hvor der ikke er nogen grund til at associere forskellige actiosn med forskellige situationer. Dette kaldes _nonassociative tasks_.
- I disse tilfædle prøver man enten at lære den bedste acvtion (stationary) eller tracke den bedste action idet den ændrer sig over tid (nonstationary)

Generelt set i reinforcement learning er der _mere end en situation_ og _målet er at lære en **policy**_.
- En policy er en _mapping fra situation til actions som er bedst_ i disse situationer.
- Dette er en _associative task_

Herunder ses en sammenligning af de forskellige metoder gennemgået og hvordan de klarer sig på et bandit problem
![[Pasted image 20261214110053.png]]

Ud af x-aksen er hver deres variabel. Op af y-aksen er deres gennemsnitlige reward over 1000 steps.
Vi se at for dem alle sammen klarer de sig bedst lige omkring midterområdet af deres graf.

Dette kaldes _parameter study_ fordi vi studerer hvordan metoderne klarer sig med forskellige parametre.


---
#lecture 