---
titolo: Formule trigonometriche e applicazioni geometriche
data: '2026-12-12'
studente: Andrea Ferrando
materia: matematica
argomento: Trigonometria
sottoargomenti:
- Formule di Eulero
- Formule di prostaferesi
- Formule di addizione e sottrazione
- Formule di duplicazione e bisezione
- Applicazioni ai triangoli
esercizi:
- 184
- 185
errori_tipici: []
fonte: https://drive.google.com/file/d/1b4jDTRiwLXmUhEItaBUO-paQG-r7YxTZ/view?usp=drivesdk
generato: '2026-12-12'
---

# Formule trigonometriche e applicazioni geometriche

## Formule chiave

### Formula di Eulero
Le formule di Eulero collegano le funzioni trigonometriche all'esponenziale complesso:
$$e^{ix} = \cos x + i \sin x, \quad i^2 = -1$$

Da queste si ricavano le espressioni per seno e coseno:
$$\cos x = \frac{e^{ix} + e^{-ix}}{2}, \quad \sin x = \frac{e^{ix} - e^{-ix}}{2i}$$

### Formule di prostaferesi
Permettono di trasformare somme e differenze di seni e coseni in prodotti:
- $\cos p + \cos q = 2 \cos\left(\frac{p+q}{2}\right) \cos\left(\frac{p-q}{2}\right)$
- $\cos p - \cos q = -2 \sin\left(\frac{p+q}{2}\right) \sin\left(\frac{p-q}{2}\right)$
- $\sin p + \sin q = 2 \sin\left(\frac{p+q}{2}\right) \cos\left(\frac{p-q}{2}\right)$
- $\sin p - \sin q = 2 \sin\left(\frac{p-q}{2}\right) \cos\left(\frac{p+q}{2}\right)$

### Formule di addizione e sottrazione
- $\cos(\alpha \pm \beta) = \cos\alpha \cos\beta \mp \sin\alpha \sin\beta$
- $\sin(\alpha \pm \beta) = \sin\alpha \cos\beta \pm \sin\beta \cos\alpha$

### Formule di duplicazione
- $\sin(2\alpha) = 2 \sin\alpha \cos\alpha$
- $\cos(2\alpha) = \cos^2\alpha - \sin^2\alpha = 1 - 2\sin^2\alpha = 2\cos^2\alpha - 1$

### Formule di bisezione
- $\sin\left(\frac{p}{2}\right) = \pm \sqrt{\frac{1 - \cos p}{2}}$
- $\cos\left(\frac{p}{2}\right) = \pm \sqrt{\frac{1 + \cos p}{2}}$

---

## Esercizio 184

Dagli appunti geometrici (pagina 6), data $\tan\alpha = \frac{1}{2}$, si calcolano le funzioni trigonometriche associate considerando l'angolo interno di un triangolo $0 < \alpha < \frac{\pi}{2}$:
$$\sin\alpha = \frac{1}{2} \cos\alpha$$
Mettendo a sistema con $\sin^2\alpha + \cos^2\alpha = 1$:
$$\left(\frac{1}{4} + 1\right)\cos^2\alpha = 1 \implies \frac{5}{4}\cos^2\alpha = 1 \implies \cos^2\alpha = \frac{4}{5}$$
Poiché $\cos\alpha > 0$:
$$\cos\alpha = \frac{2}{\sqrt{5}} = \frac{2\sqrt{5}}{5}$$
E di conseguenza:
$$\sin\alpha = \frac{1}{2}\left(\frac{2\sqrt{5}}{5}\right) = \frac{\sqrt{5}}{5}$$

---

## Esercizio 185

Dagli appunti di pagina 8, dato un triangolo con $\cos\hat{B} = \frac{5}{13}$ e $\cos\hat{ACD} = \frac{4}{5}$, determinare $\sin\hat{ADC}$ e $\tan\hat{CAD}$.

