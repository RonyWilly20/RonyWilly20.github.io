---
layout: default
title: Robotics Engineering Portfolio
---

# Robotics Engineering Portfolio
Author: William K.

**Robotik \| Robot Perception \| Computer Vision \| Machine Learning**

## Über mich

Mein fachlicher Schwerpunkt liegt auf der Entwicklung intelligenter Robotersysteme mit Fokus auf Robotiksoftware, Sensorintegration und KI-gestützte Wahrnehmung.

Im Rahmen meines Mechatronikstudiums und meiner Mitarbeit im Robotik-Club FRoST habe ich praktische Erfahrung mit ROS2-basierten Robotersystemen, CAN/CANopen, Kommunikationsmiddleware, 3D-LiDAR-Datenverarbeitung und Sicherheitsarchitekturen gesammelt.

Meine Projekte verbinden die Entwicklung einzelner Softwarekomponenten mit deren Integration und experimenteller Evaluation auf realen Robotersystemen.

Mein Ziel ist es, mich im Bereich Robotik mit Computer Vision und Machine Learning weiter zu spezialisieren und an der Entwicklung intelligenter, autonomer Systeme mitzuwirken.

---

## Ausgewählte Projekte

### 01 | Echtzeit-Sicherheitsarchitektur für mobile Robotersysteme

**Bachelorarbeit**

**Offizieller Titel:** Entwicklung und Evaluation einer Echtzeit-Sicherheitsarchitektur für mobile Robotersysteme auf Basis von 3D-LiDAR-Daten

**Technologien:** ROS2, Python, C++, NVIDIA Jetson, 3D-LiDAR, Computer Vision

**Projektziel**

Entwicklung einer Sicherheitsarchitektur, die mithilfe eines 3D-LiDAR-Sensors Objekte und Hindernisse in der Umgebung eines mobilen Roboters erkennt und potenzielle Gefahrensituationen bewertet.

**Umsetzung**

Implementierung einer modularen ROS2-Sicherheitskette zur Verarbeitung von LiDAR-Daten, Objekterkennung, Objektverfolgung und Risikobewertung.

Auf Grundlage der ermittelten Gefahrensituation werden die Fahrbefehle des Rovers automatisch angepasst, um bei Bedarf eine Geschwindigkeitsreduktion oder einen Schutzstopp auszulösen.

**Ergebnis**

Die Sicherheitsarchitektur wurde auf dem Rover ARES implementiert und in Fahrversuchen evaluiert. Erkannte Hindernisse führten unter den getesteten Bedingungen zu Geschwindigkeitsreduktionen beziehungsweise Schutzstopps, wodurch Kollisionen in den untersuchten Szenarien verhindert wurden.

**Schwerpunkte:** Robot Perception, 3D-Objekterkennung, ROS2, Systemarchitektur, Risikoanalyse und experimentelle Evaluation.

[Projekt im Detail ansehen](projects/lidar-safety/)

---

### 02 | Zenoh und CAN/CANopen-Integration in ROS2

**Mechatronikprojekt**

**Offizieller Titel:** Evaluation einer latenzarmen Kommunikations-Middleware für autonome Robotersysteme: Zenoh und CAN/CANopen-Integration in ROS2

**Technologien:** ROS2, Python, Zenoh, DDS, CAN/CANopen, PyQt6

**Projektziel**

Untersuchung einer latenzarmen Kommunikationsmiddleware für mobile Robotersysteme sowie Integration des Rover Energy Systems (RES) in eine ROS2-basierte Kommunikationsarchitektur.

**Umsetzung**

- Inbetriebnahme und Integration eines CAN/CANopen-zu-ROS2-Gateways zur Bereitstellung von Energiedaten.
- Erweiterung der Groundstation zur Visualisierung und Steuerung von RES-Komponenten.
- Experimentelle Untersuchung der Kommunikationsleistung von Zenoh und DDS unter unterschiedlichen Netzwerkbedingungen.

**Ergebnis**

Die Integration ermöglicht die Bereitstellung und Visualisierung von Energiedaten innerhalb der ROS2-Umgebung. Die Kommunikationstests zeigten für Zenoh bei niedrigen bis mittleren Datenraten eine stabile Datenübertragung mit geringen Paketverlusten unter den untersuchten Bedingungen.

**Schwerpunkte:** Robotiksoftware, Systemintegration, Kommunikationsmiddleware, CAN/CANopen, Netzwerktests und Datenvisualisierung.

[Projekt im Detail ansehen](/projects/zenoh-canopen/)

---


### 03 | Linienverfolgung und Streckenwahl mit einem Zumo-Roboter

**Teamprojekt (2 Personen)**

**Technologien:** Simulink · Arduino · Reflexionssensorik · Robotersteuerung

**Projektziel**

Entwicklung einer Steuerung für einen Zumo-Roboter zur selbstständigen Linienverfolgung, Sackgassenerkennung und bevorzugten Auswahl schmaler Linien an Kreuzungen.

**Mein Beitrag**

Entwicklung der Linienpositionserkennung und der Steuerungslogik zur Bestimmung der Fahrtrichtung sowie gemeinsame Umsetzung der Motoransteuerung.

**Ergebnis**

Erfolgreiche Linienverfolgung und Sackgassenerkennung mit akustischer Signalisierung beim Befahren schmaler Linien.

**Schwerpunkte:** Mobile Robotik · Sensorverarbeitung · Modellbasierte Entwicklung mit Simulink · Robotersteuerung · Logische Fahrentscheidungen

[Projekt im Detail ansehen](/projects/zumo-line-follower/)

---

## Technische Kenntnisse

**Robotik & Systemintegration**

ROS2 · Mobile Robotik · Sensorintegration · CAN/CANopen · Zenoh · DDS

**Programmierung & Entwicklungsumgebungen**

Python · C · C++ · MATLAB/Simulink · Linux · Git

**Robot Perception & KI**

3D-LiDAR · 3D-Objekterkennung · Punktwolkenverarbeitung · Computer Vision · Machine Learning

**Systementwicklung & Evaluation**

Softwarearchitektur · Risikobewertung · Experimentelle Tests · Datenanalyse · Fehlersuche

---

## Methodische und persönliche Kompetenzen

Analytisches Denken · Problemlösung · Systemdenken · Teamarbeit · Eigenständiges Arbeiten · Technische Kommunikation

---

## Kontakt

Weitere Informationen und Kontaktdaten sind über mein GitHub- und LinkedIn-Profil verfügbar.
