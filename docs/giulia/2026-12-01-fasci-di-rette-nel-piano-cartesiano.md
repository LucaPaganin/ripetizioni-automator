---
titolo: Fasci di rette nel piano cartesiano
data: '2026-12-01'
studente: Giulia
materia: matematica
argomento: Geometria analitica
sottoargomenti:
- Equazione della retta
- Fascio improprio di rette
- Fascio proprio di rette
- Rette parallele e perpendicolari
esercizi:
- 357
- 358
errori_tipici:
- Confondere l'appartenenza di un punto con la verifica algebrica sostituendo le coordinate
  e dimenticando che il risultato deve essere un'identità (es. 1=0 falso)
fonte: https://drive.google.com/file/d/1Gt7AbiAZc674-Bkj3shp5bcJoq8-ILbd/view?usp=drivesdk
generato: '2026-12-02'
---

# Fasci di rette nel piano cartesiano

## Formule chiave

- **Equazione generale della retta:**
  $$ax + by + c = 0$$
  dove $x, y$ sono le coordinate dei punti e $a, b, c$ sono parametri.

- **Relazione tra forma implicita ed esplicita:**
  Data $ax + by + c = 0$, se $b \neq 0$:
  $$y = -\frac{a}{b}x - \frac{c}{b}$$
  dove il coefficiente angolare è $m = -\frac{a}{b}$ e l'intercetta è $q = -\frac{c}{b}$.

- **Equazione della retta passante per due punti $P_1(x_1, y_1)$ e $P_2(x_2, y_2)$:**
  $$\frac{y - y_1}{y_2 - y_1} = \frac{x - x_1}{x_2 - x_1}$$

- **Equazione del fascio proprio passante per un punto $P_0(x_0, y_0)$:**
  $$y - y_0 = m(x - x_0)$$

- **Condizione di parallelismo:**
  Due rette con coefficienti angolari $m_1$ e $m_2$ sono parallele se:
  $$m_1 = m_2$$

- **Condizione di perpendicolarità:**
  Due rette con coefficienti angolari $m_1$ e $m_2$ sono perpendicolari se:
  $$m_1 \cdot m_2 = -1 \implies m_2 = -\frac{1}{m_1}$$

---

## Esercizio 357

Dato il fascio di rette generato dalle rette di equazioni $r: x - y = 0$ e $s: 2x - 3y + 1 = 0$, determina:
a. le rette parallele agli assi cartesiani;
b. la retta passante per l'origine;
c. la retta parallela alla retta di equazione $x - 3y + 1 = 0$;
d. la retta perpendicolare alla retta di equazione $x - 3y + 1 = 0$.

*(Risultati: a. $x = 1, y = 1$; b. $x - y = 0$; c. $x - 3y + 2 = 0$; d. $3x + y - 4 = 0$)*

### Svolgimento

**Ricerca del centro del fascio $P_0$:**
Mettiamo a sistema le equazioni delle due rette generatori:
$$r: x - y = 0 \implies y = x$$
$$s: 2x - 3y + 1 = 0 \implies 3y = 2x + 1 \implies y = \frac{2}{3}x + \frac{1}{3}$$

Risolviamo il sistema:
$$\begin{cases} y = x \\ y = \frac{2}{3}x + \frac{1}{3} \end{cases} \implies x = \frac{2}{3}x + \frac{1}{3} \implies \frac{1}{3}x = \frac{1}{3} \implies x = 1$$
Poiché $y = x$, otteniamo $y = 1$.
Il centro del fascio è il punto $P_0(1, 1)$.

Scriviamo l'equazione del fascio in forma parametrica o con il coefficiente angolare $m$:
$$y - 1 = m(x - 1)$$

**a. Rette parallele agli assi cartesiani:**
- Retta parallela all'asse $x$ (orizzontale): si ottiene ponendo $m = 0$.
  $$y - 1 = 0(x - 1) \implies \boxed{y = 1}$$
- Retta parallela all'asse $y$ (verticale): si ottiene per $m \to \infty$ (o considerando la forma del fascio generale).
  $$\boxed{x = 1}$$

**b. Retta passante per l'origine $(0,0)$:**
La retta generatrice $r$ ($x - y = 0$) passa già per l'origine. Verifichiamo imponendo il passaggio per $(0,0)$ nel fascio:
$$0 - 1 = m(0 - 1) \implies -1 = -m \implies m = 1$$
Sostituendo $m = 1$:
$$y - 1 = 1(x - 1) \implies y - 1 = x - 1 \implies \boxed{x - y = 0}$$

**c. Retta parallela a $x - 3y + 1 = 0$:**
Troviamo il coefficiente angolare della retta data:
$$3y = x + 1 \implies y = \frac{1}{3}x + \frac{1}{3} \implies m = \frac{1}{3}$$
Imponiamo la condizione di parallelismo ($m_2 = m_1 = \frac{1}{3}$) nel fascio:
$$y - 1 = \frac{1}{3}(x - 1)$$
$$y - 1 = \frac{1}{3}x - \frac{1}{3}$$
$$y = \frac{1}{3}x - \frac{1}{3} + 1 \implies y = \frac{1}{3}x + \frac{2}{3}$$
In forma implicita:
$$3y = x + 2 \implies \boxed{x - 3y + 2 = 0}$$

