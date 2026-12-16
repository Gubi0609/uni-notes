
---
**Date:** 2026-10-22

## Preparation

>[!TODO] HOMEWORK
>- [x] Chapter 4 -5 (5.8  - 5.9 can be skipped) in [[RLbook2020.pdf]]

> [!DANGER] EXERCISES
> - [ ] 

---
# Relevant documents
[[2026-10-07 - Reinforcement Learning 2 - MDPs.pdf]]

# Topics


# Notes

For kapitel 4 se [[L6 - Reinforcement Learning - Markov Decision Processes#Dynamic Programming]]

## Monte Carlo Methods
Monte Carlo metoder kræver _ikke fuldt kendskab_ til miljøet, men er afhængig af **erfaring** (prøve sekvenser af states, actions og rewards fra virkelig eller simuleret interaktion med miljøet).

At lære fra virkelig erfaring uden kendskab til miljøets dynamik kan føre til _optimal behaviour_.
At lære fra simulering er også kraftfuldt, men kræver at man har en model af miljøet.
- Simuleringen behøver dog ikke at skulle udregne og genere sandsynlighederne for forskellige transitions, men skal bare lave sample transitions.
	- DP skal for eksempel bruge sandsynlighed af transitions

Monte Carlo methods er en måde at løse reinforcement learning baseret på _gennemsnit af sample returns_.
- Vi kigger kun på Monte Carlo for _episodic tasks_.

Først når en episode er færdig opdateres value estimater og policies.
- Er så inkrementel i en _episode-til-episode_ men ikke i en step-til-step (online) sans.

Monte Carlo sampler og tager gennemsnit af _returns_ for hver _state-action_-par (lidt ligesom bandit metoderne ([[L5 - Reinforcement Learning Bandits]]) der tager gennemsnit af return for hver action.)

Fordi action valg er en del af læring, bliver problemet _nonstationary_ set fra tidligere states.
- For at løse dette gør vi brug af GPI [[L6 - Reinforcement Learning - Markov Decision Processes#Generalized Policy Iteration (GPI)]]
- I stedet for at udregne value functions fra viden om MDP (som ved DP) _lærer_ vi nu value functions ud fra sample returns med MDP'en.
- Value functions og de dertilhørende policies interagerer ligesom i GPI stadigvæk for at optimere hele tiden.

### Monte Carlo Prediction
Vi vil gerne lære _state-value function_ for en given policy.
- Value af en state er expected return (forventet samlet fremtidige discounted reward) startende fra den state.
- En simpel måde at estimere det på er bare at tage gennemsnit af returns observeret efter at have besøgt den state.
	- Som flere returns opleves, burde den gennemsnitlige værdi konvergere mod den forventede værdi.

Vi vil finde $v_\pi(s)$ (value af en state $s$ under policy $\pi$). Hver gang vi støder på $s$ kaldes et _visit_ til $s$.
- $s$ kan sagtens besøges/visit _flere gange i en episode_.
	- Første gang vi støder på $s$ kalder vi *first visit*.

**First-visit MC Method** estimerer $v_\pi(s)$ som et gennemsnit af returns efter _first visits_ til $s$.
**Every-visit MC Method** tager gennemsnit af returns efter _alle visits_ til $s$.

_First-visit MC_ algoritmen vises her. Det ville være det samme for Every-visit MC bortset fra at vi så ikke tjekker om vi er stødt på $S_t$ i en tidligere episode.
![[Pasted image 20261216095611.png]]

Begge metoder konvergerer mod $v_\pi(s)$ som antallet af visits (eller first visits) til $s$ går mod uendelig.

Monte Carlo er oftest nemmere end DP fordi vi ikke skal udregne sandsynligheder for forskellige states. Disse udregninger kan desuden ofte være fejlbare og svære at udregne.

En form for backup diagram for Monte Carlo methods kan ses her
![[Pasted image 20261216102337.png]]

Vi lægger mærke til den tydelige forskel fra DP backup diagrammer, der have flere grene og viste alle mulige transitions, mens dette diagram kun viser de transitions der samples. Vi ser også at Monte Carlo diagrammet går hele vejen til terminal state, mens DP diagrammet kun viste one-step transitions.

En vigtig forskel mellem DP og Monte Carlo er at Monte Carlo estimater for hver states er _uafhængige_ af andre states.
- I DP bygger estimatet for en state på andre states.
- Altså _bootstrapper_ Monte Carlo _ikke_.

Fordi Monte Carlo estimater for states ikke bygger på andre states, kan Monte Carlo fokusere på nogle states man synes er vigtige, og derved ikke behøve at beregne estimater for values for andre ligegyldige states.

### Monte Carlo Estimation of Action Values
Hvis man ikke har adgang til en model er det især brugbart at estimare _actions values_ (value af state-action par) i stedet for blot state values.
- Hvis man har en model kan man bare se på de(n) næste state(s) og vælge den action der ser bedst ud.
- Hvis man ikke har en model må man beskrive hvilken action er bedst i hver state ved at finde values for disse actions.
	- Ellers kan man ikke finde en policy

Det primære mål for Monte Carlo metoder er så at estimere $q_*$.
- For at gøre dette må vi kunne lave _policy evaluation for action values_.
- Altså skal vi estimere $q_\pi(s,a)$, som er expected return når man starter i state $s$, tager action $a$ og derefter følger policy $\pi$.

Monte Carlo metoderne for estimering af action values er nærmest det samme som dem for state values ([[#Monte Carlo Prediction|ovenover]]) bortset fra at vi nu snakker om _besøg til state-action par_ i stedet for blot en state.
- Det siges at et state action par $s,a$ er besøgt i en episode, hvis state $s$ besøges og action $a$ tages.
- Ligesom før er der **Every-visit MC** og **First-visit MC**
	- First visit: Man tager kun højde for første gang et state-action par $s,a$ besøges i en episode.
	- Every visit: Man tager højde for alle gange et state-action par $s,a$ besøges i en episode.
- Metoderne _konvergerer kvadratisk_ ligesom før til den forventede værdi som antallet af visits til hver state-action par går mod uendelighed.

Den eneste komplikatation er at nogle eller mange state-action par aldrig bliver besøgt.
- Hvis $\pi$ er en _deterministisk policy_, så vil man opleve kun at få returns for _én action fra hver state_.
- Hvis der ikke er nogen returns for de andre actions, så vil gennemsnit for disse actions aldrig forbedres med erfaring.

Hvis policy evaluation skal virke for action values skal vi sørge for _kontinuer exploration_.
- En måde at gøre dette på er at specifivere at en _episode starter i et state-action par_ og at hvert _par har en ikke-nul sandsynlighed_ for at vælges ved start.
	- Dette garanterer at alle state-action par besøges et uendeligt antal gange i et limit på uendelig antal episoder.
- Dette kaldes antagelsen om _exploring starts_.

En anden måde at sørge for at alle state-action par besøges, er at man _kun_ kigger på _stokastiske policies_ med en ikke-nul sandsynlighed for at vælge alle actions i hver state.

### Monte Carlo Control
Vi kan nu se hvordan Monte Carlo Estimation kan bruges til at approksimere optimal policies og ud fra det kontrollere.
- Vi bruger samme mønster som ved DP, altså ifølge GPI ideen

![[Pasted image 20261216130714.png]]

Vi har altså hele tiden en approksimeret policy og en approksimeret value function.
- Value function forbedres konstant så den bedre approksimerer de reelle værdier, og policy opdateres konstant ud fra den forbedrede value function.

Vi kigger på en Monte Carlo version af _policy iteration_. Vi skifter mellem at _evaluere_ og _improve/forbedre_ vores policy.
Vi starter med en arbitrer policy $\pi_0$
$$\pi_0\overset E \rightarrow q_{\pi_0}\overset I \rightarrow \pi_1\overset E \rightarrow q_{\pi_1}\overset I \rightarrow \pi_2\overset E \rightarrow ... \overset I \rightarrow \pi_*\overset E \rightarrow q_{*}$$
hvor $\overset E \rightarrow$ betegner _complete policy evaluation_ og $\overset I \rightarrow$ betegnet _complete policy improvement_.
- Policy evaluation gøres præcist som beskrevet før.

Policy improvement gøres ved at gøre _policy greedy_ i følge den nuværende value function. (Vi har her en _action_-value function, og skal derfor ikke bruge nogen model).
$$\pi_{\text{greedy}}\overset \cdot = \underset a \max q(s,a),\quad \forall s\in \mathcal S$$
Vi udregner så den greedy policy $\pi_{k+1}$ ud fra $q_k$.

Policy improvement theorem gælder så for det ovenstående (se [[RLbook2020.pdf#page=120|bogen]]), og vi kan sige at hver $\pi_{k+1}$ er _bedre end_ $\pi_k$ medmindre $\pi_k$ allerede er en optimal policy, hvor $\pi_{k+1}=\pi_k$.

På den måde kan Monte Carlo metoder bruges til at finde _optimal policy kun givet sample episodes_ og ingen anden kendskab til miljøets dynamik.
- **Givet at vi har exploring starts og at policy evaluation har uendeligt mange episoder**

Vi kan godt nok ikke have uendeligt mange episoder, men hvis vi beholder vores exploring starts for nu, kan vi skrive en algoritme for **Monte Carlo** med **Exploring Starts**
![[Pasted image 20261216132111.png]]

### Monte Carlo Control _without Exploring Starts_
For at undgå exploring starts er den eneste generelle metode at sørge for at _alle actions vælges uendeligt ofte_ at agenten blvier ved med at vælge dem.
- **On-policy metoder**: Forsøger at evaluere eller forbedre den policy som bruges til at tage beslutninger
- **Off-policy metoder:** Evaluerer eller forbedre en _policy der er anderledes_ fra den som bruges til at genere dataen.

Ovenstående _Monte Carlo ES_ er _on-policy_.

Vi vil gerne finde en _on-policy_ der _ikke bruger ES_.

I on-policy metoder er _policy ofte **soft**_.
- Det vil sige $\pi(a|s)>0, \quad \forall s\in \mathcal S,a\in \mathcal A(s)$.
- Rykker dog tættere og _tættere_ på en _deterministisk optimal policy_.

En mulighed til ovenstående er _epsilon-greedy_ ($\varepsilon$-greedy) policies.

Vi kan nu skrive en _On-policy first visit MC_ (for $\varepsilon$-soft) algoritme ved at bruge GPI ideer og rykke vores policy _mod greedy_ men altså ikke hele vejen (hvilket er derfor vi har $\varepsilon$).
![[Pasted image 20261216142456.png]]

Igen kan vi bruge policy improvement theorem (se [[RLbook2020.pdf#page=123|bunden af side 101]]) til at vise at $\pi'\geq \pi$ og derved $v_{\pi'}(s)\geq v_\pi(s)$.

### Off-policy Prediction via Importance Sampling
Alle learning control methods står overfor et dilemma: De vil gerne _lære action values_ afhængigt af efterfølgende _optimal opførsel_, men de må opføre sig _ikke-optimalt_ for at _udforske_ alle actions (for at finde den optimale action).
- Den foregående on-policy løsning er et kompromis, da den lærer action values for en næsten-optimal policy, som stadig udforsker.
- En anden løsning er at bruge _to policies_
	- Én policy, som læres og som ender med at blive _optimal policy_
		- **Target policy**
	- Og én policy som er mere _udforskende_ og bruges til at generere opførsel/data.
		- **Behaviour policy**

Det hedder _off_-policy fordi man lærer fra data der er _off vores target policy_.

Off-policy metoder er ofte langsommere til at konvergere, fordi dataen er fra en anden policy end target policy.
- Er dog mere kraftige og generelle end on-policy.

Vi starter med at kigge på **prediction problem** hvori både target og behaviour policies er fastsat.
- Altså vi vil gerne estimere $v_\pi$ og $q_\pi$, men vi har kun episoder der følger en policy $b$, hvor det gælder at $b\neq \pi$. Her er $\pi$ target policy og $b$ er behaviour policy. _Begge policies er fastsat og givet_.

For at kunne bruge $b$ til at estimere values for $\pi$ må det gælde at _hver action taget under $\pi$ også tages en gang i mellem under $b$_.
- Altså $\pi(a|s)>0$ forudsætter at $b(a|s)>0$.
- Kaldes antagelsen om **coverage**/**dækning**.
	- Det følger herfra at _$b$ må være stokastisk i states hvor den ikke er ens med $\pi$_.
	- Target policy $\pi$ må derimod gerne være deterministisk.

I control er target policy typisk en _deterministisk greedy policy_ med henhold til de nuværende estimater for action-value function.

Næsten alle off-policy metoder bruger **importance sampling** som er en generel teknik til at estimere forventede values under en distribution givet samples fra en anden.
- Vi gør det ved at _vægte returns_ i henhold til relativ sandsynligheder af at deres trajectories opstår under både target og behaviour policies.
	- Dette kaldes **importance sampling ratio**

Givet en starting state $S_t$, så er sandsynligheden for at den efterfølgende state-action trajectory $A_t,S_{t+1},A_{t+1},...,S_T$ opstår under en hvilken som helst policy $\pi$
$$\Pr\{A_t,S_{t+1},A_{t+1},...,S_t\,|\, S_t, A_{t:T-1}\sim \pi\}=\prod_{k=t}^{T-1}\pi(A_k|S_k)p(S_{k+1}\,|\,S_k,A_k)$$
hvor $p$ er _state-transition probability_ funktionen.

Så er den relative sandsynlighed af trajectory under target og behaviour policies (importance-sampling ratio)
$$\rho_{t:T-1}\overset \cdot = \prod_{k=t}^{T-1}\frac {\pi(A_k|S_k)}{b(A_k|S_k)}$$
Vi ser altså at det ikke er afhængigt af MDP'en men blot af de to policies og sekvensen.

Vi husker at vi gerne vil estimere expected returns (values) under vores target policy, men det eneste vi har er returns $G_t$ fra vores behaviour policy.
Disse returns har den forkerte forventing $\mathbb E[G_t\,|\, S_t=s]=v_b(s)$ og kan altså ikke give gennemsnit til at opnå $v_\pi$. _Det er her importance sampling kommer ind_. Ratioen $\rho_{t:T-1}$ omformer $G_t$ fra $b$ til at have de rigtige værdier
$$\mathbb E[\rho_{t:T-1}G_t\, |\, S_t=s]=v_\pi(s)$$

Vi kan nu give en Monte Carlo algoritme der tager gennemsnit af returns fra episodes der følger policy $b$ og bruge det til at finde $v_\pi$.
- Vi begynder at _nummere time steps på tværs af episoder_, således at hvis en episode $i$ slutter på tidspunkt $t=100$, begynder episode $i+1$ på tidspunkt $t=101$. Så kan vi nemt bruge disse tids-numre til at reffere til specifikke steps i udvalgte episodes.
	- Vi kan faktisk _definere sættet af alle tidsskridt hvor $s$ besøges_ som $\mathcal T(s)$.
		- Dette er kun for _every-visit MC_, da $\mathcal T(s)$ for first-visit kun ville indeholde tidsskridt hvor$s$ blev besøgt første gang i en episode

Vi lader $T(t)$ betegne første termination ifølge tiden $t$, og $G_t$ betegner _return efter $t$_ op gennem $T(t)$.
- Så er $\{G_t\}_{t\in\mathcal T(s)}$ returns som hører til state $s$ og $\{\rho_{t:T(t)-1}\}_{t\in \mathcal T(s)}$ er de tilhørende importance-sampling ratios.

For at estimere $v_\pi(s)$ skalerer vi returns med ration og tager gennemsnit af resultaterne
$$V(s)\overset \cdot = \frac {\sum_{t\in\mathcal T(s)}\rho_{t:T(t)-1}G_t}{|\mathcal T(s)|}$$
Dette kaldes **ordinary importance sampling**

Et alternativt til dette er **weighted importance sampling** som bruger _vægtede gennemsnit_
$$V(s)\overset \cdot = \frac {\sum_{t\in\mathcal T(s)}\rho_{t:T(t)-1}G_t}{\sum_{t\in\mathcal T(s)}\rho_{t:T(t)-1}}$$
eller nul, hvis nævneren er nul.

Ordinary importance sampling er _unbiased_ (da den ikke bruger nogen vægte), mens weighted importance sampling er _biased_ (selvom bias konvergerer mod nul).

Da weighted importance samlping i praksis har meget lavere varians end ordinary importance sampling, vælges den oftest.

### Incremental Implementation
Monete Carlo kan implementeres inkrementelt på en episode-til-episode basis.
- I stedet for at tage gennemsnit af rewards, tager vi gennemsnit af _returns_
- For _on-policy_ kan metoderne fra [[L5 - Reinforcement Learning Bandits#Incremental Implementation]] bruges
- For _off-policy_ må vi skelne mellem ordinary og weighted importance sampling.

**Ordinary importance sampling:**
Returns er skaleret med importance sampling ratio $\rho_{t:T(t)-1}$ og gennemsnit tage så. For disse metoder kan vi igen bruge [[L5 - Reinforcement Learning Bandits#Incremental Implementation]] _men ved at bruge de skalerede returns i stedet for rewards_.

##### Weighted importance sampling
Vi skal lave en vægtede gennemsnit af returns og vi bruger en lidt anden inkrementel algoritme.

Vi har en sekvens af returns $G_1, G_2, ..., G_{n-1}$ som alle starter i den samme state og hver især har en tilhørende random vægt $W_i$ (f.eks. $W_i=\rho_{t_i:T(t_i)-1}$).
Vi vil gerne lave estimatet
$$V_n\overset \cdot = \frac {\sum_{k=1}^{n-1}W_kG_k}{\sum_{k=1}^{n-1}W_k}, \quad n\geq 2$$
og holde den opdateret som vi får en ekstra return $G_n$.
Udover at holde styr på $V_n$ skal vi holde styr på for hver state den _kumulative sum_ $C_n$ af de vægte givet af de første $n$ returns.
Update rule for $V_n$ er
$$V_{n+1}\overset\cdot = V_n+\frac {W_n}{C_n}{G_n-V_n},\quad n\geq 1$$
og for $C_n$
$$C_{n+1}\overset \cdot = C_n+W_{n+1}$$
Hvor $C_0\overset \cdot = 0$. 
$V_1$ er arbitrer.


Herunder ses algoritmen for _episode-til-episode inkremental Monte Carlo policy evaluation_
![[Pasted image 20261216161158.png]]

Algoritmen er for _off-policy case der bruger weighted importance sampling_, men kan overføres til on-policy case ved bare at vælge target og behaviour policies til at være den samme ($\pi=b$) og at $W=1$ altid.
Approksimeringen $Q$ konvergerer mod $q_\pi$, mens actions vælges ifølge en (muligivis) anderledes policy $b$.

### Off-policy Monte Carlo Control
Algoritmen herunder viser en off-policy Monte Carlo control method baseret på GPI og weighted importance sampling til at estimere $\pi_*$ og $q_*$.
Target policy $\pi\approx\pi_*$ er en greedy policy i følge $Q$ hvilket er et estimat af $q_\pi$.
- “ehaviour policy $b$ kan være hvad som helst, men for at sikre konvergering af $\pi$ til den optimale policy, skal vi have et uendeligt antal af returns for hver state-action par. Dette kan opnås ved at $b$ er _epsilon-soft_.

![[Pasted image 20261216162232.png]]

Off-policy Monte Carlo kan godt være virkelig langsomt til at lære (især de tidligere states, hvis efterfølgende valg er dårlige). Der har dog ikke været nok undersøgelse i dette problem, men det kan måske løses med Temporal Difference Learning og hvis $\gamma<1$, så kan Temporal Difference Learning også hjælpe en hel del.


---
#lecture 