# Orto in 3D

**Un orto progettato in tre dimensioni, prima di prendere la vanga.**

> Il codice è privato: queste immagini sono ricostruzioni con dati inventati.

![Orto in 3D](immagini/copertina.png)

## Cosa risolve

Un orto si progetta quasi sempre a occhio. Poi si scopre che fra due bancali non passa la carriola, che la serra fa ombra ai pomodori o che le assi comprate non bastano. Sulla carta sono errori da poco; a terra già mossa, no.

## Come funziona

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="immagini/schema-scuro.svg">
  <img src="immagini/schema-chiaro.svg" width="560" alt="Schema: il disegno alimenta i motori di calcolo, che danno misure, ombre, piante e materiali">
</picture>
</p>

![Mockup: editor in tre dimensioni con bancali, serra e albero](immagini/1-editor.png)

![Mockup: le ombre a tre ore diverse](immagini/2-ombre.png)

![Mockup: avviso di passaggio troppo stretto](immagini/3-passaggio.png)

<p align="center">
<img src="immagini/4-materiali.png" width="420" alt="Mockup: la lista dei materiali sul telefono">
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

---

Di [Francesco Mortillaro](https://github.com/framort) · [mp-software.org](https://mp-software.org)
