#flashcards/AI/Extra

# Tværgående - Læringsmål og notation

## Sammenligning af RL-metoder

Sammenlign **DP**, **Monte Carlo** og **TD** på model, bootstrapping, opdateringstidspunkt og type af update.
?
| | **DP** | **MC** | **TD** |
|---|---|---|---|
| Kræver model ($p$) | ja | nej | nej |
| Bootstrapper | ja | nej | ja |
| Opdaterer | sweeps over alle states | efter hver episode | efter hvert tidsskridt (online) |
| Update-type | expected | sample (hele returnen) | sample (ét trin) |
| Opgaver | episodic/continuing | kun episodic | episodic/continuing |
<!--SR:!2027-01-03,2,190-->

Hvilken metode bør man vælge, og hvornår: bandit, DP, MC eller TD?
?
- **Bandit-metoder**: én state, ingen sekventielle konsekvenser
- **DP**: miljøets dynamik $p$ er **kendt** og state-rummet er overkommeligt
- **MC**: ingen model, **episodic** opgave, og det er acceptabelt at vente til episodens slutning
- **TD** (Sarsa, Q-learning): ingen model, behov for **online** læring, også i continuing tasks
<!--SR:!2027-01-08,6,230-->

Sammenlign **Sarsa**, **Q-learning** og **Expected Sarsa** i en tabel.
?
| | **Sarsa** | **Q-learning** | **Expected Sarsa** |
|---|---|---|---|
| Type | on-policy | off-policy | on- eller off-policy |
| Target for $Q(S_t,A_t)$ | $R_{t+1}+\gamma Q(S_{t+1},A_{t+1})$ | $R_{t+1}+\gamma\max_aQ(S_{t+1},a)$ | $R_{t+1}+\gamma\sum_a\pi(a\mid S_{t+1})Q(S_{t+1},a)$ |
| Estimerer | $q_\pi$ | $q_*$ | $q_\pi$ |
| Bemærkning | varians fra valg af $A_{t+1}$ | maximization bias | ingen varians fra $A_{t+1}$, dyrere |
<!--SR:!2027-01-06,4,170-->

Hvad er forskellen på MC og TD i bias og varians?
?
- **MC**: bruger den faktiske return, så **unbiased**, men **høj varians** (afhænger af mange tilfældige trin)
- **TD**: bruger et estimat i target (**bootstrapping**), så **biased**, men **lavere varians**
- Observeret: TD konvergerer ofte hurtigere. MC har lavest fejl på *tidligere* data, TD på *fremtidig* data
<!--SR:!2027-01-06,4,190-->

Hvordan vælger man blandt bandit-metoderne ($\varepsilon$-greedy, optimistic initial values, UCB, gradient bandit)?
?
- **Nonstationary**: brug konstant $\alpha$ (optimistic initialisation hjælper kun i starten)
- **UCB**: eksplorerer efter usikkerhed, men er svær at udvide til generel RL
- **Gradient bandit**: lærer preferences med baseline $\bar R_t$
- Alle metoder har en optimal parameter-værdi i midten af deres interval (**parameter study**)
<!--SR:!2027-01-03,2,170-->

## Evaluering og tuning

Hvordan sammenligner og evaluerer man RL-algoritmer?
?
- **Learning curves**: gennemsnitlig reward (eller andel af optimale actions) som funktion af trin, **gennemsnit over mange kørsler** (fx 2000 bandit-opgaver à 1000 trin)
- **Parameter study**: performance som funktion af hver metodes parameter
- **RMS-fejl** af value-estimater mod de sande values som funktion af episoder (fx TD vs. MC i random walk)
- Resultater skal vises med figurer ved den mundtlige eksamen
<!--SR:!2027-01-07,5,190-->

Hvilke parametre tuner man i RL, og hvad er effekten?
?
- $\alpha$: step-size (stor: hurtig men støjfuld læring, lille: langsom men stabil)
- $\varepsilon$: mængden af exploration ($\varepsilon$-greedy)
- $c$: exploration i UCB
- $Q_1$: optimistisk startværdi giver tidlig exploration
- $\gamma$: horisont (0: myopic, mod 1: farsighted)
<!--SR:!2027-01-03,4,210-->

Hvilke trin indgår i at designe, evaluere og tune en fuzzy controller?
?
1. Vælg inputs ($e$, $\frac{d}{dt}e$) og output ($u$) samt universes of discourse
2. Definér linguistic variables, values og membership functions
3. Opstil rule-base (fra ekspert eller plantens dynamik)
4. Vælg t-norm/s-norm og defuzzification (COG eller center average)
5. Simulér og evaluér (overshoot, rise time, settling time, steady state error)
6. **Tune**: input/output-gains, membership functions (placering og centre) og evt. flere regler
<!--SR:!2027-01-06,4,210-->

