
---
**Date:** 2026-12-04

## Preparation

>[!TODO] HOMEWORK
>- [ ] 

> [!DANGER] EXERCISES
> - [ ] 14.3.1, 14.3.2, 14.3.3a-d, 14.3.7

---
# Relevant documents
[[Agenda lecture 12.pdf]]
[[Lektion 12 slides.pdf]]
[[Solutions lecture 12 v2.pdf]]

# Topics
[[ANOVA 2 - 2 faktor variansanalyse]]

# Notes

![[Pasted image 20261204100605.png]]

- a.
Eftersom vi har vores data i en 2D tabel, har vi ANOVA 2.

ANOVA 2 har tre hypotese kategorier, som er følgende:
**Hypotese for A**
Hvor A er _Glass type_
$$H_{0,A}:\quad \text{alle } \tau_i=0\rightarrow \quad \forall \tau_i=0$$
$$H_{1,A}:\quad \text{mindst en } \tau_i\neq 0\rightarrow\quad \exists \tau_i\neq 0$$
Hvis $H_{0,A}$ accepteres, har glass type _ingen indflydelse_ på lysstyrken af en fjernsyns tube (målt som strøm).

**Hypotese for B**
Hvor B er _Phosphor type_
$$H_{0,B}:\quad \forall \beta_j=0$$
$$H_{1,B}:\quad \exists\beta_j\neq0$$
Hvis $H_{0,B}$ accepteres, har phosphor type _ingen indflydelse_ på lysstyrken af en fjernsyns tube (målt som strøm).

**Hypotese for systematisk interaktion**
$$H_{0,int}:\quad \forall \gamma_{ij}=0$$
$$H_{1, int}\quad \exists \gamma_{ij}\neq 0$$
Hvis $H_{0,int}$ accepteres, kan vi fjerne $\gamma_{ij}$ fra vores udregninger og gøre det hele meget mere simpelt.

- b.
![[Pasted image 20261204102759.png]]

`Prob>F` må være p-værdien...
Standard for en lille p-værdi er 5%.

Eftersom $p_\beta=0.0044<0.05$ forkaster vi $H_{0,B}$
Eftersom $p_\tau=0<0.05$ forkaster vi $H_{0,A}$
Eftersom $p_{INT} =0.3178>0.05$ accepterer vi $H_{0,INT}$

Eftersom både $H_{0,A}$ og $H_{0,B}$ _forkastes_, betyder det at **både glass og phosphor type har en indlydelse** på lysstyrken af en fjernsyns (målt i strøm).
Eftersom $H_{0,INT}$ accepteres, betyder det at interactionen af de to ikke har nogen indflydelse.

- c.
![[Pasted image 20261204104556.png]]

Vi kan se ud fra normal plottet at antagelsen om normalfordeling er rigtig. Der er desuden lidt mere variation i glass type 2 og phosphor type 2.

```matlab
%% 14.3.1
clear; clc; close all;

phos1 = [280 290 285 230 235 240];
phos2 = [300 310 295 260 240 235];
phos3 = [290 285 290 220 225 230];

data = [phos1' phos2' phos3'];

% The number of data in each glass/phosphor
reps = 3;

glassTypes = 2;
phosTypes = 3;

% b: Test hypotheses
anova2(data, reps)

% c: Plot residuals
% Residuals
y = data(:);    % all 18 observations in one column

% Phosphor and glass type for each observation
phos  = repelem((1:phosTypes)', glassTypes*reps);
glass = repmat(repelem((1:glassTypes)', reps), phosTypes, 1);

% Additive model (no interaction):
% fitted = glass mean + phosphor mean - overall mean
glassMean = accumarray(glass, y, [], @mean);
phosMean  = accumarray(phos,  y, [], @mean);
fitted = glassMean(glass) + phosMean(phos) - mean(y);
res = y - fitted;

% Plots
figure('Position', [100 100 800 800]);

subplot(2,2,1)
scatter(phos, res, 'b', 'filled')
yline(0, '--');
xlim([0.9 3.1])
xlabel('Phosphor type'), ylabel('Residuals')
title('Residuals vs phosphor type')

subplot(2,2,2)
scatter(glass, res, 'b', 'filled')
yline(0, '--');
xlim([0.9 2.1])
xlabel('Glass type'), ylabel('Residuals')
title('Residuals vs glass type')

subplot(2,2,3)
normplot(res)

subplot(2,2,4)
scatter(y, res, 'b', 'filled')    % y matches your teacher's plot, see below
yline(0, '--');
xlabel('Fitted value'), ylabel('Residuals')
title('Residuals vs fitted value')
```


