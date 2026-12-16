---
titolo: Fasci di rette e circonferenze nel piano cartesiano
data: '2026-12-15'
studente: Giulia
materia: matematica
argomento: Geometria analitica
sottoargomenti:
- Fasci di rette
- Equazione della circonferenza
- Posizioni reciproche tra circonferenze
- Posizioni reciproche tra retta e circonferenza
- Rette tangenti condotte da un punto esterno
esercizi: []
errori_tipici: []
fonte: https://drive.google.com/file/d/1IhsXWXI55j2QY6nR21-CSOE50T7HY7Tp/view?usp=drivesdk
generato: '2026-12-16'
---

# Fasci di rette e circonferenze nel piano cartesiano

## Formule chiave

### Fascio di rette generato da due rette
Dandole due rette $r$ e $s$:
$$r: ax + by + c = 0$$
$$s: a'x + b'y + c' = 0$$

Il **fascio di rette** generato da $r$ ed $s$ si scrive come:
$$ax + by + c + k(a'x + b'y + c') = 0 \quad (k \in \mathbb{R})$$

* Se $k = 0$, si ottiene la retta $r$.
* Dividendo per $k$ (con $k \neq 0$):
$$\frac{1}{k}(ax + by + c) + a'x + b'y + c' = 0$$
Quando $k$ è molto grande, $\frac{1}{k} \to 0$ e il fascio tende alla retta $s$ (senza mai arrivarci):
$$\lim_{k \to +\infty} \left[\frac{1}{k}(ax + by + c) + a'x + b'y + c'\right] = a'x + b'y + c'$$

In forma generale, raggruppando i termini in $x$ e $y$:
$$(a + ka')x + (b + kb')y + c + kc' = 0$$
* $A(k) = a + ka'$
* $B(k) = b + kb'$
* $C(k) = c + kc'$

Il coefficiente angolare del fascio (quando $B(k) \neq 0$) è:
$$m(k) = -\frac{a + ka'}{b + kb'}$$

---

### Circonferenza nel piano cartesiano
L'equazione generale di una circonferenza è:
$$\gamma: x^2 + y^2 + ax + by + c = 0$$

Completando i quadrati per $x$ e per $y$:
$$x^2 + ax = x^2 + 2\left(\frac{a}{2}\right)x = x^2 + 2\left(\frac{a}{2}\right)x + \left(\frac{a}{2}\right)^2 - \left(\frac{a}{2}\right)^2 = \left(x + \frac{a}{2}\right)^2 - \left(\frac{a}{2}\right)^2$$
$$y^2 + by = \left(y + \frac{b}{2}\right)^2 - \left(\frac{b}{2}\right)^2$$

Sostituendo nell'equazione della circonferenza si ottiene la forma canonica:
$$\left(x + \frac{a}{2}\right)^2 + \left(y + \frac{b}{2}\right)^2 = \frac{a^2}{4} + \frac{b^2}{4} - c$$

Confrontandola con l'equazione con centro e raggio $(x - x_c)^2 + (y - y_c)^2 = r^2$:
* Coordinate del centro $C(x_c, y_c)$:
$$x_c = -\frac{a}{2}, \quad y_c = -\frac{b}{2}$$
* Raggio $r$:
$$r = \sqrt{\frac{a^2}{4} + \frac{b^2}{4} - c}$$

#### Condizione di esistenza della circonferenza
Il raggio è definito se il radicando è strettamente maggiore di zero:
$$\frac{a^2}{4} + \frac{b^2}{4} > c \iff 4c < a^2 + b^2$$

In base al segno di $\frac{a^2}{4} + \frac{b^2}{4} - c$:
1. **$\frac{a^2}{4} + \frac{b^2}{4} > c$** ($a^2 + b^2 > 4c$): la circonferenza è reale e non degenere ($r > 0$).
2. **$\frac{a^2}{4} + \frac{b^2}{4} = c$** ($a^2 + b^2 = 4c$): la circonferenza è degenere in un punto ($r = 0$), l'unica soluzione è il centro $C(x_c, y_c)$.
3. **$\frac{a^2}{4} + \frac{b^2}{4} < c$** ($a^2 + b^2 < 4c$): la circonferenza non esiste nel piano reale ($\nexists x, y \in \mathbb{R}$ che soddisfano l'equazione, poiché la somma di quadrati sarebbe negativa).

---

### Posizioni reciproche tra due circonferenze
Dato il sistema formato dalle due circonferenze $\gamma_1$ e $\gamma_2$ di centri $C_1, C_2$ e raggi $r_1, r_2$:
$$\begin{cases} \gamma_1: (x - x_{c_1})^2 + (y - y_{c_1})^2 = r_1^2 \\ \gamma_2: (x - x_{c_2})^2 + (y - y_{c_2})^2 = r_2^2 \end{cases}$$

* **Esterne:** $d(C_1, C_2) > r_1 + r_2$ (nessuna soluzione, $\emptyset$).
* **Tangenti:** $d(C_1, C_2) = r_1 + r_2$ oppure $|r_1 - r_2|$ (1 sola soluzione, punto di tangenza $P$).
* **Secanti:** $|r_1 - r_2| < d(C_1, C_2) < r_1 + r_2$ (2 soluzioni distinte $P_1, P_2$).

---

### Posizioni reciproche tra retta e circonferenza
Mettendo a sistema l'equazione della circonferenza e della retta si ottiene un'equazione di secondo grado con discriminante $\Delta$:
* **Esterna:** $\Delta < 0$ (nessuna soluzione).
* **Tangente:** $\Delta = 0$ (1 soluzione doppia $P$, equazione di primo grado risolutiva con $\Delta = 0$, $x_{1,2} = -\frac{b}{2}$).
* **Secante:** $\Delta > 0$ (2 soluzioni distinte).

---

## Esercizio: Rette tangenti a una circonferenza passanti per un punto esterno

Determinare le equazioni delle rette tangenti alla circonferenza $\gamma: x^2 + y^2 = 1$ condotte dal punto $P(2,0)$.

### Svolgimento
1. Scriviamo il fascio proprio di rette passante per $P(2,0)$:
$$y - y_0 = m(x - x_0) \implies y - 0 = m(x - 2) \implies y = m(x - 2)$$

2. Mettiamo a sistema la circonferenza e il fascio di rette:
$$\begin{cases} x^2 + y^2 = 1 \\ y = m(x - 2) \end{cases}$$

3. Sostituiamo la $y$ della seconda equazione nella prima:
$$x^2 + m^2(x - 2)^2 - 1 = 0$$
$$x^2 + m^2(x^2 - 4x + 4) - 1 = 0$$
$$x^2 + m^2 x^2 - 4m^2 x + 4m^2 - 1 = 0$$
$$(1 + m^2)x^2 - (4m^2)x + (4m^2 - 1) = 0$$

Abbiamo un'equazione di secondo grado in $x$ del tipo $ax^2 + bx + c = 0$ dove:
* $a = 1 + m^2$
* $b = -4m^2$
* $c = 4m^2 - 1$

4. Calcoliamo il discriminante $\Delta = b^2 - 4ac$:
$$\Delta = (-4m^2)^2 - 4(1 + m^2)(4m^2 - 1)$$
$$\Delta = 16m^4 - 4(4m^2 - 1 + 4m^4 - m^2)$$
$$\Delta = 16m^4 - 4(3m^2 + 4m^4 - 1)$$
$$\Delta = 16m^4 - 12m^2 - 16m^4 + 4$$
$$\Delta = -12m^2 + 4 = 4(1 - 3m^2)$$

5. Imponiamo la condizione di tangenza $\Delta = 0$:
$$4(1 - 3m^2) = 0 \implies 1 - 3m^2 = 0 \implies 3m^2 = 1$$
$$m^2 = \frac{1}{3} \implies m = \pm\sqrt{\frac{1}{3}} = \pm\frac{1}{\sqrt{3}}$$

6. Sostituiamo i valori di $m$ trovati nell'equazione del fascio:
* Per $m_1 = \frac{1}{\sqrt{3}}$:
  $$y = \frac{1}{\sqrt{3}}(x - 2) \implies \boxed{y = \frac{1}{\sqrt{3}}x - \frac{2}{\sqrt{3}}}$$
* Per $m_2 = -\frac{1}{\sqrt{3}}$:
  $$y = -\frac{1}{\sqrt{3}}(x - 2) \implies \boxed{y = -\frac{1}{\sqrt{3}}x + \frac{2}{\sqrt{3}}}$$

---

## ⚠️ Errori da evitare

* Dimenticare di verificare la condizione di esistenza della circonferenza ($a^2 + b^2 > 4c$): se il risultato algebrico porta a un raggio con radicando negativo o a una somma di quadrati uguale a un numero negativo, l'insieme delle soluzioni è vuoto ($\nexists x, y \in \mathbb{R}$).
* Sbagliare i segni nel completamento dei quadrati per trovare le coordinate del centro $C\left(-\frac{a}{2}, -\frac{b}{2}\right)$.

---
## Materiale generato

### Riepilogo
La lezione tratta la teoria dei fasci di rette generati da due equazioni lineari e l'intera geometria analitica della circonferenza. Vengono analizzate la forma canonica, le condizioni di esistenza del raggio, le posizioni reciproche tra circonferenze e tra retta e circonferenza, concludendo con un esercizio pratico sul calcolo delle rette tangenti condotte da un punto esterno tramite lo studio del discriminante $\Delta$.

### Esercizi simili

1. Trovare centro e raggio della circonferenza di equazione $\gamma: x^2 + y^2 - 4x + 6y - 3 = 0$.
   <details><summary>Soluzione</summary>
   Utilizzando le formule $x_c = -\frac{a}{2}$ e $y_c = -\frac{b}{2}$:
   $a = -4 \implies x_c = 2$
   $b = 6 \implies y_c = -3$
   Il centro è $C(2, -3)$.
   Il raggio è $r = \sqrt{\frac{a^2}{4} + \frac{b^2}{4} - c} = \sqrt{\frac{(-4)^2}{4} + \frac{6^2}{4} - (-3)} = \sqrt{4 + 9 + 3} = \sqrt{16} = \boxed{4}$.
   </details>

2. Determinare la posizione reciproca tra la circonferenza $\gamma: x^2 + y^2 - 4 = 0$ e la retta $r: y = x + 3$.
   <details><summary>Soluzione</summary>
   Mettiamo a sistema retta e circonferenza:
   $\begin{cases} x^2 + y^2 - 4 = 0 \\ y = x + 3 \end{cases}$
   Sostituendo:
   $x^2 + (x + 3)^2 - 4 = 0 \implies x^2 + x^2 + 6x + 9 - 4 = 0 \implies 2x^2 + 6x + 5 = 0$.
   Calcoliamo il $\Delta$:
   $\Delta = 6^2 - 4(2)(5) = 36 - 40 = -4 < 0$.
   Poiché $\Delta < 0$, la retta è \textbf{esterna} alla circonferenza.
   </details>

3. Scrivere l'equazione della circonferenza di centro $C(1, 2)$ e raggio $r = 3$.
   <details><summary>Soluzione</summary>
   Usiamo l'equazione canonica $(x - x_c)^2 + (y - y_c)^2 = r^2$:
   $(x - 1)^2 + (y - 2)^2 = 3^2$
   $x^2 - 2x + 1 + y^2 - 4y + 4 = 9$
   $\boxed{x^2 + y^2 - 2x - 4y - 4 = 0}$
   </details>

### Flashcard
- **D:** Qual è la formula per trovare il centro $C(x_c, y_c)$ di una circonferenza data l'equazione $x^2 + y^2 + ax + by + c = 0$? — **R:** $x_c = -\frac{a}{2}$ e $y_c = -\frac{b}{2}$.
- **D:** Qual è la condizione algebrica di esistenza di una circonferenza reale e non degenere? — **R:** $a^2 + b^2 > 4c$ (oppure $\frac{a^2}{4} + \frac{b^2}{4} - c > 0$).
- **D:** Come si relaziona il discriminante $\Delta$ del sistema retta-circonferenza quando la retta è tangente? — **R:** $\Delta = 0$ (esattamente una soluzione reale coincidente).
- **D:** Qual è la formula del raggio $r$ di una circonferenza a partire dai coefficienti $a, b, c$? — **R:** $r = \sqrt{\frac{a^2}{4} + \frac{b^2}{4} - c}$.
