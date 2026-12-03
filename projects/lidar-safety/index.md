---
layout: default
title: Echtzeit-Sicherheitsarchitektur für mobile Robotersysteme
permalink: /projects/lidar-safety/
---

[← Zurück zum Portfolio]({{ '/' | relative_url }})

# Echtzeit-Sicherheitsarchitektur für mobile Robotersysteme

**Bachelorarbeit** | **Rover ARES – Robotik-Club FRoST**

**Technologien:** ROS2 · Python · C++ · 3D-LiDAR · NVIDIA Jetson · Computer Vision

---


<img
  src="/projects/lidar-safety/images/Rover_with_LiDAR.jpg"
  alt="Rover ARES mit 3D-LiDAR-Sensor"
  style="width: 100%; max-width: 500px; height: auto;">

*ARES (Advanced Robotic Exploration System) vom FRoST-Team*

## Das Projekt

Im Rahmen meiner Bachelorarbeit entwickelte und evaluierte ich eine Echtzeit-Sicherheitsarchitektur für den mobilen Rover ARES.

Ziel war es, mithilfe von 3D-LiDAR-Daten Hindernisse in der Umgebung zu erkennen, potenzielle Kollisionsrisiken zu bewerten und geeignete Sicherheitsreaktionen automatisch auszulösen.

Die entwickelte Lösung verbindet KI-gestützte Objekterkennung mit einer modularen Sicherheitslogik und wurde auf einem realen Robotersystem implementiert.

## Mein Beitrag

- **Systementwicklung:** Konzeption, Implementierung und Integration einer modularen Sicherheitsarchitektur in ROS2.
- **Robot Perception:** Einbindung einer KI-gestützten 3D-Objekterkennung sowie ergänzender Hinderniserkennung.
- **Sicherheitsfunktionen:** Entwicklung einer Risikobewertung zur automatischen Anpassung der Fahrbefehle.
- **Evaluation:** Durchführung und Auswertung kontrollierter Fahrversuche zur Überprüfung der Sicherheitsreaktionen.

## Ergebnis

Die Sicherheitsarchitektur wurde erfolgreich auf dem Rover ARES implementiert.

In den durchgeführten Fahrversuchen führten erkannte Hindernisse zu automatischen Geschwindigkeitsreduktionen beziehungsweise Schutzstopps. In den untersuchten Szenarien konnten dadurch Kollisionen verhindert werden.

Das Projekt demonstriert die Integration von 3D-Wahrnehmung, KI-basierter Objekterkennung und sicherheitsorientierter Robotiksoftware in einem realen mobilen Robotersystem.

---

## Projekteinblicke

### Definierte Bereiche zwischen dem ARES-Rover und einem Hindernis

<img
  src="/projects/lidar-safety/images/Bereiche beim Fahren.JPG"
  alt="Rover ARES mit 3D-LiDAR-Sensor"
  style="width: 100%; max-width: 900px; height: auto;">

*Der Abstand zwischen dem ARES-Rover und einem Hindernis vorne wird in Bereichen unterteilt. Die Präsenz von Hindernissen in den verschiedenen Bereichen löst unterschiedliche Sicherheitsreaktionen aus.*

### RViz2-Visualisierung der erkannten Hindernisse

<video controls
       controlsList="nodownload"
       disablePictureInPicture
       preload="metadata" 
       playsinline
       style="width: 100%; max-width: 900px;">
  <source src="/projects/lidar-safety/images/ARES%20drive%20outside%20short.mp4"
          type="video/mp4">
</video>

*Demonstration der Detektion von Hindernissen im Sichtfeld des 3D-LiDAR-Sensors in RViZ.*

### Demonstration der Sicherheitsreaktion

<video controls
       controlsList="nodownload"
       disablePictureInPicture
       preload="metadata" 
       playsinline
       style="width: 100%; max-width: 900px; height: 400px; object-fit: contain;">
  <source src="/projects/lidar-safety/images/Safety Architecture On.mp4"
          type="video/mp4">
</video>

*Demonstration der automatischen Sicherheitsreaktion des Rovers ARES.*

---

*Weitere technische Details zum Systemdesign und zur Evaluation erläutere ich gerne im persönlichen Gespräch.*

[← Zurück zum Portfolio]({{ '/' | relative_url }})