Utilizzando le relazioni geometriche del triangolo isoscele/interno dove $\alpha + 2\beta = \pi \implies \beta = \frac{\pi - \alpha}{2}$:
Per l'angolo $\gamma = \pi - \beta = \pi - \frac{\pi - \alpha}{2} = \frac{\pi + \alpha}{2}$.

Applicando le formule di bisezione per trovare $\sin\gamma$ e $\cos\gamma$:
$$\sin\gamma = \sin\left(\frac{\pi + \alpha}{2}\right) = +\sqrt{\frac{1 - \cos(\pi + \alpha)}{2}} = \sqrt{\frac{1 + \cos\alpha}{2}}$$
$$\cos\gamma = \cos\left(\frac{\pi + \alpha}{2}\right) = -\sqrt{\frac{1 + \cos(\pi + \alpha)}{2}} = -\sqrt{\frac{1 - \cos\alpha}{2}}$$

Sostituendo i valori di $\cos\alpha = \frac{2\sqrt{5}}{5}$:
$$\sin\gamma = \sqrt{\frac{1 + \frac{2\sqrt{5}}{5}}{2}} = \sqrt{\frac{5 + 2\sqrt{5}}{10}}$$
$$\cos\gamma = -\sqrt{\frac{1 - \frac{2\sqrt{5}}{5}}{2}} = -\sqrt{\frac{5 - 2\sqrt{5}}{10}}$$

---

## Materiale generato

### Riepilogo
Il documento raccoglie le principali identità trigonometriche, dalle formule di Eulero alla prostaferesi, duplicazione, bisezione, e la loro applicazione alla risoluzione di problemi geometrici sui triangoli.

### Esercizi simili

1. Trasforma in prodotto mediante le formule di prostaferesi: $\cos(5x) + \cos(3x)$.
   <details><summary>Soluzione</summary>
   Aplicando la formula $\cos p + \cos q = 2 \cos\left(\frac{p+q}{2}\right) \cos\left(\frac{p-q}{2}\right)$:
   $$2 \cos\left(\frac{5x+3x}{2}\right) \cos\left(\frac{5x-3x}{2}\right) = \boxed{2 \cos(4x) \cos(x)}$$
   </details>

2. Calcola $\sin(2\alpha)$ sapendo che $\sin\alpha = \frac{3}{5}$ e che $\alpha$ è nel primo quadrante.
   <details><summary>Soluzione</summary>
   Ricaviamo $\cos\alpha = \sqrt{1 - \left(\frac{3}{5}\right)^2} = \frac{4}{5}$.
   Utilizzando la formula di duplicazione $\sin(2\alpha) = 2 \sin\alpha \cos\alpha$:
   $$2 \left(\frac{3}{5}\right) \left(\frac{4}{5}\right) = \boxed{\frac{24}{25}}$$
   </details>

3. Calcola $\cos\left(\frac{\pi}{8}\right)$ usando le formule di bisezione.
   <details><summary>Soluzione</label>
   Poiché $\frac{\pi}{8} = \frac{\pi/4}{2}$, usiamo la formula del coseno di bisezione:
   $$\cos\left(\frac{\pi}{8}\right) = \sqrt{\frac{1 + \cos(\pi/4)}{2}} = \sqrt{\frac{1 + \frac{\sqrt{2}}{2}}{2}} = \boxed{\frac{\sqrt{2 + \sqrt{2}}}{2}}$$
   </details>

### Flashcard
- **D:** — Qual è la formula di Eulero per l'esponenziale complesso? — **R:** — $e^{ix} = \cos x + i \sin x$
- **D:** — Come si esprime la somma $\cos p + \cos q$ in prodotto? — **R:** — $2 \cos\left(\frac{p+q}{2}\right) \cos\left(\frac{p-q}{2}\right)$
- **D:** — Quali sono le forme alternative per $\cos(2\alpha)$? — **R:** — $\cos^2\alpha - \sin^2\alpha = 1 - 2\sin^2\alpha = 2\cos^2\alpha - 1$
- **D:** — Come si calcola il seno con la formula di bisezione? — **R:** — $\pm \sqrt{\frac{1 - \cos p}{2}}$
