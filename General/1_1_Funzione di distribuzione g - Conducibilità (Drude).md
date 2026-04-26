# 1_1 — Funzione di distribuzione g → Conducibilità (Drude)

**🎯 Obiettivo del Problema:**  
Partendo dalla forma generale della funzione di distribuzione di non-equilibrio g(t), nel limite **H=0, ∇T=0, E stazionario**, ricavare la densità di corrente **J**, il tensore di conducibilità **σ** e collegarlo al tensore di massa efficace.

**🧱 Modello Fisico e Ipotesi di Partenza:**  
- Modello semiclassico di Boltzmann in approssimazione del tempo di rilassamento τ.  
- Solo campo elettrico stazionario (no termico, no magnetico).  
- Statistica di Fermi-Dirac all'equilibrio.

**⚙️ Setup Iniziale (Formule Base):**
$$g_n = g_n^0 + \int_{-\infty}^{t} dt'\, e^{-(t-t')/\tau} \left(-\frac{\partial f}{\partial E_n}\right) v_n \cdot (-eE)$$
$$\vec{J} = \sum_n \int \frac{d\vec{k}}{4\pi^3}(-e)\vec{v}_n\, g_n$$

**🛠️ Passaggi Logici Fondamentali:**
- **Step 1** — Integrazione esponenziale → l'integrale temporale si riduce a un fattore τ:  
  $g_n = g_n^0 - eE\,v_n\,\tau\,(-\partial_{E_n}f)$
- **Step 2** — Sostituire in J; il termine all'equilibrio $g_n^0$ dà contributo nullo per simmetria:  
  $\vec{J} = \underbrace{e^2\tau \sum_n \int \frac{d\vec{k}}{4\pi^3}\,\vec{v}_n \otimes \vec{v}_n\,(-\partial_{E_n}f)}_{\sigma}\,\vec{E}$
- **Step 3** — Integrazione per parti + identificazione del Laplaciano in k come tensore di massa efficace inversa:  
  $\sigma^{(n)} = e^2\tau \int \frac{d\vec{k}}{4\pi^3}\frac{1}{\hbar^2}f(E_k)\,(\nabla_k\otimes\nabla_k E_k)$

**✅ Risultato Finale:**
$$\boxed{\sigma = \frac{n e^2 \tau}{m^*}}$$

**🧠 Significato Fisico (Takeaway):**  
Si recupera la **conducibilità di Drude** ma con la massa efficace m* al posto della massa libera. Il tensore di conducibilità riflette direttamente la curvatura della banda — bande piatte ⇒ massa grande ⇒ bassa conducibilità.

```mermaid
mindmap
  root((σ Drude<br/>da Boltzmann))
    Setup
      g0 + correzione lineare
      H=0, ∇T=0
      Solo campo E
    Step1
      Integrale exp → τ
      g_n = g0 - eEvτ ∂f/∂E
    Step2
      J = Σ -e v g
      g0 dà 0
      σ = e²τ ∫ v⊗v -∂f/∂E
    Step3
      Integrazione per parti
      ∇k∇k E = ℏ²/m*
      ∫f fino a E_F = n
    Risultato
      σ = ne²τ/m*
      Drude generalizzata
```

---



