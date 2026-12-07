---
layout: default
title: Robotics Engineering Portfolio
---

<style>
.portfolio-home {
  font-family: inherit;
}

/* Vorstellung */
.portfolio-intro {
  text-align: center;
  margin: 20px 0 42px;
}

.portfolio-intro h1 {
  font-size: 2rem;
  margin-bottom: 12px;
}

.portfolio-subtitle {
  color: #526579;
  font-weight: 600;
  margin-bottom: 16px;
}

/* Projektkarten */
.portfolio-projects {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 20px;
  margin: 25px 0 45px;
}

.portfolio-card {
  border: 1px solid #dfe5eb;
  border-radius: 12px;
  overflow: hidden;
  background: #ffffff;
  display: flex;
  flex-direction: column;
  transition: box-shadow 0.2s ease;
}

.portfolio-card:hover {
  box-shadow: 0 6px 20px rgba(0,0,0,0.10);
}

.portfolio-card img {
  width: 100%;
  height: 190px;
  object-fit: contain;
  background: #f3f5f7;
  display: block;
}

.portfolio-card-content {
  padding: 18px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.portfolio-card h3 {
  font-size: 1.1rem;
  margin: 0 0 12px;
  line-height: 1.4;
}

.portfolio-card p {
  font-size: 0.94rem;
  line-height: 1.6;
}

.portfolio-tech {
  font-size: 0.82rem !important;
  color: #64748b;
  font-weight: 600;
}

.portfolio-link {
  display: inline-block;
  margin-top: auto;
  padding-top: 12px;
  font-weight: 600;
  text-decoration: none;
}

/* Kenntnisse und Kontakt */
.portfolio-skills {
  background: #f5f7fa;
  padding: 22px;
  border-radius: 10px;
  margin-bottom: 30px;
}

.portfolio-skills p {
  margin-bottom: 10px;
}

.portfolio-contact {
  text-align: center;
  padding: 15px 0 25px;
}
</style>

<div class="portfolio-home">

  <section class="portfolio-intro">

    <h1>Robotik & intelligente Systeme</h1>

    <p class="portfolio-subtitle">
      Robotik · Robot Perception · Computer Vision · Machine Learning
    </p>


    <p>
      Mein berufliches Ziel ist es, mich auf die Entwicklung
      intelligenter Robotersysteme zu spezialisieren,
      insbesondere an der Schnittstelle von Robotik,
      Computer Vision und Machine Learning.
      Dabei möchte ich in Forschung und Entwicklung (R&D)
      an innovativen Lösungen für autonome Robotersysteme mitwirken.
    </p>
    
    <p>
      Durch mein Mechatronikstudium und meine praktischen Projekte
      im Robotik-Club FRoST habe ich bereits Erfahrungen in
      Robotiksoftware, Sensorintegration und der Entwicklung
      realer Robotersysteme gesammelt.
      Auf dieser Grundlage möchte ich meine fachliche Expertise
      kontinuierlich ausbauen und mittelfristig
      technische Führungsverantwortung übernehmen.
    </p>


  </section>

  <h2>Ausgewählte Projekte</h2>

  <div class="portfolio-projects">

    <!-- PROJEKT 1: BACHELORARBEIT -->

    <article class="portfolio-card">

      <img
        src="/projects/lidar-safety/images/Rover_with_LiDAR.jpg"
        alt="Rover ARES mit 3D-LiDAR-Sensor"
        loading="lazy">

      <div class="portfolio-card-content">

        <h3>Echtzeit-Sicherheitsarchitektur für mobile Robotersysteme</h3>

        <p class="portfolio-tech">
          ROS2 · Python · C++ · 3D-LiDAR · NVIDIA Jetson
        </p>

        <p>
          Entwicklung und Evaluation einer Sicherheitsarchitektur
          zur Erkennung von Hindernissen, Bewertung
          von Kollisionsrisiken und automatischen
          Anpassung der Fahrgeschwindigkeit.
        </p>

        <a class="portfolio-link"
           href="/projects/lidar-safety/">
          Projekt ansehen →
        </a>

      </div>
    </article>

    <!-- PROJEKT 2: RES UND ZENOH -->

    <article class="portfolio-card">

      <img
        src="/projects/zenoh-canopen/images/emdm_picture.jpg"
        alt="Rover Energy System oder Versuchsaufbau"
        loading="lazy">

      <div class="portfolio-card-content">

        <h3>ROS2-Integration des Rover Energy Systems und Zenoh-Evaluation</h3>

        <p class="portfolio-tech">
          ROS2 · Python · CAN/CANopen · Zenoh · PyQt6
        </p>

        <p>
          Wiederinbetriebnahme und Erweiterung eines
          CANopen-ROS2-Gateways, Entwicklung eines
          Groundstation-Widgets und Untersuchung
          von Zenoh unter verschiedenen Netzwerkbedingungen.
        </p>

        <a class="portfolio-link"
           href="/projects/zenoh-canopen/">
          Projekt ansehen →
        </a>

      </div>
    </article>

    <!-- PROJEKT 3: ZUMO-ROBOTER -->

    <article class="portfolio-card">

      <img
        src="/projects/zumo-line-follower/images/Zumo_Roboter.jpg"
        alt="Zumo-Roboter für autonome Linienverfolgung"
        loading="lazy">

      <div class="portfolio-card-content">

        <h3>Linienverfolgung und Streckenwahl mit einem Zumo-Roboter</h3>

        <p class="portfolio-tech">
          Simulink · Arduino · Reflexionssensorik
        </p>

        <p>
          Entwicklung einer Robotersteuerung zur
          selbstständigen Linienverfolgung,
          Sackgassenerkennung und akustischen
          Signalisierung beim Befahren schmaler Linien.
        </p>

        <a class="portfolio-link"
           href="/projects/zumo-line-follower/">
          Projekt ansehen →
        </a>

      </div>
    </article>

  </div>

  <h2>Technische Kenntnisse</h2>

  <div class="portfolio-skills">

    <p>
      <strong>Robotik & Systemintegration:</strong><br>
      ROS2 · Mobile Robotik · Sensorintegration ·
      CAN/CANopen · Zenoh
    </p>

    <p>
      <strong>Programmierung & Entwicklung:</strong><br>
      Python · C · C++ · MATLAB/Simulink · Linux · Git
    </p>

    <p>
      <strong>Robot Perception & KI:</strong><br>
      3D-LiDAR · 3D-Objekterkennung ·
      Punktwolkenverarbeitung · Machine Learning
    </p>

    </div>
  
    <h2>Über mich</h2>
  
    <p>
      Ich arbeite analytisch und lösungsorientiert und
      interessiere mich besonders für die Verbindung
      von Robotik, Computer Vision und Machine Learning.
      Mein berufliches Ziel ist die Entwicklung und
      Weiterentwicklung intelligenter Robotersysteme.
    </p>
  
    <hr>
  
    <div class="portfolio-contact">

    <h2>Kontakt</h2>

    <p>
      <a href="https://github.com/DEIN-USERNAME">
        GitHub-Profil
      </a>
      ·
      <a href="https://www.linkedin.com/in/DEIN-PROFIL/">
        LinkedIn
      </a>
    </p>

  </div>

</div>
