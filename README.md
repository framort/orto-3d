# Orto in 3D

**Un orto progettato in tre dimensioni, prima di prendere la vanga.**

> Il codice è privato: queste immagini sono ricostruzioni: render di un orto inventato e dati inventati.

![Orto in 3D](immagini/copertina.jpg)

## Cosa risolve

Un orto si progetta quasi sempre a occhio. Poi si scopre che fra due bancali non passa la carriola, che la serra fa ombra ai pomodori o che le assi comprate non bastano. Sulla carta sono errori da poco; a terra già mossa, no.

## Come funziona

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="immagini/schema-scuro.svg">
  <img src="immagini/schema-chiaro.svg" width="560" alt="Schema: il disegno alimenta i motori di calcolo, che danno misure, ombre, piante e materiali">
</picture>
</p>

<picture>
  <source media="(max-width: 600px)" srcset="immagini/1-editor-stretto.webp">
  <img src="immagini/1-editor.webp" width="100%" alt="Mockup: l’editor con quattro bancali e la serra">
</picture>

<picture>
  <source media="(max-width: 600px)" srcset="immagini/2-ombre-stretto.webp">
  <img src="immagini/2-ombre.webp" width="100%" alt="Render: le ombre dell’orto a tre ore diverse">
</picture>

<picture>
  <source media="(max-width: 600px)" srcset="immagini/3-passaggio-stretto.webp">
  <img src="immagini/3-passaggio.webp" width="100%" alt="Mockup: la misura del passaggio fra due bancali, dopo la correzione">
</picture>

<p align="center">
<img src="immagini/4-materiali.webp" width="410" alt="Mockup: la lista dei materiali sul telefono">
</p>

## Scelte tecniche, in parole semplici

| Scelta | Perché |
|---|---|
| I calcoli stanno separati dal disegno sullo schermo | Si provano da soli, senza aprire il browser. |
| Ombre calcolate sulla posizione vera del sole | Il giorno e l’ora si scelgono. |
| La lista dei materiali segue il disegno | Se cambia un bancale, cambia la lista. |
| Se manca un dato su una specie, resta vuoto | Meglio un vuoto segnalato che un numero inventato. |
| Browser, TypeScript, React, three.js | Niente da installare. |

Il progetto è personale e ancora in sviluppo. Al 28 dicembre 2026: 673 test automatici superati, 23.702 righe di codice su 89 file, 61 specie di piante in archivio.

## Cosa ho imparato

- Il 3D non è decorazione: è il modo più semplice per inserire i dati e controllarli con gli occhi.
- Vedere una cosa prima di costruirla evita gli errori più cari.

## Crediti

Le viste dell’orto sono render fatti apposta (Blender), con materiali CC0 di [Poly Haven](https://polyhaven.com) e [ambientCG](https://ambientcg.com).

---

Di [Francesco Mortillaro](https://github.com/framort) · [mp-software.org](https://mp-software.org)
