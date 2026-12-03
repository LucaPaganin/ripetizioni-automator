---
titolo: Onde e Fenomeni Ondulatori
data: '2026-12-02'
studente: Andrea Ferrando
materia: fisica
argomento: onde e fenomeni ondulatori
sottoargomenti:
- onde periodiche
- sovrapposizione di onde
esercizi: []
errori_tipici:
- 'Errata distribuzione del coseno rispetto alla differenza: cos(Kx - wt) diverso
  da cos(Kx) - cos(wt)'
fonte: https://drive.google.com/file/d/1QlxAikeIZ0muk9_5xvKCNnBwmZkdaTwI/view?usp=drivesdk
generato: '2026-12-03'
---

# Onde e Fenomeni Ondulatori

## Formule chiave

- **Equazione dell'onda armonica (nel tempo):**
  $$y(t) = A \cos(\omega t + \varphi_0)$$
  Dove:
  - $A$: ampiezza
  - $T$: periodo
  - $f = \frac{1}{f}$ [Nota: corretta $f = \frac{1}{T}$]: frequenza
  - $\omega = \frac{2\pi}{T} = 2\pi f$: pulsazione
  - $\varphi_0$: fase iniziale

- **Identità trigonometrica utile:**
  $$\cos\theta = \sin\left(\frac{\pi}{2} - \theta\right)$$
  $$\sin(\alpha + \beta) = \sin\alpha \cos\beta + \sin\beta \cos\alpha$$

- **Sovrapposizione di due onde con stessa frequenza e ampiezze diverse:**
  $y_1(t) = A_1 \cos(\omega t)$
  $y_2(t) = A_2 \cos(\omega t + \varphi)$
  
  L'onda risultante è $y(t) = y_1(t) + y_2(t) = A_r \cos(\omega t + \varphi_r)$ dove l'ampiezza risultante $A_r$ è data da:
  $$A_r = \sqrt{A_1^2 + A_2^2 + 2 A_1 A_2 \cos\varphi}$$

- **Sovrapposizione di onde nello spazio e nel tempo (Interferenza):**
  $y_1(t) = A \cos(kx - \omega t)$
  $y_2(t) = A \cos(kx - \omega t + \varphi_0)$

  Sommando le due onde:
  $$y_{tot}(x, t) = \left[ 2A \cos\left(\frac{\varphi_0}{2}\right) \right] \cos\left(kx - \omega t + \frac{\varphi_0}{2}\right)$$

  Dimostrazione della formula di prostalafesi per il coseno:
  $$\cos(p) + \cos(q) = 2 \cos\left(\frac{p+q}{2}\right) \cos\left(\frac{p-q}{2}\right)$$
  Posto $p = \theta$ e $q = \theta + \varphi_0$:
  $$\frac{p+q}{2} = \frac{2\theta + \varphi_0}{2} = \theta + \frac{\varphi_0}{2}$$
  $$\frac{p-q}{2} = \frac{\theta - \theta - \varphi_0}{2} = -\frac{\varphi_0}{2}$$
  Ricordando che $\cos(-x) = \cos(x)$ e $\sin(-x) = -\sin(x)$:
  $$\cos\theta + \cos(\theta + \varphi_0) = 2 \cos\left(\theta + \frac{\varphi_0}{2}\right) \cos\left(\frac{\varphi_0}{2}\right)$$

## ⚠️ Errori da evitare

- **Errore di linearità del coseno:**
  $$\cos(kx - \omega t) \neq \cos(kx) - \cos(\omega t)$$
  *Esempio numerico che mostra l'errore:*
  $$-1 = \cos\left(\frac{\pi}{2} + \frac{\pi}{2}\right) \neq \cos\frac{\pi}{2} + \cos\frac{\pi}{2} = 0$$
  > ⚠️ Nota: Il coseno di una differenza non è la differenza dei coseni. Si deve applicare la formula di sottrazione del coseno:
  > $$\cos(\alpha - \beta) = \cos\alpha \cos\beta + \sin\alpha \sin\beta$$
  > Quindi:
  > $$\cos(kx - \omega t) = \cos(kx)\cos(\omega t) + \sin(kx)\sin(\omega t)$$

---
## Materiale generato

### Riepilogo
Il documento introduce i concetti fondamentali delle onde armoniche, definendo ampiezza, periodo, frequenza e pulsazione. Vengono inoltre analizzate la sovrapposizione di onde, l'interferenza e le identità trigonometriche necessarie per la risoluzione delle combinazioni di funzioni coseno.

### Esercizi simili
1. Data un'onda armonica definita da $y(t) = 0.05 \cos(4\pi t + \frac{\pi}{3})$, determinare l'ampiezza, il periodo e la frequenza dell'onda.
   <details><summary>Soluzione</summary>
   - Ampiezza $A = 0.05\text{ m}$
   - Pulsazione $\omega = 4\pi\text{ rad/s}$
   - Periodo $T = \frac{2\pi}{\omega} = \frac{2\pi}{4\pi} = 0.5\text{ s}$
   - Frequenza $f = \frac{1}{T} = \frac{1}{0.5} = 2\text{ Hz}$
   </details>

2. Calcolare l'ampiezza risultante dalla sovrapposizione di due onde con la stessa frequenza aventi ampiezze $A_1 = 3\text{ cm}$ e $A_2 = 4\text{ cm}$, sfasate tra loro di $\varphi = \frac{\pi}{3}$ rad ($60^\circ$).
   <details><summary>Soluzione</summary>
   Utilizziamo la formula:
   $$A_r = \sqrt{A_1^2 + A_2^2 + 2 A_1 A_2 \cos\varphi}$$
   Sapendo che $\cos(\frac{\pi}{3}) = 0.5$:
   $$A_r = \sqrt{3^2 + 4^2 + 2(3)(4)(0.5)} = \sqrt{9 + 16 + 12} = \sqrt{37} \approx 6.08\text{ cm}$$
   </details>

3. Determinare l'interferenza risultante (ampiezza complessiva) di due onde con la stessa ampiezza $A = 2\text{ cm}$ e sfasamento iniziale $\varphi_0 = \pi$.
   <details><summary>Soluzione</summary>
   L'ampiezza dell'onda risultante è data da $2A \cos\left(\frac{\varphi_0}{2}\right)$:
   $$2(2) \cos\left(\frac{\pi}{2}\right) = 4 \cdot 0 = 0\text{ cm}$$
   Si ha interferenza distruttiva totale.
   </details>

### Flashcard
- **D:** Qual è la relazione tra frequenza $f$ e periodo $T$? — **R:** $f = \frac{1}{T}$
- **D:** Come si esprime la pulsazione $\omega$ in funzione del periodo $T$? — **R:** $\omega = \frac{2\pi}{T}$
- **D:** Quanto vale $\cos(-\theta)$? — **R:** $\cos(\theta)$ (la funzione coseno è pari)
- **D:** Cosa esprime la formula di prostalafesi $\cos(p) + \cos(q)$? — **R:** $2 \cos\left(\frac{p+q}{2}\right) \cos\left(\frac{p-q}{2}\right)$
