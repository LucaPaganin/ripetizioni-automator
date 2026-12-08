---
titolo: Dinamica dei sistemi rigidi e rotazioni
data: '2026-12-07'
studente: Giulia
materia: fisica
argomento: Dinamica dei corpi rigidi
sottoargomenti:
- Momento angolare
- Momento di una forza
- Momento di inerzia
- Moto rotazionale uniformemente accelerato
esercizi:
- '38'
errori_tipici: []
fonte: https://drive.google.com/file/d/1QVdDcEk0RP67OJMiTrUuQ4IjSkBamcKK/view?usp=drivesdk
generato: '2026-12-08'
---

# Dinamica dei sistemi rigidi e rotazioni

## Formule chiave

### Tabella analogie: Traslazioni vs Rotazioni

* **Quantità di moto / Momento angolare:**
  $$\vec{p} = m\vec{v}$$
  $$\vec{L} = \vec{r} \times \vec{p}$$

* **Seconda legge di Newton / Dinamica rotazionale:**
  $$\vec{F} = m\vec{a} = \frac{\Delta\vec{p}}{\Delta t}$$
  $$\vec{M} = \vec{r} \times \vec{F} = \frac{\Delta\vec{L}}{\Delta t}$$

* **Massa / Momento di inerzia:**
  $$m$$
  $$I = m r^2 \quad \text{(per un punto materiale)}$$
  Per un corpo rigido il momento di inerzia dipende dalla forma del corpo e dalla posizione dell'asse di rotazione rispetto ad esso.

### Dinamica dei corpi rigidi in rotazione

* **Relazione fondamentale della dinamica rotazionale:**
  $$\vec{M} = I \vec{\alpha}$$

* **Energia cinetica rotazionale:**
  $$K = \frac{1}{2} I \omega^2$$

* **Momento angolare per un asse fisso:**
  $$L = I \omega$$

* **Moto rotazionale uniformemente accelerato:**
  $$\omega(t) = \omega_0 + \alpha t$$
  $$\phi(t) = \phi_0 + \omega_0 t + \frac{1}{2} \alpha t^2$$
  $$M \Delta\phi = \frac{1}{2} I \omega^2$$

---

## Esercizio 38

**Testo:** Un corpo rigido con momento di inerzia di $7{,}4\text{ kg}\cdot\text{m}^2$ ruota intorno a un asse fisso con energia cinetica di $25\text{ J}$. Determina la velocità angolare del corpo rigido.

**Svolgimento:**
Dalla formula dell'energia cinetica di rotazione:
$$K = \frac{1}{2} I \omega^2$$

Ricaviamo la velocità angolare $\omega$:
$$\omega = \sqrt{\frac{2K}{I}}$$

Sostituendo i valori numerici:
$$\omega = \sqrt{\frac{2 \cdot 25\text{ J}}{7{,}4\text{ kg}\cdot\text{m}^2}} \simeq 2{,}6\text{ rad/s}$$

---

## ⚠️ Errori da evitare

Nelle pagine degli appunti non sono presenti annotazioni di errori o cancellature didattiche esplicite.

---

## Materiale generato

### Riepilogo
La lezione introduce le grandezze cinematiche e dinamiche fondamentali per i moti rotazionali (momento angolare, momento di una forza, momento di inerzia) stabilendo un parallelismo diretto con le traslazioni, e applica tali concetti ai sistemi di corpi collegati tramite carrucole e ai corpi rigidi in rotazione.

### Esercizi simili
1. Un disco rigido omogeneo di massa $m = 2{,}0\text{ kg}$ e raggio $R = 0{,}5\text{ m}$ (momento di inerzia $I = \frac{1}{2} m R^2$) ruota attorno al suo asse con una velocità angolare di $10\text{ rad/s}$. Calcola la sua energia cinetica di rotazione.
   <details><summary>Soluzione</summary>
   Il momento di inerzia è $I = \frac{1}{2} (2{,}0\text{ kg})(0{,}5\text{ m})^2 = 0{,}25\text{ kg}\cdot\text{m}^2$.
   L'energia cinetica è $K = \frac{1}{2} I \omega^2 = \frac{1}{2} (0{,}25\text{ kg}\cdot\text{m}^2)(10\text{ rad/s})^2 = \boxed{12{,}5\text{ J}}$.
   </details>

2. Un corpo rigido ha un momento di inerzia $I = 3{,}0\text{ kg}\cdot\text{m}^2$ e parte da fermo. Un momento torcente costante pari a $M = 1{,}5\text{ N}\cdot\text{m}$ agisce su di esso per $4{,}0\text{ s}$. Determina la velocità angolare finale del corpo.
   <details><summary>Soluzione</summary>
   L'accelerazione angolare è $\alpha = \frac{M}{I} = \frac{1{,}5}{3{,}0} = 0{,}5\text{ rad/s}^2$.
   La velocità angolare finale è $\omega = \alpha t = (0{,}5\text{ rad/s}^2)(4{,}0\text{ s}) = \boxed{2{,}0\text{ rad/s}}$.
   </details>

3. Un cilindro pieno di massa $m = 4\text{ kg}$ e raggio $R = 0{,}2\text{ m}$ è soggetto a un'accelerazione angolare $\alpha = 5\text{ rad/s}^2$. Calcola il momento della forza applicato sapendo che $I = \frac{1}{2} m R^2$.
   <details><summary>Soluzione</summary>
   Il momento di inerzia vale $I = \frac{1}{2} (4\text{ kg})(0{,}2\text{ m})^2 = 0{,}08\text{ kg}\cdot\text{m}^2$.
   Il momento della forza è $M = I \alpha = (0{,}08\text{ kg}\cdot\text{m}^2)(5\text{ rad/s}^2) = \boxed{0{,}4\text{ N}\cdot\text{m}}$.
   </details>

### Flashcard
- **D:** Qual è l'equivalente della forza $\vec{F}$ nel moto rotatorio? — **R:** Il momento della forza $\vec{M} = \vec{r} \times \vec{F}$.
- **D:** Da cosa dipende il momento di inerzia $I$ di un corpo rigido? — **R:** Dalla massa, dalla forma geometrica del corpo e dalla posizione dell'asse di rotazione.
- **D:** Come si esprime l'energia cinetica rotazionale di un corpo rigido? — **R:** $K = \frac{1}{2} I \omega^2$.
- **D:** Qual è la relazione fondamentale della dinamica rotazionale (analoga a $\vec{F} = m\vec{a}$)? — **R:** $\vec{M} = I \vec{\alpha}$.