## Valg af teknik

Hvornår bruger man klassisk kontrol, fuzzy control og reinforcement learning?
?
- **Klassisk kontrol**: nøjagtig matematisk model (ODE'er) af processen
- **Fuzzy control**: ingen god model, men en **ekspert eller operatør** kan beskrive reglerne, eller processen er nonlinear
- **RL**: ingen model og ingen færdige regler, men der er et **reward-signal**, og agenten kan lære ved interaktion (fx robotter i ukendte miljøer)
<!--SR:!2027-01-14,15,290-->

## Notation: reinforcement learning

Hvad betyder $S_t$, $A_t$, $R_{t+1}$, $G_t$ og $T$?
?
- $S_t$: state ved tid $t$
- $A_t$: action ved tid $t$
- $R_{t+1}$: reward efter action $A_t$
- $G_t$: (discounted) return fra $t$
- $T$: sidste tidsskridt i en episode
<!--SR:!2027-01-06,5,230-->

Hvad er forskellen på $v_\pi$, $v_*$, $V$ og $q_\pi$, $q_*$, $Q$?
?
- $v_\pi(s)$, $q_\pi(s,a)$: sande values under policy $\pi$
- $v_*(s)$, $q_*(s,a)$: sande **optimale** values
- $V(s)$, $Q(s,a)$: **estimater** (det algoritmerne opdaterer)
<!--SR:!2027-01-10,11,270-->

Hvad betyder $\pi$, $\pi_*$, $\pi'$ og $b$?
?
- $\pi(a\mid s)$: policy (sandsynlighed for action $a$ i state $s$)
- $\pi_*$: optimal policy
- $\pi'$: forbedret policy (efter policy improvement)
- $b$: **behaviour policy** (genererer data i off-policy; $\pi$ er så target)
<!--SR:!2027-01-12,10,270-->

Hvad betyder $\gamma$, $\alpha$, $\varepsilon$, $\theta$ og $c$?
?
- $\gamma$: discount rate
- $\alpha$: step-size/learning rate
- $\varepsilon$: sandsynlighed for exploration
- $\theta$: lille tærskel for stop ($\Delta<\theta$) i DP
- $c$: exploration-parameter i UCB
<!--SR:!2027-01-06,5,230-->

Hvad betyder $\rho$, $\delta$, $\Delta$ og $\mathbb 1$?
?
- $\rho_{t:T-1}$: importance sampling ratio
- $\delta_t$: TD error $R_{t+1}+\gamma V(S_{t+1})-V(S_t)$
- $\Delta$: største ændring i en sweep
- $\mathbb 1_{predicate}$: 1 hvis predikatet er sandt, ellers 0
<!--SR:!2027-01-03,2,150-->

Hvad betyder $\doteq$, $\leftarrow$ og $\arg\max$?
?
- $\doteq$: "er pr. definition lig med"
- $\leftarrow$: tildeling/opdatering (værdien til højre gemmes i variablen til venstre)
- $\arg\max_a f(a)$: den $a$, der giver størst $f(a)$ (i modsætning til $\max_a f(a)$, som er værdien)
<!--SR:!2027-01-11,12,270-->

## Notation: fuzzy logic

Hvad betyder $\mu_A(x)$, $\mathcal U$, $\tilde u$ og $\tilde A^j$?
?
- $\mu_A(x)\in[0,1]$: medlemsgrad af $x$ i den fuzzy set $A$
- $\mathcal U$: universe of discourse
- $\tilde u$: linguistic variable
- $\tilde A^j$: linguistic value (fx "possmall")
<!--SR:!2027-01-14,12,270-->

Hvad betyder $r(t)$, $y(t)$, $u(t)$, $e(t)$, $g_0$, $g_1$ og $h$ i fuzzy control?
?
- $r(t)$: reference, $y(t)$: plant output, $u(t)$: controller output (input til plant)
- $e(t)=r(t)-y(t)$: error
- $g_0$, $g_1$: input-gains (for $e$ og $\frac{d}{dt}e$), $h$: output-gain
<!--SR:!2027-01-13,11,270-->

Hvad betyder $*$, $\oplus$, $b_i$ og $c^i$ i fuzzy systemer?
?
- $*$: t-norm (AND: min eller produkt)
- $\oplus$: s-norm (OR: max eller $a+b-ab$)
- $b_i$: center af en output membership function (COG, center average), eller outputværdien $g_i(\cdot)$ i Sugeno
- $c^i$: center af $i$'te output membership function (med linguistic-numeric værdi $i$)
<!--SR:!2027-01-07,5,230-->
