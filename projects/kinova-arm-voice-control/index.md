---
layout: default
title: Sprachgesteuerte Mensch-Roboter-Interaktion
permalink: /projects/kinova-voice-control/
---

[← Zurück zum Portfolio](/)

# Sprachgesteuerte Mensch-Roboter-Interaktion mit einem KINOVA-Roboterarm

**Hochschulprojekt | Teamprojekt (3 Personen)**

**Technologien:** MATLAB · KINOVA-Roboterarm · Sprachverarbeitung · Signalverarbeitung · Robotersteuerung

---

## Das Projekt

Im Rahmen eines Hochschulprojekts entwickelten wir ein System zur Sprachsteuerung eines KINOVA-Roboterarms.

Ziel war es, den Roboterarm zunächst manuell zu führen und anschließend verschiedene Aufgaben mithilfe von Sprachbefehlen ausführen zu lassen.

Als Anwendungsszenario wurde die Handhabung einer Flasche gewählt. Dabei waren vier aufeinanderfolgende Aktionen vorgesehen:


1. **Flasche aufnehmen:** Der Roboterarm bewegt sich von seiner Startposition zur Flasche und greift sie anschließend.
2. **Flasche aufnehmen:** Der Roboter greift die Flasche.
3. **Flasche übergeben:** Der Roboter bewegt die Flasche zur Übergabeposition.
4. **Inhalt einschenken:** Der Roboter führt die entsprechende Bewegung zum Einschenken aus.
5. **Flasche abstellen:** Der Roboter stellt die Flasche wieder ab.

Jeder Schritt sollte durch einen eigenen Sprachbefehl ausgelöst werden, beispielsweise „Gib mir die Flasche“.

Zusätzlich sollte das System erkannte Befehle durch eine Audioausgabe bestätigen.

## Mein Beitrag

- **Geräuschfilterung:** Implementierung einer Filterung zur Reduzierung von Störgeräuschen bei der Spracheingabe.
- **Robotersteuerung:** Entwicklung der Bewegungssteuerung mithilfe vorhandener MATLAB-Package-Funktionen.
- **Teamarbeit:** Gemeinsame Integration und Erprobung der Sprachverarbeitung und Robotersteuerung.

Das Gesamtsystem umfasste außerdem die Sprachaufnahme, Spracherkennung, Befehlserkennung und Audioausgabe. Diese Funktionen wurden im dreiköpfigen Team bearbeitet.

## Ergebnis

Die Sprachsteuerung des KINOVA-Roboterarms wurde erfolgreich umgesetzt.

Sprachbefehle konnten die entsprechenden Roboterbewegungen auslösen. Dadurch wurde die sprachgesteuerte Handhabung eines Objekts am realen Roboter demonstriert.

Das Projekt zeigt, wie Sprachverarbeitung und Robotersteuerung kombiniert werden können, um die Interaktion zwischen Mensch und Roboter zu ermöglichen.

---

## Projekteinblicke

### Der KINOVA-Roboterarm

<div style="text-align: center;">
  <img
    src="/projects/kinova-voice-control/images/kinova-robot.jpg"
    alt="KINOVA-Roboterarm im Versuchsaufbau"
    style="width: 100%; max-width: 500px; height: auto;">
</div>

*Der verwendete KINOVA-Roboterarm.*

### Demonstration der Sprachsteuerung

<video
  controls
  controlsList="nodownload"
  preload="metadata"
  playsinline
  style="width: 100%; max-width: 700px; max-height: 450px; object-fit: contain;">
  <source
    src="/projects/kinova-voice-control/videos/kinova-demo.mp4"
    type="video/mp4">
</video>

*Demonstration der sprachgesteuerten Roboterbewegungen.*

---

*Weitere Details zur Implementierung und zum Projektablauf erläutere ich gerne im persönlichen Gespräch.*

[← Zurück zum Portfolio](/)