![[Pasted image 20261204100618.png]]

- a.
Eftersom vi har vores data i en 2D tabel, har vi ANOVA 2.

ANOVA 2 har tre hypotese kategorier, som er følgende:
**Hypotese for A**
Hvor A er _Paint types_
$$H_{0,A}:\quad \text{alle } \tau_i=0\rightarrow \quad \forall \tau_i=0$$
$$H_{1,A}:\quad \text{mindst en } \tau_i\neq 0\rightarrow\quad \exists \tau_i\neq 0$$
Hvis $H_{0,A}$ accepteres, har paint type _ingen indflydelse_ på overfladen af metal dele.

**Hypotese for B**
Hvor B er _Drying times_
$$H_{0,B}:\quad \forall \beta_j=0$$
$$H_{1,B}:\quad \exists\beta_j\neq0$$
Hvis $H_{0,B}$ accepteres, har drying time _ingen indflydelse_ på overfladen af metal dele.

**Hypotese for systematisk interaktion**
$$H_{0,int}:\quad \forall \gamma_{ij}=0$$
$$H_{1, int}\quad \exists \gamma_{ij}\neq 0$$
Hvis $H_{0,int}$ accepteres, kan vi fjerne $\gamma_{ij}$ fra vores udregninger og gøre det hele meget mere simpelt.

- b.
![[Pasted image 20261204110855.png]]

Eftersom $p_\beta = 0.9296 > 0.05$ accepteres $H_{0,B}$
Eftersom $p_{\alpha}=0.193>0.05$ accepteres $H_{0,A}$
Eftersom $p_{INT}=0.026<0.05$ forkastes $H_{0,INT}$

Vi kan ud fra dette konkludere at de individuelle variable (paint type og drying times) _ikke har nogen indflydelse_, men interaktionen mellem de to _har en indflydelse_.

- c.
![[Pasted image 20261204112007.png]]

```matlab
%% 14.3.2
clear; clc; close all;
dry20 = [74 64 50 92 86 68];
dry25 = [73 61 44 98 73 88];
dry30 = [78 85 92 66 45 85];
data = [dry20' dry25' dry30'];

reps = 3;
dryTimes = [20 25 30];      % actual times, used on the x-axis
numTimes = numel(dryTimes); % 3
paintTypes = 2;

% b: Test hypotheses
anova2(data, reps)

% c: Residuals
y = data(:);    % all 18 observations in one column

% Drying time and paint type for each observation
dryIdx = repelem((1:numTimes)', paintTypes*reps);   % 1, 2, 3
dry    = dryTimes(dryIdx)';                         % 20, 25, 30
paint  = repmat(repelem((1:paintTypes)', reps), numTimes, 1);

% Model with interaction: fitted value = mean of each paint/time cell
cellMeans = accumarray([paint dryIdx], y, [], @mean);   % 2x3 matrix
fitted = cellMeans(sub2ind(size(cellMeans), paint, dryIdx));
res = y - fitted;

% Plots
figure('Position', [100 100 800 800]);

subplot(2,2,1)
scatter(dry, res, 'b', 'filled')
yline(0, '--');
xlim([19 31]), xticks(dryTimes)
xlabel('Drying time (min)'), ylabel('Residuals')
title('Residuals vs drying time')

subplot(2,2,2)
scatter(paint, res, 'b', 'filled')
yline(0, '--');
xlim([0.9 2.1]), xticks(1:paintTypes)
xlabel('Paint type'), ylabel('Residuals')
title('Residuals vs paint type')

subplot(2,2,3)
normplot(res)

subplot(2,2,4)
scatter(fitted, res, 'b', 'filled')
yline(0, '--');
xlabel('Fitted value'), ylabel('Residuals')
title('Residuals vs fitted value')
```

![[Pasted image 20261204100638.png]]
![[Pasted image 20261204100712.png]]


![[Pasted image 20261204100731.png]]



---
#lecture 