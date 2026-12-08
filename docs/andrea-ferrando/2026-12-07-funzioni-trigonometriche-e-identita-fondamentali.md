---
titolo: Funzioni trigonometriche e identita fondamentali
data: '2026-12-07'
studente: Andrea Ferrando
materia: matematica
argomento: Trigonometria
sottoargomenti:
- Circonferenza goniometrica
- Seno, coseno e tangente
- Relazioni fondamentali
- Equazioni e disequazioni trigonometriche
esercizi:
- 1
- 2
- 3
errori_tipici: []
fonte: https://drive.google.com/file/d/10RmfYt8woCeD9bXjhkwawlqufuhnrgv4/view?usp=drivesdk
generato: '2026-12-08'
---

# Funzioni trigonometriche e identita fondamentali

## Formule chiave

- **Relazione fondamentale della trigonometria:**
  $$\cos^2\alpha + \sin^2\alpha = 1 \quad \forall \alpha \in \mathbb{R}$$

- **Definizione di tangente:**
  $$\tan\alpha = \frac{\sin\alpha}{\cos\alpha}$$

- **Relazione legata alla tangente:**
  $$1 + \tan^2\alpha = \frac{1}{\cos^2\alpha}$$

- **Periodicità:**
  - $\sin(\alpha + 2k\pi) = \sin\alpha \quad \forall \alpha \in \mathbb{R}, k \in \mathbb{Z}$
  - $\cos(\alpha + 2k\pi) = \cos\alpha \quad \forall \alpha \in \mathbb{R}, k \in \mathbb{Z}$
  - $\tan(\alpha + k\pi) = \tan\alpha \quad \forall \alpha \in \mathbb{R}, k \in \mathbb{Z}$

## Esercizio 1

Semplificare l'espressione:
$$\frac{\tan^2\alpha + 1}{\tan^2\alpha - 1}$$

Svolgimento:
$$\frac{\frac{\sin^2\alpha}{\cos^2\alpha} + 1}{\frac{\sin^2\alpha}{\cos^2\alpha} - 1} = \frac{\frac{\sin^2\alpha + \cos^2\alpha}{\cos^2\alpha}}{\frac{\sin^2\alpha - \cos^2\alpha}{\cos^2\alpha}} = \frac{1}{\cos^2\alpha} \cdot \frac{\cos^2\alpha}{\sin^2\alpha - \cos^2\alpha}$$

Semplificando $\cos^2\alpha$:
$$= \frac{1}{\sin^2\alpha - \cos^2\alpha} = \frac{1}{1 - \cos^2\alpha - \cos^2\alpha} = \boxed{\frac{1}{1 - 2\cos^2\alpha}}$$

## Esercizio 2

Semplificare l'espressione:
$$\sin^2\alpha - \sin^4\alpha$$

**Modo 1:**
Ricordando che $\sin^2\alpha = 1 - \cos^2\alpha$:
$$(1 - \cos^2\alpha) - (1 - \cos^2\alpha)^2 = 1 - \cos^2\alpha - (1 + \cos^4\alpha - 2\cos^2\alpha)$$
$$= 1 - \cos^2\alpha - 1 - \cos^4\alpha + 2\cos^2\alpha = \cos^2\alpha - \cos^4\alpha = \boxed{\cos^2\alpha(1 - \cos^2\alpha)}$$

**Modo 2:**
Raccogliendo a fattor comune:
$$\sin^2\alpha(1 - \sin^2\alpha) = (1 - \cos^2\alpha)\cos^2\alpha = \boxed{\cos^2\alpha(1 - \cos^2\alpha)}$$

## Esercizio 3

Data l'espressione:
$$\sin\alpha = \frac{t}{1+t}$$
- Per quali $t$ vale questa espressione con $\alpha \in [0, 2\pi]$?
- Per quali $t$ $\alpha \in [\pi, 2\pi]$?

Sapendo che $-1 \le \sin\alpha \le 1$ e $\sin^2\alpha + \cos^2\alpha = 1$, impostiamo il sistema:
$$\begin{cases} \frac{t}{1+t} \ge -1 \\ \frac{t}{1+t} \le 1 \end{cases}$$

---
## Materiale generato

### Riepilogo
La lezione introduce le funzioni goniometriche fondamentali (seno, coseno e tangente) sulla circonferenza trigonometrica, le loro proprietà di periodicità, i grafici cartesiani e la risoluzione di identità ed espressioni trigonometriche.

### Esercizi simili
1. Semplificare l'espressione: $\frac{1 - \sin^2\alpha}{\cos^2\alpha}$
   <details><summary>Soluzione</summary>Ricordando che $1 - \sin^2\alpha = \cos^2\alpha$, si ottiene:
   $$\frac{\cos^2\alpha}{\cos^2\alpha} = \boxed{1}$$
   </details>

2. Semplificare l'espressione: $\tan^2\alpha \cdot (1 - \sin^2\alpha)$
   <details><summary>Soluzione</summary>
   $$\frac{\sin^2\alpha}{\cos^2\alpha} \cdot \cos^2\alpha = \boxed{\sin^2\alpha}$$
   </details>

3. Verificare l'identità: $(\sin\alpha + \cos\alpha)^2 = 1 + 2\sin\alpha\cos\alpha$
   <details><summary>Soluzione</summary>Sviluppando il quadrato del binomio:
   $$\sin^2\alpha + \cos^2\alpha + 2\sin\alpha\cos\alpha$$
   Poiché $\sin^2\alpha + \cos^2\alpha = 1$, si ottiene l'identità desiderata:
   $$1 + 2\sin\alpha\cos\alpha = 1 + 2\sin\alpha\cos\alpha \quad \text{(Verificato)}$$
   </details>

### Flashcard
- **D:** Qual è la relazione fondamentale della trigonometria? — **R:** $\cos^2\alpha + \sin^2\alpha = 1$
- **D:** A cosa è uguale $\tan\alpha$ in funzione di seno e coseno? — **R:** $\tan\alpha = \frac{\sin\alpha}{\cos\alpha}$
- **D:** Qual è il periodo fondamentale di seno e coseno? — **R:** $2\pi$
- **D:** Qual è il legame tra $1 + \tan^2\alpha$ e il coseno? — **R:** $1 + \tan^2\alpha = \frac{1}{\cos^2\alpha}$
