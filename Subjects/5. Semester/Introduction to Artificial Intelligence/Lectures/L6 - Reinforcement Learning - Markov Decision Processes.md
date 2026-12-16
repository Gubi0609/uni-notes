
---
**Date:** 2026-10-07

## Preparation

>[!TODO] HOMEWORK
>- [x] Chapter 3 - 4 in [[RLbook2020.pdf]]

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
- I såfald har de tilfældige variable $R_t$ og $S_t$ veldefineret _discrete probability distributions_ der er afhængige af kun den foregående state og action.

Altså for random variables $s'\in\mathcal S$ og $r\in\mathcal R$ er der en sandsynlighed for at de værdier opstår til tiden $t$ givet specifikke værdier af foregående states og actions
$$p(s',r|s,a)\overset \cdot = \Pr\{S_t=s',R_t=r|S_{t-1}=s,A_{t-1}=a\}$$
for alle $s',s\in\mathcal S$, $r\in\mathcal R$ og $a\in\mathcal A(s)$. funktionen $p$ definerer _dynamikken af MDP_. $p$ ligger i intervallet $[0,1]$.
For at inkludere alle kombinationer af $s$ og $a$ kan vi skrive
$$\sum_{s'\in \mathcal S}\sum_{r\in\mathcal R}p(s',r|s,a)=1,\quad \forall s\in\mathcal S,\, a\in \mathcal A(s)$$
Sandsynlighederne givet af $p$ karakteriserer _miljøets dynamik_ af en MDP.
- Det betyder at sandsynlighederne for hver mulig værdi af $S_t$ og $R_t$ er givet af den (og kun den) foregående state og action $S_{t-1}$ og $A_{t-1}$ og slet ikke på tidligere states og actions.
- Dette er en _restriktion på state_ og ikke på decission process.

Hvis en state har _information om alle aspekter af det foregående agent-enviroment interaction_ siges det at den state har **Markov property**.

Ved at bruge dynamik function $p$ fra ovenover kan vi udregne hvad end vi ellers vil vide om miljøet, som for eksempel _state-transition probabilities_ (læg mærke til at der kun er tre inputs nu i modsætning til de fire fra før)
$$p(s'|s,a) \overset \cdot =\Pr\{S_t=s´|S_{t-1}=s,A_{t-1}=a\}=\sum_{r\in\mathcal R}p(s',r|s,a)$$
Igen er intervallet $[0,1]$.

Vi kan også udregne _expected rewards_ for state-action par som en funktion af to argumenter
$$r(s,a)\overset \cdot = \mathbb E[R_t|S_{t-1}=s,A_{t-1}=a]=\sum_{r\in \mathcal R}r\sum_{s'\in\mathcal S}p(s',r|s,a)$$
her kan resultatet ligge i $r(s,a)\in\mathbb R$.

