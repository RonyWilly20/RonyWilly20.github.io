---
layout: default
title: ROS2-Integration des Rover Energy Systems und Zenoh-Evaluation
permalink: /projects/zenoh-canopen/
---

[← Zurück zum Portfolio](/)

# ROS2-Integration des Rover Energy Systems und Evaluation von Zenoh

**Mechatronikprojekt \| Robotik-Club FRoST**

**Technologien:** ROS2 · Python · CAN/CANopen · Zenoh · PyQt6 · Ethernet/WLAN

---

<img
  src="/projects/zenoh-canopen/images/emdm_picture.jpg"
  alt="Rover ARES mit 3D-LiDAR-Sensor"
  style="width: 100%; max-width: 500px; height: auto;">

**Energy Monitoring and Distribution Modules (EMDM) sind für die Verteilung und Steuerung der elektrischen Energie einzelner Komponenten zuständig. Sie ermöglichen die Messung von Spannung, Strom sowie die Erfassung des Energieverbrauchs**

## Das Projekt

Im Rahmen meines Mechatronikprojekts beschäftigte ich mich mit der Integration des Rover Energy Systems (RES) in die ROS2-basierte Kommunikationsumgebung des FRoST-Rovers.

Ziel war es, die Kommunikation mit den Energiemanagementkomponenten wiederherzustellen, deren Daten in einer Groundstation nutzbar zu machen und Zenoh als alternative ROS2-Middleware unter verschiedenen Netzwerkbedingungen zu untersuchen.

## Mein Beitrag

- **RES-Gateway:** Wiederinbetriebnahme und Erweiterung der CANopen-ROS2-Schnittstelle zur Verarbeitung von Mess-, Status- und Diagnoseinformationen.
- **Groundstation:** Entwicklung eines PyQt6-Widgets zur Visualisierung von Energiedaten, Überwachung, Steuerung und Datenaufzeichnung.
- **Middleware-Evaluation:** Experimentelle Untersuchung der Kommunikationsstabilität von Zenoh über Ethernet und WLAN bei unterschiedlichen Datenraten und Netzwerkbedingungen.

## Ergebnis

Das RES-Gateway wurde erfolgreich in Betrieb genommen. Die Energiedaten und Diagnoseinformationen konnten über ROS2 bereitgestellt und in der Groundstation visualisiert und verarbeitet werden.

Die Netzwerktests zeigten eine stabile Zenoh-Kommunikation bei niedrigen bis mittleren Datenraten. Bei hoher Kommunikationslast traten jedoch erhöhte Paketverluste und Verbindungsabbrüche auf.

Die Ergebnisse verdeutlichen den Einfluss von Netzwerkbedingungen, Kommunikationsparametern und Systemleistung auf die Übertragungsqualität.

---

## Projekteinblicke

### Design des EMDM-Widgets

<img
  src="/projects/zenoh-canopen/images/EMDM-Widget Flowchart.JPG"
  alt="Rover ARES mit 3D-LiDAR-Sensor"
  style="width: 100%; max-width: 500px; height: auto;">

** Beschreibung**

### Darstellung des EMDM-Widgets in der Groundstation-Applikation
  
<!-- Bild 2: Screenshot des entwickelten EMDM-Widgets -->
<img
  src="/projects/zenoh-canopen/images/Groundstation_final.JPG"
  alt="Rover ARES mit 3D-LiDAR-Sensor"
  style="width: 100%; max-width: 500px; height: auto;">

** Beschreibung**

### Versuchsaufbau der Zenohtest über WLAN und Ethernet

<!-- Bild 1: Rover Energy System oder Versuchsaufbau -->
<img
  src="/projects/zenoh-canopen/images/Versuchsaufbau Zenohtests.JPG"
  alt="Rover ARES mit 3D-LiDAR-Sensor"
  style="width: 100%; max-width: 500px; height: auto;">

** Beschreibung**

<!-- Optional: Ergebnisgrafik oder Demonstrationsvideo -->

### Ergebnisse der Zenohtest über WLAN und Ethernet

<img
  src="/projects/zenoh-canopen/images/Testergebnisse 20ms_5pt_Störung_Ethernet.JPG"
  alt="Rover ARES mit 3D-LiDAR-Sensor"
  style="width: 100%; max-width: 500px; height: auto;">

** Beschreibung**
---

*Weitere technische Details zur Implementierung und Evaluation erläutere ich gerne im persönlichen Gespräch.*

[← Zurück zum Portfolio](/)
