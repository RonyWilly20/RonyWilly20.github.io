---
layout: default
title: Linienverfolgung und Streckenwahl mit einem Zumo-Roboter
permalink: /projects/zumo-line-follower/
---

[← Zurück zum Portfolio](/)

# Linienverfolgung und Streckenwahl mit einem Zumo-Roboter

**Hochschulprojekt \| Teamprojekt (2 Personen)**

**Technologien:** Simulink · Zumo Custom Library · Zumo-Roboter · Reflexionssensoren

---

  <img
    src="/projects/zumo-line-follower/images/Zumo_Roboter.jpg"
    alt="Zumo-Roboter"
    style="width: 100%; max-width: 500px; height: auto;">

*Der verwendete Zumo-Roboter.*

## Das Projekt

Im Rahmen eines Hochschulprojekts entwickelten wir mit Simulink eine Steuerung für einen Zumo-Roboter.

Ziel war es, dass der Roboter selbstständig einer schwarzen Linie folgt, Sackgassen erkennt und an Kreuzungen schmale Linien bevorzugt.

Beim Befahren einer schmalen Linie sollte der Roboter zusätzlich einen Ton über seinen Buzzer ausgeben.

Zur Erkennung der Linien und Kreuzungen wurden die Reflexionssensoren an der Unterseite des Roboters verwendet.

## Mein Beitrag

- **Linienpositionserkennung:** Entwicklung einer Funktion, mit der der Roboter die Position der schwarzen Linie erkennt.
- **Steuerungslogik:** Maßgebliche Entwicklung der Fahrentscheidungen, die bestimmen, ob der Roboter geradeaus, nach links oder nach rechts fährt.
- **Motoransteuerung:** Gemeinsame Umsetzung der Ansteuerung der beiden Motoren.

## Ergebnis

Der Zumo-Roboter folgt selbstständig einer schwarzen Linie und erkennt Sackgassen.

Beim Befahren einer schmalen Linie gibt er ein akustisches Signal über den Buzzer aus.

Die entwickelten Funktionen wurden erfolgreich auf dem realen Roboter umgesetzt.

---

## Projekteinblicke

### Die Versuchsstrecke

<div style="text-align: center;">
  <img
    src="/projects/zumo-line-follower/images/Fahrstrecke.png"
    alt="Versuchsstrecke mit schmalen und breiten Linien"
    style="width: 100%; max-width: 600px; height: auto;">
</div>

*Versuchsstrecke zur Überprüfung der Linienverfolgung und Streckenerkennung.*

### Implementierung der Funktionen 

  <img
    src="/projects/zumo-line-follower/images/Gesamtblockschaltbild.JPG"
    alt="Versuchsstrecke mit schmalen und breiten Linien"
    style="width: 100%; max-width: 1000px; height: auto;">

*Gesamtblockschaltbild der implementierten Funktionen in Simulink*

### Demonstration der Robotersteuerung

<video
  controls
  controlsList="nodownload"
  preload="metadata"
  playsinline
  style="width: 100%; max-width: 700px; height: 400px; object-fit: contain;">
  <source
    src="/projects/zumo-line-follower/images/Video line follower.mp4"
    type="video/mp4">
</video>

*Demonstration der Linienverfolgung mit dem Zumo-Roboter.*

---

*Weitere Details zur Implementierung und Steuerungslogik erläutere ich gerne im persönlichen Gespräch.*

[← Zurück zum Portfolio](/)