Til sidst kan vi også udregne _expected reward_ for state-action-*next-state* som en tre argument funktion.
$$r(s,a,s')\overset \cdot =\mathbb E[R_t|S_{t-1}=s,A_{t-1}=a,S_t=s']=\sum_{r\in\mathcal R}\frac {p(s',r|s,a)}{p(s'|s,a)}$$
Igen kan resultatet ligge i $r(s,a,s')\in\mathbb R$.

States og actions kan være _lige det vi vil have dem til at være_
- **Actions** kunne for eksempel være low level (voltage, angles etc) eller high level (om man skal have frokost eller ej etc). Det kan også være mere abstrakt som hvad agenten skal tænke eller fokusere på. Der er mange valg...
- **States** kunne være placering i rummet, mental state, orientering, etc etc...

Grænsen mellem agent og miljø er typisk ikke den samme som ses ved dyr (e.g. dyret og dets krop er agenten og miljøet er omgivelserne)
- For en robot _kan led og motorer være en del af miljøet_ som agenten skal reagere og agere på.
- Sensors er typisk også en del af miljøet.
Den generelle regel er at _alt der ikke kan ændres arbitrært af agenten er en del af miljøet_.

Agenten kan godt _kende til alle dele af miljøet_ og stadigvæk stå over for et problem den _først må lære_ at løse.
- Ligesom at vi kan vide præcis hvordan en rubiks terning fungere og stadigvæk have svært ved at løse den.

Der kan godt være flere agenter der arbejder sammen på samme miljø men _med forskellige grænser på deres individuelle miljø_
- Tag en robot igen. Der kan være en agent der vælger high-level valg såsom position, og så er der _sub-agenter_ der fører de valg ud i verden ved mere low-level valg såsom motor hastighed.
	- Hver af disse sub-agenter behøver ikke vide mere end hvad der er nødvendigt for at operere motorerne, så deres miljø er mere afgrænset.
- Generelt set er grænsen bestemt ved at man vælger de nødvendige states, actions og rewards for en agent.

### Goals and Rewards
Til hvert tidspunkt $t$ får en agent en reward $R_t\in\mathbb R$ for dens handling. Dens _mål_ er at maksimere den _samlede reward_ over tid.
Vi kan skrive det i **reward hypotesen**
> Alt vi mener med _goals_ og _formål_ kan tænkes på som en maximering af forventede værdi af den kummulative sum af modtaget skalar signal (kaldet _reward_)

Det er vigtigt at man ikke giver agenten rewards for _sub-goals_, men kun for det reelle mål.
- For en skak-agent for eksempel er det reelle mål at _vinde_ mens sub-goals kunne være at tage modstanderens brikker.
	- Hvis man giver rewards for disse sub-goals kunne agenten finde på bare at gå efter dem uden at gå efter det reelle mål, hvilket ville gå imod vores ide.

Reward signal, beskriver _hvad man vil opnå_ og _ikke hvordan_ man vil opnå det.

### Returns and Episodes
For en reward sekvens $R_{t+1}, R_{t+2}, R_{t+3},...$ vil vi gerne _maksimere expected return_.
Vi kan skrive return som $G_t$
$$G_t\overset \cdot = R_{t+1}+R_{t+2}+R_{t+3}+...+R_T$$
hvor $T$ er det endelige tidsskridt.
Dette giver mening at bruge, hvis interaktionen mellem agent og miljø har en afslutning, eller bryder ned i _naturlige subsekvenser_. Dette kaldes **episodes**.
- Hver episode slutter i en speciel state, der hedder _terminal state_ hvorefter agenten returneres til en starting state.
- Hvordan den forrige episode sluttede har ingen indflydelse på hvordan den næste startes.

Tasks med episoder kaldes **episodic tasks**.
- I episodic tasks er _states ekslusiv terminal states_ skrevet $\mathcal S$
- States _inklusiv terminal_ states er skrevet $\mathcal S^+$.
- Time of termination $T$ er random og varierer fra episode til episode.

Tasks der ikke kan brydes ned i episode (for eksempel en robot men en lang abrjedstid eller en kontinuer control process) kaldes **continuing tasks**.
- Formlen for $G_t$ (return formulation) er svær for continuing tasks, da der ikke er et endeligt tidsskridt $T$.

Fordi continuing tasks ikke kan bruge den forrige formel for $G_t$ skrifter vi nu i stedet til en med **discounting**.
- Således vil agenten _maksimere_ summen af _discounted rewards_ som den modtager over tid.
- I særdeleshed vælger den $A_t$ for at maksimere _forventet discounted return_
$$G_t\overset \cdot = R_{t+1}+\gamma R_{t+2}+\gamma^2 R_{t+3}+...=\sum_{k=0}^\infty \gamma^k R_{t+k+1}$$
hvor $0\leq \gamma\leq 1$ kaldes _discount rate_.
- Den styrer indflydelsen af fremtidige rewards på det nuværende tidsskridt. 
	- Således vil en reward modtaget $k$ skridt ud i fremtiden kun være $\gamma^{k-1}$ værd hvis den blev _modtaget nu._
- Hvis $\gamma < 1$ har ovenstående formel en værdi mindre end $\infty$, givet at reward sekvensen $\{R_k\}$ er afgrænset.
- Hvis $\gamma = 0$ er agenten _myopic_, og vil kun _maksimere nuværende/immediate rewards_.
- Når $\gamma$ går mod $1$ vil agenten blive mere _farsighted_ og værdsætte fremtidige rewards mere og mere.

Vi kan se at de individuelle tidsskridt hører sammen
$$G_t\overset \cdot = R_{t+1}+\gamma G_{t+1}$$
Dette fungerer for alle tidsskridt $t<T$ selv hvis termination opstår ved tidspunkt $t+1$ givet at $G_T=0$ er defineret.

### Unified Notation for Episodic and Continuing Tasks
Vi vil gerne finde en notation der kan indkapsle både episodic og continuing tasks.

Vi starter med at definere at hver episode må bestå at et afgrænset antal steps.
- Det vil altså sige at for continuing tasks har vi ikke blot en lang sekvens af tidsskridt, men en sekvens af episoder på hver deres længde.
- Tidsskridt for hver episode starter fra 0.

Vi referer nu ikke blot til state $S_t$, men til $S_{t,i}$ som er _state ved tidsskridt $t$ i episode $i$_.
- Det samme gælder for de andre: $A_{t,i}$, $R_{t,i}$, $\pi_{t,i}$, $T_i$ osv
	- Husk at $\pi_{t,i}(a)$ er sandsynligheden for at tage action $a$ på et bestemt tidspunkt i en bestemt episode.
- Når vi skriver ser vi dog ofte bort fra $i$ leddet...

Når vi snakker episodiske tasks er det dog sjældent nødvendigt med denne adskillelse.
- Vi kigger oftest kun på én bestemt episode eller på noget der gælder for alle episoder

Før har vi skældnet mellem summen af rewards for episodic og continuing tasks, idet den ene af dem ville fortsætte i uendelighed.
Lad os nu antage at termination fører til en _absorbing state_ der altid giver reward 0
![[Pasted image 20261214154210.png]]

Så kan den altså køre her for evigt uden at vores reward bliver ændret over tid.
$$G_t\overset \cdot = \sum_{k=t+1}^T \gamma^{k-t-1}R_k$$
Her kan enten $T=\infty$ eller $\gamma = 1$ men ikke begge på samme tid da $G_t=\infty$ hvis hverken tiden stopper eller rewards konvergere og vi måske aldrig når vores absorbing state.

### Policies and Value Functions
Næsten alt reinforcement learning gør burg af _value functions_. Disse estimerer hvor god en state (eller state-action par) er for afenten.
- Hvor godt er defineret i forhold til _future rewards_ som kan forventes. Eller _exptected return_ for at sige det kortere.

Value functions er defineret i forhold til _bestemte måder at agere_, kaldet **policies**.
- Formelt set er policies _mapping fra states til sandsynligheder for at vælge hver mulig action_.
- Hvis agenten følger en policy $\pi$ ved tidspunkt $t$, så er $\pi(a|s)$ sandsynligheden for at $A_t=a$ hvis $S_t=s$.

Reinforcement learning metoder specificerer hvordan agentens _policy ændres_ baseret på dens _erfaring_.

_Value function_ af en state $s$ under en _policy_ $\pi$ kan skrives
$$v_\pi(s)\overset \cdot = \mathbb E_\pi[G_t|S_t=s]= E_\pi\left[\sum_{k=0}^\infty \gamma^k R_{t+k+1}|S_t=s\right],\quad \forall s\in\mathcal S$$
Hvor $\mathbb E_\pi$ definerer _expected value_ af en random variabel givet at agenten følger policy $\pi$. $t$ er et hvilket som helst tidskridt.
- _Value_ af en _terminal state_ er altid $0$.
Ovenstående kaldes **state-value function for policy $\pi$**.

Vi kan også definere value for at tage action $a$ i state $s$ under en policy $\pi$. Dette skriver vi som
$$q_\pi(s,a)\overset \cdot = \mathbb E_\pi[G_t ± S_t=s,A_t=a]=\mathbb E_\pi\left[\sum_{k=0}^\infty \gamma^k R_{t+k+1} | S_t=s, A_t=a\right]$$
Vi kalder dette **action-value function for policy $\pi$**.

Hvis en agent følger policy $\pi$ og holder styr på gennemsnittet af returns for hver state  der følger hver state den løber igennem, vil gennemsnittet konvergere til den states value $v_\pi(s)$ som antallet af gange den state mødes går mod uendelig.
Hvis separate gannemsnit holdes for hver action der tages i hver state, vil disse gennemsnit konvergere mod action value $q_\pi(s,a)$.
- Disse estimationsmetoder kaldes **Monte Carlo metoder** fordi de involvere at tage gennesmnit over mange tilfældige samples af faktiske returns.

Vi kan skrive **Bellman equation** for state-value function for policy $\pi$ som
$$v_\pi(s)\overset \cdot = \sum_a \pi(a|s)\sum_{s',r}p(s',r|s,a)[r+\gamma v_\pi(s')],\quad \forall s \in \mathcal S$$
Læg mærke til at nummer to sum faktisk er over to værdier.
- Det kan læses som _expected value_
- Det er i virkeligheden en sum over alle værdier af de tre variable $a, s',$ og $r$.

Bellman equation viser en _sammenhæng mellem value for en state_ og _values for dens efterkommende states_.
Det kan ses som nedenstående tre hvor hvide cirkler er states, og sorte cirkler er state-action par
![[Pasted image 20261214161334.png]]

Bellman equation tager gennemsnittet over all muligheder og _lægger vægt til hver_ ift dens sandsynlighed for at opstå.
- Value af start state på være ligmed (discounted) value af den forventede næste state plus forventet reward langs vejen.

### Optimal Policies and Optimal Value Functions
En policy $\pi$ vurderes at være bedre end eller ligmed en anden policy $\pi'$ hvis dens _exptected return_ er større end eller ligmed den for $\pi'$ for alle states.
Med andre ord
$$\pi\geq \pi'\Leftrightarrow v_\pi(s)\geq v_{\pi'}(s),\quad \forall s \in \mathcal S$$
Der er _altid en policy_ der er _bedre end_ eller ligmed alle _andre policies_
- Dette er en **optimal policy**
- Selvom der kan være mere end en, skrives _alle optimal policies_ som $\pi_*$.

Alle optimal policies har samme state-value functions kaldet **optimal state-value function** og skrives
$$v_*(s)\overset \cdot=\underset \pi \max v_\pi (s), \quad \forall s \in \mathcal S$$
Optimal policies har også samme **optimal action-value function**
$$q_*(s,a)\overset\cdot =\underset \pi \max q_\pi(s,a),\quad \forall s\in \mathcal S, a\in\mathcal A$$
Vi kan skrive $q_*$ ved brug af $v_*$
$$q_*(s,a)=\mathbb E[R_{t+1}+\gamma v_*(S_{t+1})|S_t=s, A_t=a]$$

**Bellman optimality equation** for $q_*$ er
$$q*(s,a)=\sum_{s',r}p(s',r|s,a)[r+\gamma \underset {a'}\max q_*(s',a')]$$


Herunder ses backup diagram for bellman equation (venstre) og bellman optimality equation (højre).
![[Pasted image 20261214163914.png]]

Hvis man har optimal state-value function $v_*$, vil de _actions_ der ser _bedst_ ud efter en et-trins søgning være _optimal actions_. **Ud fra dette kan man få optimal policy**, da den så vil vægte de actions højest, som er bedst i henhold til optimal state-value function.
> Enhver policy der er **greedy** i henhold til den optimale state-value function er en **optimal policy**

Det er endnu _nemmere_ at vælge den mest _optimale action_ hvis man har den optimalle _action-value_ funktion $q_*(s,a)$ idet den funktion egentlig gemmer resultatet af den forrigt nævnte et-trins søgning. Man skal så bare finde max action value for en given state.
- Man kan således vælge udelukkende fra $q_*$ uden at vide noget om miljøet eller de efterfølgende/forekommende states.

Hvis man løser _bellman optimality equation_ giver det ene rute til at finde _optimal policy_ og således løse reinforcement learning problemet.
- Det er dog sjældent brugbart da det kræver en del regnekraft at løse, idet man kigger fremad på alle mulige sammensætninger af states og actions og løser deres sandsynligheder for at opstå og deres eftertragtethed i henhold til forventet reward.

For at løse Bellman optimality equation skal tre antagelser være sande:
- 1. _Dynamikken_ af miljøet er _kendt_
- 2. Man har _nok regnekraft_ til at gennemføre udregningen
- 3. States har _Markov property_

Man må altså derfor tit nøjes med løsninger der nærmer sig optimale funktioner $v_*$ og $q_*$.

## Dynamic Programming
Dynamic Programming (DP) omhandler en samling af algoritmer der kan bruges til at _udregne optimal policies_ givet en perfekt model af miljøet som en MDP.
- Klassisk DP bruges ikke super meget fordi de har en antagelse af en perfekt model og fordi de koster meget computer kraft.
- Stadig teoretisk vigtige

DP ideen kan bruges på problemer med continuous state og action spaces, men præcise løsninger kan kun opnås i specifikke cases.

Når man har fundet optimal state-value funktion $v_*(s)$ og optimal action-value funktion $q_*$ via **Bellman** kan man nemt finde _optimal policy_.
$$v_*(s)=\underset a \max \sum_{s',r}p(s'r|s,a)[r+\gamma v_*(s')],\quad \forall s, s'\in \mathcal S,a\in \mathcal A$$
$$q_*(s,a)=\sum_{s',r}p(s',r|s,a)[r+\gamma \underset a \max q_*(s',a')],\quad \forall s, s'\in \mathcal S,a\in \mathcal A$$
> Optimal functions kan findes via DP

DP algoritmer fås ved at lave Bellman equations om til _assignments_. Det vil sige lave dem til _update rules_ ofr at forbedre approksimeringer af de ønskede value functions.

### Policy Evaluation (Prediction)
Vi kigger på hvordan man udregner state-value function $v_\pi$ for en arbirtrer policy $\pi$.
- Kaldes **policy evaluation** elller _prediction problem_.

Husk at
$$v_\pi(s)\overset \cdot = \mathbb E_\pi[G_t\, |\, S_t=s]=\sum_a \pi(a|s)\sum_{s',r}p(s', r|s,a)[r+\gamma v_\pi(s')],\quad \forall s\in \mathcal S$$
hvor $\pi(a|s)$ er sandsynligheden for at tage action $a$ i state $s$ under policy $\pi$.

Det garanteres at $v_\pi$ eksisterer så længe $\gamma < 1$ eller der er garanteret en termination fra alle states under policy $\pi$.
Hvis man kender systemets dynamik fuldstændig er ovenstående funktion et system af $|\mathcal S|$ simultane lineære ligninger i $|\mathcal S|$ ukendte..

Vi kigger på en _sekvens af approksimerede value functions_ $v_0, v_1, v_2,...$ som hver mapper $\mathcal S^+$ til $\mathbb R$.
- Start gæt $v_0$ vælges _arbirtrert_. (med undtagelse af at terminal state skal være $0$).
- Hver følgende approksimering opnås ved at bruge ovenstående funktion for $v_\pi$ (Bellman equation) som en _update rule_.
Vi kan så omskrive det til
$$v_{k+1}(s)\overset \cdot = \mathbb E_\pi[R_{t+1}+\gamma v_k(S_{t+1})\, |\, S_t=s]=\sum_a \pi(a|s)\sum_{s',r}p(s',r|s,a)[r+\gamma v_k(s')],\quad \forall s,s'\in \mathcal S$$
Det kan siges at sekvensen $\{v_k\}$ konvergerer mod $v_\pi$ som $k\rightarrow \infty$ under samme forhold som garanterer $v_\pi$.
- Kaldes **iterative policy evaluation**

For at producere $v_{k+1}$ fra $v_k$ bliver samme operation pålagt hver state $s$:
- Den gamle værdi for $s$ erstattes af en ny værdi, der opnås fra de gamle værdier af de efterfølgende states af $s$ _og forventet immediate reward_ sammen med alle et-trins skift mulige under den policy der bliver evalueret.
- Kaldes **expected update**
- Alle opdateringer gjort i DP algoritmer kaldes _expected_ updates fordi de er baseret på en forventning over alle mulige næste states i stedet for en sample next state.

En in-place (brug et array og overskriv gamle værdier med det samme) version af _iterative policy evaluation_ kan ses her
![[Pasted image 20261215104718.png]]

Læg mærke til at algoritmen ikke stopper når vi har optimal policy, men når forskellen mellem gamle og nye estimat er tilpas småt.
- Okay det virker lidt forvirrende så lad mig prøve at forklare: Vi sætter et threshold for hvornår vi synes vi er tæt nok på $\theta$. Til at starte med vil forskellen  $v-V(s)$ være stor, men når vi nærmer os den reelle value vil forskellen blive mindre og mindre,  Her vil $\Delta<\theta$ , og vi stopper så, da vi så har nærmet os optimal policy tilstrækkeligt.

Vi kan se hvordan iterative policy evaluation virker på en grid world her (grå er terminal)
![[Pasted image 20261215105620.png]]

### Policy Improvement
Grunden til at vi finder value function for en policy er så vi nemmere kan finde _bedre policies_.
Lad os sige vi har en value function $v_\pi$ for en arbitrer deterministisk policy $\pi$. Vi vil så gerne vide for nogen states $s$ om vi burde ændre vores policy til deterministisk at vælge en action $a\neq\pi(s)$.
Vi ved hvor godt det er at følge vores nuværende policy (det er $v_\pi$) men vil gerne vide om det er bedre at ændre til den nye policy.
- En måde at gøre det på er at vælge $a$ i state $s$ og derefter følge den gamle policy $\pi$.
Værdien af denne opførsel er
$$q_\pi(s,a)\overset \cdot = \mathbb E[R_{t+1}+\gamma v_\pi(S_{t+1})\, |\, S_t=s, A_t=a]=\sum_{s',r}p(s',r|s,a)[r+\gamma v_\pi(s')]$$
Det vi leder efter er så om dette er større end eller mindre end $v_pi(s)$.
- Hvis det er større (det vil sige bedre) at vælge $a$ i $s$ og derefter følge $\pi$, kunne man forvente at det _altid ville være bedre_ at vælge $a$ i $s$.
- Fra dette kan det så siges at den nye policy der vælger $a$ i $s$ er bedre end den gamle policy der ikke gjorde.
- Dette er et special case af det, der kaldes **policy improvement theorem**
	- Dette kan formaliseres i to ligninger hvor $\pi$ og $\pi'$ er to forskellige policies, hvoraf $\pi'$ er afledt af $\pi$. ($\pi'=\pi$ bortset fra $\pi'(s)=a\neq \pi(s)$)
$$q_\pi(s,\pi'(s))\geq v_\pi(s)\quad \text{ og }\quad v_{\pi'}(s)\geq v_\pi(s),\quad \forall s\in\mathcal S$$
- Så kan vi altså sige at $\pi'$ er bedre end eller ligmed $\pi$.
- Ydermere, hvis der er en ulighed i første ligning ved en hvilken som helst state, så må der også være det ved samme state i den anden ligning.

Vi har nu kigget på at ændre en action i én state ved at evaluere ens policy. Kunne det ikke være smart at kunne gøre det i _alle states_? Det kunne vi gøre ved at vælge den action der ser bedst ud i følge $q_\pi(s,a)$ i hver state.
- Med andre ord: at finde den nye _greedy_ policy $\pi'$ givet af
$$\pi'(s)\overset \cdot = \underset a \max q_\pi(s,a)$$
(se ovenstående formler for $q_\pi$ for udvidet version)
hvor $\max_a$ er value af $a$ hvor udtrykket der følger efter er maksimeret.
- Altså tager denne greedy policy det valg der ser bedst ud _i det korte løb_ (et-trins lookahead) i følge $v_\pi$.
- At lave en ny policy ved at gøre den gamle _greedy_ i følge value function af den originale policy kaldes **policy improvement**.

Hvis vi antager at den nye policy er lige så god, men ikke bedre end den nye policy, så følger at $v_\pi=v_{\pi'}$ og derfra følger at
$$v_{\pi'}(s)=\underset a \max \mathbb E[R_{t+1}+\gamma v_{\pi'}(S_{t+1})\, |\, S_t =s, A_t=a]=\underset a \max \sum_{s',r}p(s',r|s,a)[r+\gamma v_{pi'}(s')],\quad \forall s\in \mathcal S$$
Vi lægger mærke til at _dette er Bellman optimality equation_. Derfor må $v_{\pi'}$ være $v_*$ og både $\pi$ og $\pi'$ må være _optimal policies_.
Policy improvement må altså derfor give også en bedre policy bortset fra de tilfælde hvor den _originale policy allerede er optimal_.
- Læg mærke til at det jo kun var fordi $v_\pi=v_{\pi'}$ at både $\pi$ og $\pi'$ var optimal policies.

Det skal forresten siges at det vi har kigget på har taget udgangspunkt i _deterministiske policies_, men kan lige så let overføres til _stoastiske policies_.
- Derfra skal det også siges at for nogle states $s$ er det muligt at der er flere actions der medfører maksimum. Det kan for eksempel ses på ovenstående billede, hvor nogle felter har to pile i sig. I stokastiske policies behøver vi ikke udelukke den ene, men begge står frit åbent.

### Policy Iteration
Ved at forbedre $\pi$ ved brug af $v_\pi$ får vi en bedre policy $\pi'$. Vi kan så finde $v_{\pi'}$ og gentage processen for at få $\pi''$.
Vi får så en sekvens af at forbedre policies og value functions
$$\pi_i\overset E\rightarrow v_{\pi_0}\overset I \rightarrow \pi_1 \overset E \rightarrow v_{\pi_1}\overset I \rightarrow \pi_2 \overset E \rightarrow ... \overset I \rightarrow \pi_*\overset E \rightarrow v_*$$
hvor $\overset E\rightarrow$ er en _evaluation_ og $\overset I \rightarrow$ er en _policy improvement_.
Hver policy er garanteret at være en forbedrelse af den forrige (medmindre den allerede er optimal).
- Eftersom miljøet har _Markov Property_ er systemet en MDP. En finite MDP har et afgrænset antal determinisitkse policies. Derfor må processen konvergere mod en optimal policy og den optimale value function i et afgrænset antal iterationer.
- Dette kaldes **policy iteration**

En algoritme af policy iteration er givet i nedenstående boks. Læg mærke til at hver policy evaluation startes med value function fra forrige policy. Dette gør at det konvergerer mod optimal policy hurtigere
![[Pasted image 20261215154332.png]]

For at forstå hvorfor vi stopper når $\Delta <\theta$ så kig på ovenstående algoritme.

### Value Iteration
_Value iteration_ er når policy evaluation trinnet af ovenstående policy iteration stoppes efter blot ét trin. (en opdatering af hver state)
Det kan skrives som en simpel update operation som kombinerer policy improvement og afkortet policy evaluation trin
$$v_{k+1}(s)\overset \cdot = \underset a \max \mathbb E[R_{t+1}+\gamma v_k(S_{t+1})\, | \, S_t=s,A_t=a]=\underset a \max \sum_{s', r} p(s', r|s,a)[r+\gamma v_k(s')],\quad \forall s\in \mathcal S$$
For en arbitrer $v_0$ kan sekvensen $\{v_k\}$ vises at konvergere til $v_*$ under samme forhold som garanterer at $v_*$ findes.

I teorien stopper value iteration først (ligesom policy evaluation) efter uendelig mange iterationer at have konvergeret til præcis $v_*$. I praksis gør vi dog ligesom de forrige algoritmer og lader den stoppe, når forskellen mellem gammelt og nyt estimat er småt nok.
![[Pasted image 20261215161521.png]]

Sådan set _kombinerer_ value iteration i hver af dens sweeps et sweep af _policy evaluation_ og et sweep af _policy improvement_.

### Asynchronous Dynamic Programming
Det største problem ved de metoder vi har nævnt her er at de skal lave operationer på _hele state set_ af MDP. Hvis vores problem har et tilpas stort state set (f.eks. backgammon der har $10^{20}$ states) ville de tage ufattelig lang tid at gennemføre DP på dette.

Asynchronous DP algoritmer opdaterer values for states i en hvilken somhelst rækkefølge de vil og ud fra de værdier der er tilgængelige på det givne tidspunkt.
- For at konvergere skal _alle values af alle states opdateres_ løbende. Altså kan algoritmen ikke bare lade en værdi ligge.

### Generalized Policy Iteration (GPI)
![[Pasted image 20261215202858.png]]


### Efficiency of DP
Er ikke særlig praktisk for større problemer, men sammenlignet med andre metoder for at løse MDP's så er DP ret effektivt.
- Tiden det tager at finde en optimal policy via DP er _i worst case_ polynomial i antal af states og actions

Linear programming metoder kan bruges i stedet for DP til at løse MDP's, og er i nogle tilfælde hurtigere end DP.
- Er dog upraktisk ved en meget mindre antal states ift DP (med en faktor på omkring 100).
- For de største problemer er kun DP metoder mulig



---
#lecture 