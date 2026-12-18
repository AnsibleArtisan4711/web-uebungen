# Modul 15: Animationen, Transitions und Interaktionsstates

Etappe im Portfolio: Hover- und Fokus-Übergänge, Karten-Anhebung, Einblend-Animation, Reduced Motion und Interaction-QA.

Lehrplan: 9 Stunden, Priorität 2. Pro Unterkapitel gibt es eine Übung.

Das zugehörige Kapitel des Skripts: [skript.md](skript.md) (aus LaTeX umgewandelt).

## Übungen

| Nr | Übung | Lehrplan | Zeit |
|---|---|---|---|
| 15.1 | [Transitions und Interaktionsstates](15.1-transitions-und-interaktionsstates.md) | 15.2 | 60 Min |
| 15.2 | [Transform und Timing Functions](15.2-transform-und-timing-functions.md) | 15.3 | 75 Min |
| 15.3 | [Keyframe-Animationen](15.3-keyframe-animationen.md) | 15.4 | 75 Min |
| 15.4 | [Reduced Motion](15.4-reduced-motion.md) | 15.5 | 75 Min |
| 15.5 | [Animation Performance und Interaction QA](15.5-animation-performance-und-interaction-qa.md) | 15.6 | 90 Min |

Die Nummern der Übungen zählen nur die Inhalts-Unterkapitel (der Lehrplan-Abschnitt „Überblick“ hat keine Übung).

## Schritt für Schritt

Eine Anleitung für die Etappe dieses Moduls steht in [schritt-fuer-schritt.md](schritt-fuer-schritt.md).

## Fertiger Stand

[`../portfolio/modul-15/`](../portfolio/modul-15/)

## Etappen-Abnahme

Das Modul ist abgeschlossen, wenn Folgendes zutrifft:

- [ ] Übergänge nennen ihre Eigenschaften (kein `transition: all`)
- [ ] Hover-Effekte stehen in `@media (hover: hover)`, Fokus bekommt dasselbe Feedback
- [ ] Es werden nur `transform` und `opacity` animiert
- [ ] `prefers-reduced-motion: reduce` wurde geprüft
- [ ] Endlosanimationen sind pausierbar
- [ ] `docs/interaction-qa.md` ist ausgefüllt

Weiter mit Modul 16: Performance, Core Web Vitals und Medienoptimierung.
