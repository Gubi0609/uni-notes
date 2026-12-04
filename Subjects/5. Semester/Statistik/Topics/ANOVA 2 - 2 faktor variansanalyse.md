- [[#Introduktion|Introduktion]]
	- [[#Introduktion#Hypotese|Hypotese]]
		- [[#Hypotese#Hypotese for A|Hypotese for A]]
		- [[#Hypotese#Hypotese for B|Hypotese for B]]
		- [[#Hypotese#Hypotese for systematisk interaktion|Hypotese for systematisk interaktion]]
- [[#Sample means|Sample means]]
- [[#Sum of Squares decomposition|Sum of Squares decomposition]]
- [[#ANOVA tabel|ANOVA tabel]]
- [[#Test|Test]]
	- [[#Test#Hvis $H_{0,INT}$ forkastes|Hvis $H_{0,INT}$ forkastes]]
	- [[#Test#Hvis $H_{0,INT}$ accepteres|Hvis $H_{0,INT}$ accepteres]]
		- [[#Hvis $H_{0,INT}$ accepteres#Test $H_{0,A}$|Test $H_{0,A}$]]
		- [[#Hvis $H_{0,INT}$ accepteres#Test $H_{0,B}$|Test $H_{0,B}$]]
		- [[#Hvis $H_{0,INT}$ accepteres#Konklusion|Konklusion]]

# Introduktion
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
$$\mu_{ij}=\mu+\tau_i+\beta_j+\gamma_{ij}$$
hvor $\mu$ er overall mean, $\tau_i$ er _faktor effekt A_, $\beta_j$ er _faktor B effekt_, og $\gamma_{ij}=\tau_i\beta_j$ er _systematisk interaktion_.

## Hypotese

### Hypotese for A
$$H_{0,A}:\quad \text{alle } \tau_i=0\rightarrow \quad \forall \tau_i=0$$
$$H_{1,A}:\quad \text{mindst en } \tau_i\neq 0\rightarrow\quad \exists \tau_i\neq 0$$
### Hypotese for B
$$H_{0,B}:\quad \forall \beta_j=0$$
$$H_{1,B}:\quad \exists\beta_j\neq0$$
### Hypotese for systematisk interaktion
$$H_{0,int}:\quad \forall \gamma_{ij}=0$$
$$H_{1, int}\quad \exists \gamma_{ij}\neq 0$$
Hvis $H_{0,int}$ accepteres, kan vi fjerne $\gamma_{ij}$ fra vores udregninger og gøre det hele meget mere simpelt.

# Sample means
Vi kan tage en sample mean for hele sættet (overall sample mean)
$$\bar x=\frac 1 N\sum_{i=1}^a\sum_{j=1}^b\sum_{k=1}^n X_{ijk}$$
Vi kan også finde en sample mean for _hver population_ $\bar x_{ij}$
$$\bar x_{ij}= \frac 1 n \sum_{k=1}^n X_{ijk}$$
Til sidst kan vi også lave hhv rækkevis og søjlevis sample mean
$$\bar x_{i\bullet}=\frac 1 {bn}\sum_{j=1}^b \sum_{k=1}^n X_{ijk}$$
$$\bar x_{\bullet j}=\frac 1 {an}\sum_{i=1}^a \sum_{k=1}^n X_{ijk}$$

Den "bullet" $\bullet$ vi skriver før hhv søjle- og rækkevis sample mean er bare en placeholder. Vi tager enten mean over $i$ eller over $j$.

# Sum of Squares decomposition
$$\underset{\text{Total}}{(x_{ijk}-\bar x)}=\underset{\text{Within}}{(x_{ijk}-\bar x_{ij})}+\underset{\text{Between A}}{(\bar x_{i\bullet} - \bar x)}+\underset{\text{Between B}}{(\bar x_{\bullet j} -\bar x)}+\underset{\text{Interaktion}}{(\bar x_{ij} - \bar x_{i\bullet} - \bar x_{\bullet j}+\bar x)}$$

For at opfylde _sum of squares_ skal vi summere over $i$, $j$, $k$ samt kvadere.
$$SS_T=\sum_i\sum_j\sum_k(x_{ijk}-\bar x)^2$$
$$SS_W=\sum_i\sum_j\sum_k (x_{ijk} \bar x_{ij})^2$$
$$SS_{BA}=\sum_i\sum_j\sum_k (\bar x_{i\bullet}-\bar x)^2\Rightarrow bn\sum_i(\bar x_{i\bullet}-\bar x)^2$$
$$SS_{BB}=\sum_i\sum_j\sum_k(\bar x_{\bullet j}-\bar x)\Rightarrow an\sum_j(\bar x_{\bullet j} -\bar x)^2$$
$$SS_{INT}=\sum_i\sum_j\sum_k (\bar x_{ij}-\bar x_{i\bullet}-\bar x_{\bullet j} + \bar x)^2\Rightarrow n\sum_i\sum_j(\bar x_{ij}-\bar x_{i\bullet}-\bar x_{\bullet j} + \bar x)^2$$

Så får vi til sidst
$$\underset{\text{Total}}{SS_T}=\underset{\text{Within}}{SS_W}+\underset{\text{Between A}}{SS_{BA}}+\underset{\text{Between B}}{SS_{BB}}+\underset{\text{Interaktion}}{SS_{INT}}$$

# ANOVA tabel
Vi kan nu begynde at sammensætte vores ANOVA tabel

| $Variation$             | $SS$       | $df$         | $S^2$                                  | $H_0$       | $TS$              |
| ----------------------- | ---------- | ------------ | -------------------------------------- | ----------- | ----------------- |
| Between A               | $SS_{BA}$  | $a-1$        | $S_A^2=\frac {SS_{BA}}{df_{BA}}$       | $H_{0,A}$   | $S_A^2/S_W^2$     |
| Between B               | $SS_{BB}$  | $b-1$        | $S_B^2=\frac {SS_{BB}}{df_{BB}}$       | $H_{0,B}$   | $S_B^2/S_W^2$     |
| Interaktion             | $SS_{INT}$ | $(a-1)(b-1)$ | $S_{INT}^2=\frac {SS_{INT}}{df_{INT}}$ | $H_{0,INT}$ | $S_{INT}^2/S_W^2$ |
| Within (Error i matlab) | $SS_W$     | $N-ab$       | $S_W^2=\frac {SS_{W}}{df_{W}}$         |             |                   |
| Total                   | $SS_T$     | $N-1$        | $S_T^2=\frac {SS_{T}}{df_{T}}$         |             |                   |

hvor $df$ er Degrees of Freedom. Ved at kigge på ligningerne for $SS$ kan vi finde ud af hvad frihedsgraderne er. Frihedsgraderne for $SS_{INT}$ kan godt være lidt svære, så vi kan i stedet sige $df_T=df_{BA}+df_{BB}+df_{INT}+df_W$ og så isolere $df_{INT}$-

Da $SS$ er chi-i-anden fordelt, må $TS$ være fischer fordel.

# Test
$$F_0=\frac {S_{INT}^2}{S_W^2}\sim F((a-1)(b-1),N-ab)$$
![[Pasted image 20261204093444.png]]

Emten vælg $\alpha$ : forkast $H_{0, INT}$ hvis
$$f_0>F((a-1)(b-1),N-ab)_\alpha$$
Eller beregn $p$-værdi
$$p\text{-value}=P\left(F\left((a-1)(b-1),N-ab\right)>f_0\right)$$
Hvis det er en lille $p$-værdi, forkaster vi $H_0$.

## Hvis $H_{0,INT}$ forkastes
Hvis $H_0$ forkastes **stopper** vi, da vi så ikke kan teste for faktor A og B.
Vi laver så en ny model
$$\widehat\mu=\bar x,\quad \widehat \sigma^2=S_W^2$$

## Hvis $H_{0,INT}$ accepteres
Hvis $H_{0,INT}$ accepteres, betyder det at
$$\forall \gamma_{ij}=0$$
hvilket betyder at der _ikke er nogen interaktioner_. Vi kan således fortsætte med at teste $H_{0,A}$ og $H_{0,B}$

### Test $H_{0,A}$
$$F_0=\frac {S_A^2}{S_W^2}\sim F(a-1, N-ab)$$
Vi tester på samme måde som vi gjorde for $H_{0,INT}$
### Test $H_{0,B}$
$$F_0=\frac {S_B^2}{S_W^2}\sim F(b-a, N-ab)$$
Vi tester på samme måde som vi gjorde for $H_{0,INT}$
### Konklusion
Eftersom $H_{0,A}$ og $H_{0,B}$ begge har to udfald, er der i alt _fire cases_

|                   | Accept $H_{0,B}$                                                                                                           | Forkast $H_{0,B}$                                                                                                              |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Accept $H_{0,A}$  | $\begin{array}{}\mu_{ij}=\mu & \widehat \mu= \bar x \\ \quad \tau_i=0 & \beta_i=0\end{array}$                              | $\begin{array}{} \mu_{ij} = \mu + \beta_j & \widehat \mu_{ij} = \bar x_{\bullet j} \\ \tau_i = 0 & \beta_j \neq 0 \end{array}$ |
| Forkast $H_{0,A}$ | $\begin{array}{}\mu_{ij} = \mu + \tau_i & \widehat \mu_{ij} = \bar x_{i\bullet} \\ \tau_i\neq 0 & \beta_j = 0 \end{array}$ | $\begin{array}{} \mu_{ij}= \mu+\tau_i +\beta_j & \widehat \mu_{ij} = \bar x \\ \tau_i \neq 0 & \beta_j \neq 0\end{array}$      |

