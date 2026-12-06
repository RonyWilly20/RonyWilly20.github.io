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

<!-- Bild 1: Rover Energy System oder Versuchsaufbau -->

<!-- Bild 2: Screenshot des entwickelten EMDM-Widgets -->

<!-- Optional: Ergebnisgrafik oder Demonstrationsvideo -->

---

*Weitere technische Details zur Implementierung und Evaluation erläutere ich gerne im persönlichen Gespräch.*

[← Zurück zum Portfolio](/)
