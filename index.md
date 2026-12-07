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


/* Robotik-Profil auf der Startseite */

.robotics-intro {
  max-width: 900px;
  margin: 20px auto 50px;
  text-align: center;
}

.robotics-eyebrow {
  color: #159957;
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 1.5px;
}

.robotics-intro h1 {
  font-size: clamp(1.7rem, 3vw, 2.3rem);
  line-height: 1.25;
  color: #243746;
  margin: 15px 0 20px;
}

.robotics-lead {
  font-size: 1.08rem;
  line-height: 1.7;
  color: #334155;
}

.robotics-description {
  color: #64748b;
  line-height: 1.7;
}

.robotics-areas {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
  margin: 30px 0;
  text-align: left;
}

.robotics-area {
  background: #f5f7fa;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 18px;
}

.robotics-area h3 {
  font-size: 1rem;
  margin: 0 0 8px;
  color: #243746;
}

.robotics-area p {
  margin: 0;
  font-size: 0.88rem;
  color: #64748b;
}

.robotics-growth {
  font-size: 0.95rem;
  color: #334155;
}

.robotics-project-link {
  display: inline-block;
  margin-top: 15px;
  color: #159957;
  font-weight: 600;
  text-decoration: none;
}

@media (max-width: 520px) {
  .robotics-areas {
    grid-template-columns: 1fr;
  }
}
  
</style>

<div class="portfolio-home">

  
<section class="portfolio-intro robotics-intro">

  <p class="robotics-eyebrow">
    MECHATRONIK · ROBOTICS R&D
  </p>

  <h1>Robotik vom Wahrnehmen bis zum Handeln</h1>

  <p class="robotics-lead">
    Mein Ziel ist es, die vier Bereiche
    Wahrnehmung, Navigation, Manipulation und
    Mensch-Roboter-Interaktion praktisch zu beherrschen
    und in intelligenten Robotersystemen zu verbinden.
  </p>

  <p class="robotics-description">
    Meine bisherigen Projekte in der mobilen Robotik,
    3D-LiDAR-Wahrnehmung, Robotiksoftware und
    Mensch-Roboter-Interaktion bilden dafür
    eine praktische Grundlage.
  </p>

  <div class="robotics-areas">

    <div class="robotics-area">
      <h3>Wahrnehmung</h3>
      <p>3D-LiDAR · Objekterkennung</p>
    </div>

    <div class="robotics-area">
      <h3>Navigation</h3>
      <p>Linienverfolgung · Fahrsteuerung</p>
    </div>

    <div class="robotics-area">
      <h3>Manipulation</h3>
      <p>KINOVA · Bewegungssteuerung</p>
    </div>

    <div class="robotics-area">
      <h3>Mensch-Roboter-Interaktion</h3>
      <p>Sprachsteuerung · Groundstation</p>
    </div>

  </div>

  <p class="robotics-growth">
    <strong>Meine Weiterentwicklung:</strong>
    Python · Machine Learning · Software Engineering
  </p>

  <a href="#projekte" class="robotics-project-link">
    Meine Projekte ansehen &darr;
  </a>

</section>


  <h2 id="projekte">Ausgewählte Projekte</h2>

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
