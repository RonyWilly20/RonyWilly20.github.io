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

*Energy Monitoring and Distribution Modules (EMDM) sind für die Verteilung und Steuerung der elektrischen Energie einzelner Komponenten zuständig. Sie ermöglichen die Messung von Spannung, Strom sowie die Erfassung des Energieverbrauchs.*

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
  style="width: 100%; max-width: 1200px; height: auto;">

*Das EMDM-Widget wurde mithilfe von PyQt6 in die bestehende Groundstation integriert. Die RES-Daten werden über ROS2-Topics empfangen und tabellarisch sowie grafisch in Echtzeit dargestellt.*

*Die Datenverarbeitung und die Benutzeroberfläche laufen in separaten Threads. Zusätzlich ermöglicht das Widget die Steuerung der EMDM-Module sowie die Aufzeichnung der Messdaten.*

### Darstellung des EMDM-Widgets in der Groundstation-Applikation
  
<!-- Bild 2: Screenshot des entwickelten EMDM-Widgets -->
<img
  src="/projects/zenoh-canopen/images/Groundstation_final.JPG"
  alt="Rover ARES mit 3D-LiDAR-Sensor"
  style="width: 100%; max-width: 1200px; height: auto;">

*• Das EMDM-Widget stellt die Energieparameter der einzelnen EMDM-Nodes in zeitlicher Reihenfolge tabellarisch dar.*

*• Der Statusbereich zeigt die einzelnen Betriebszustände sowie den Gesamtstatus an und ermöglicht über drei Bedienelemente die Steuerung der Bestromung.* 

*• Zwei weitere Bedienelemente dienen der Datenspeicherung als CSV und ROS2-Bag.* 

*• Die Plot-Visualisierung stellt die Messwerte als Zeitreihen dar, wobei Checkboxen die gezielte Auswahl der anzuzeigenden Messgrößen ermöglichen.*

*• Diagnosemeldungen dienen der Echtzeitüberwachung der Systemzustände.*

### Versuchsaufbau der Zenohtest über WLAN und Ethernet

<!-- Bild 1: Rover Energy System oder Versuchsaufbau -->
<img
  src="/projects/zenoh-canopen/images/Versuchsaufbau Zenohtests.JPG"
  alt="Rover ARES mit 3D-LiDAR-Sensor"
  style="width: 100%; max-width: 900px; height: auto;">

*Bei den Zenoh-Tests über Ethernet sind das CM4-System und der Laptop über Ethernet-Kabel mit einem gemeinsamen WLAN-Router verbunden. Bei den WLAN-Tests erfolgt die Kommunikation hingegen drahtlos über einen gemeinsamen Access Point unter Verwendung der Ubiquiti-Antennen.*

<!-- Optional: Ergebnisgrafik oder Demonstrationsvideo -->

### Ergebnisse der Zenohtest über Ethernet

<img
  src="/projects/zenoh-canopen/images/Testergebnisse 20ms_5pt_Störung_Ethernet.JPG"
  alt="Rover ARES mit 3D-LiDAR-Sensor"
  style="width: 100%; max-width: 900px; height: auto;">
  
*Bei diesem Test wurde künstlich eine zusätzliche Latenz von 20 ms sowie eine Paketverlustrate von 5 % erzeugt, um das Verhalten von Zenoh unter gestörten Netzwerkbedingungen zu untersuchen.*

*Die ursprünglichen Testkonfigurationen von 50 kB bei 100 Hz und 0,5 MB bei 10 Hz erwiesen sich unter diesen Bedingungen als instabil beziehungsweise nicht funktionsfähig.*

*Anschließend wurden alternative Kombinationen aus Paketgröße und Publikationsfrequenz untersucht, um trotz der Netzwerkstörung eine möglichst stabile Kommunikation zu ermöglichen.*

---

*Weitere technische Details zur Implementierung und Evaluation erläutere ich gerne im persönlichen Gespräch.*

[← Zurück zum Portfolio](/)