**d. Retta perpendicolare a $x - 3y + 1 = 0$:**
Il coefficiente angolare della retta data è $m = \frac{1}{3}$. Il coefficiente angolare perpendicolare sarà:
$$m' = -\frac{1}{\frac{1}{3}} = -3$$
Applichiamo la formula del fascio con $m = -3$:
$$y - 1 = -3(x - 1)$$
$$y - 1 = -3x + 3$$
$$y = -3x + 3 + 1 \implies y = -3x + 4$$
In forma implicita:
$$\boxed{3x + y - 4 = 0}$$

---

## Esercizio 358

Dato il fascio proprio di rette di equazione $(k-1)x + (k+1)y - 2 = 0$, determina:
a. il centro e le generatrici;
b. la retta del fascio passante per il punto $P(1, -2)$;
c. le rette del fascio parallele agli assi cartesiani;
d. la retta del fascio parallela alla retta di equazione $x + 4y - 1 = 0$;
e. la retta del fascio perpendicolare alla retta di equazione $x + 4y - 1 = 0$.

*(Risultati: a. $(-1, 1), x + y = 0, x - y + 2 = 0$; b. $3x + 2y + 1 = 0$; c. $x = -1, y = 1$; d. $x + 4y - 3 = 0$; e. $4x - y + 5 = 0$)*

### Svolgimento

**a. Centro e generatrici:**
Raccogliamo il parametro $k$ nell'equazione del fascio:
$$(k-1)x + (k+1)y - 2 = 0$$
$$kx - x + ky + y - 2 = 0$$
$$k(x + y) + (-x + y - 2) = 0$$

Le rette generatori si ottengono ponendo a zero i coefficienti di $k$:
$$\begin{cases} x + y = 0 \\ -x + y - 2 = 0 \end{cases}$$
Sommiamo le due equazioni per trovare il centro:
$$(x + y) + (-x + y - 2) = 0 \implies 2y - 2 = 0 \implies y = 1$$
Sostituendo $y = 1$ nella prima equazione:
$$x + 1 = 0 \implies x = -1$$
Il centro del fascio è $P(-1, 1)$.

---

## ⚠️ Errori da evitare

- Quando si verifica l'appartenenza di un punto $P_3(1,3)$ a una retta $r: y - 2x = 0$, sostituendo le coordinate si ottiene $3 - 2(1) = 0 \implies 1 = 0$, che è **FALSO**. Di conseguenza $P_3 \notin r$. Non bisogna concludere frettolosamente che l'equazione è verificata se si arriva a un'identità falsa.

---

## Materiale generato

### Riepilogo
Il documento analizza le basi della geometria analitica nel piano: dall'equazione generale della retta e la sua conversione in forma esplicita, fino allo studio dei fasci di rette propri e impropri, calcolandone centri, condizioni di parallelismo e perpendicolarità.

### Esercizi simili

1. **Esercizio A:** Trovare l'equazione della retta passante per i punti $A(2, 3)$ e $B(4, 7)$.
   <details><summary>Soluzione</summary>
   Utilizziamo la formula del passaggio per due punti:
   $$\frac{y - 3}{7 - 3} = \frac{x - 2}{4 - 2} \implies \frac{y - 3}{4} = \frac{x - 2}{2}$$
   Semplificando i denominatori:
   $$y - 3 = 2(x - 2) \implies y - 3 = 2x - 4 \implies \boxed{2x - y - 1 = 0}$$
   </details>

2. **Esercizio B:** Dato il fascio di rette di equazione $(2k-1)x + (k+1)y - 3 = 0$, determina il centro del fascio.
   <details><summary>Soluzione</summary>
   Raccogliamo il parametro $k$:
   $$2kx - x + ky + y - 3 = 0 \implies k(2x + y) + (-x + y - 3) = 0$$
   Mettiamo a sistema le generatori:
   $$\begin{cases} 2x + y = 0 \\ -x + y - 3 = 0 \end{cases} \implies \begin{cases} y = -2x \\ -x - 2x - 3 = 0 \end{cases}$$
   Dalla seconda equazione: $-3x = 3 \implies x = -1$.
   Sostituendo nella prima: $y = -2(-1) = 2$.
   Il centro del fascio è $\boxed{(-1, 2)}$.
   </details>

3. **Esercizio C:** Trovare la retta passante per il punto $P(2, -1)$ e perpendicolare alla retta $2x - 4y + 5 = 0$.
   <details><summary>Soluzione</summary>
   Troviamo il coefficiente angolare della retta data:
   $$4y = 2x + 5 \implies y = \frac{1}{2}x + \frac{5}{4} \implies m = \frac{1}{2}$$
   Il coefficiente angolare perpendicolare è $m' = -\frac{1}{1/2} = -2$.
   Applichiamo la formula del fascio proprio nel punto $P(2, -1)$:
   $$y - (-1) = -2(x - 2) \implies y + 1 = -2x + 4 \implies \boxed{2x + y - 3 = 0}$$
   </details>

### Flashcard
- **D:** Qual è la formula per trovare il coefficiente angolare $m$ partendo dall'equazione implicita $ax + by + c = 0$? — **R:** $m = -\frac{a}{b}$ (con $b \neq 0$).
- **D:** Qual è la condizione di parallelismo tra due rette di coefficienti angolari $m_1$ e $m_2$? — **R:** $m_1 = m_2$.
- **D:** Come si calcola il coefficiente angolare di una retta perpendicolare a una nota di coefficiente $m$? — **R:** $m' = -\frac{1}{m}$.
- **D:** Qual è l'equazione del fascio proprio di rette passante per un punto $P(x_0, y_0)$? — **R:** $y - y_0 = m(x - x_0)$.
