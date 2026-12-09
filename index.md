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



/* Über mich und technische Kenntnisse */

.portfolio-profile {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
  margin: 40px 0 45px;
  align-items: stretch;
}

.profile-panel {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 26px;
}

.profile-panel h2 {
  font-size: 1.35rem;
  color: #243746;
  margin: 0 0 22px;
}

.profile-panel > p {
  font-size: 0.94rem;
  line-height: 1.75;
  color: #475569;
  margin-bottom: 16px;
}

.skill-group {
  padding-bottom: 13px;
  margin-bottom: 15px;
  border-bottom: 1px solid #e2e8f0;
}

.skill-group:last-child {
  border-bottom: none;
  padding-bottom: 0;
  margin-bottom: 0;
}

.skill-group h3 {
  font-size: 0.95rem;
  font-weight: 600;
  color: #243746;
  margin: 0 0 8px;
}

.skill-group p {
  font-size: 0.9rem;
  line-height: 1.65;
  color: #64748b;
  margin: 0;
}

.skill-development h3 {
  color: #159957;
}

/* Responsive Design */

@media (max-width: 700px) {
  .portfolio-profile {
    grid-template-columns: 1fr;
    gap: 18px;
  }

  .profile-panel {
    padding: 20px;
  }
}

/* Name des Portfolio-Inhabers */

.portfolio-owner {
  text-align: center;
  margin: 10px 0 25px;
}

.portfolio-owner a {
  font-size: 1.05rem;
  font-weight: 600;
  color: #159957;
  text-decoration: none;
}

.portfolio-owner a:hover {
  text-decoration: underline;
}
  

</style>

<div class="portfolio-home">


<div class="portfolio-owner">
  <a
    href="https://www.linkedin.com/in/kwamou-william-512095264"
    target="_blank"
    rel="noopener noreferrer">
    William Kwamou
  </a>
</div>

  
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

    

<!-- PROJEKT 4: KINOVA-ROBOTERARM -->

<article class="portfolio-card">

  <img
    src="/projects/kinova-arm-voice-control/images/kinova arm bild.JPG"
    alt="KINOVA-Roboterarm im Versuchsaufbau"
    loading="lazy">

  <div class="portfolio-card-content">

    <h3>Sprachgesteuerte Mensch-Roboter-Interaktion</h3>

    <p class="portfolio-tech">
      MATLAB · KINOVA · Sprachverarbeitung · Robotersteuerung
    </p>

    <p>
      Entwicklung eines Systems zur Sprachsteuerung eines
      KINOVA-Roboterarms. Nach einer anfänglichen manuellen
      Führung sollte der Roboter mehrere aufeinanderfolgende
      Aufgaben zur Handhabung einer Flasche durch einzelne
      Sprachbefehle ausführen.
    </p>

    <a class="portfolio-link"
       href="/projects/kinova-arm-voice-control/">
      Projekt ansehen &rarr;
    </a>

  </div>

</article>


  </div>

  
<section class="portfolio-profile">

  <!-- ÜBER MICH -->

  <div class="profile-panel">

    
  <h2>Über mich</h2>
  
    <p>
      Mein fachlicher Hintergrund ist die Mechatronik.
      Durch Hochschulprojekte und mein Engagement im
      Robotik-Club FRoST habe ich praktische Erfahrung
      in der Entwicklung, Integration und Erprobung
      von Robotersystemen gesammelt.
    </p>
    
    <p>
      Ich arbeite analytisch und lösungsorientiert,
      sowohl eigenständig als auch im Team.
      Besonders motiviert mich, technische Herausforderungen
      zu untersuchen, Lösungen zu entwickeln und ihre
      Funktionsfähigkeit an realen Systemen zu überprüfen.
    </p>
    
    <p>
      Diese Erfahrungen bilden die Grundlage für meine
      weitere fachliche Entwicklung im Bereich intelligenter
      Robotersysteme und meine angestrebte Tätigkeit
      in Forschung und Entwicklung.
    </p>


  </div>

  <!-- TECHNISCHE KENNTNISSE -->

  <div class="profile-panel">

  <h2>Technische Kenntnisse</h2>

    <div class="skill-group">
      <h3>Robotik & Systemintegration</h3>
      <p>
        ROS2 · Mobile Robotik · CAN/CANopen ·
        Zenoh · TF2
      </p>
    </div>

    <div class="skill-group">
      <h3>Programmierung & Werkzeuge</h3>
      <p>
        Python · C · C++ · MATLAB/Simulink ·
        Linux · Git · PyQt6
      </p>
    </div>

    <div class="skill-group">
      <h3>Sensorik & Robot Perception</h3>
      <p>
        3D-LiDAR · Punktwolkenverarbeitung ·
        3D-Objekterkennung · Objektverfolgung
      </p>
    </div>

    <div class="skill-group skill-development">
      <h3>Aktuell im Ausbau</h3>
      <p>
        Sensorfusion · Machine Learning ·
        Computer Vision · Software Engineering
      </p>
    </div>

  </div>

</section>


<hr>

<div class="portfolio-contact">

  <h2>Kontakt</h2>

    <p>
      Interesse an meinen Projekten oder einem
      fachlichen Austausch?
    </p>
  
    <p>
      &nbsp;
      <a href="https://www.linkedin.com/in/kwamou-william-512095264">
        LinkedIn
      </a>
    </p>
    

</div>

</div>
