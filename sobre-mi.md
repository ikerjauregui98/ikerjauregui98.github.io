---
layout: page
title: "Sobre mí"
subtitle: "Periodismo de datos, investigación y narrativa visual."
permalink: /sobre-mi/
---

<style>
  .about-wrapper {
    max-width: 820px;
    margin: 0 auto;
    color: #2d3748;
    line-height: 1.65;
  }

  .about-header {
    display: flex;
    align-items: center;
    gap: 28px;
    background: #ffffff;
    border: 1px solid #cbd5e0;
    border-radius: 10px;
    padding: 28px;
    margin-bottom: 24px;
  }

  .about-avatar {
    width: 160px;
    height: 160px;
    flex-shrink: 0;
    border-radius: 50%;
    overflow: hidden;
    border: 3px solid #cbd5e0;
    background-color: #f8fafc;
  }

  .about-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  .about-bio h2 {
    margin: 0 0 6px;
    font-size: 1.65rem;
    color: #1a202c;
    border: none;
  }

  .about-role {
    margin: 0 0 12px;
    font-size: 1rem;
    font-weight: 600;
    color: #4a5568;
  }

  .about-bio p {
    margin: 0 0 16px;
    font-size: 0.98rem;
  }

  .about-links {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }

  .about-btn {
    display: inline-block;
    padding: 6px 14px;
    border-radius: 6px;
    border: 1px solid #cbd5e0;
    background: #f8fafc;
    color: #2d3748;
    text-decoration: none;
    font-size: 0.9rem;
    font-weight: 500;
  }

  .about-btn:hover {
    background: #edf2f7;
    color: #1a202c;
    text-decoration: none;
  }

  .about-btn-dark {
    background: #4a5568;
    border-color: #4a5568;
    color: #ffffff;
  }

  .about-btn-dark:hover {
    background: #2d3748;
    color: #ffffff;
  }

  .about-card {
    background: #ffffff;
    border: 1px solid #cbd5e0;
    border-radius: 10px;
    padding: 24px 28px;
    margin-bottom: 20px;
  }

  .about-card h3 {
    margin: 0 0 14px;
    font-size: 1.2rem;
    color: #1a202c;
    border-bottom: 1px solid #e2e8f0;
    padding-bottom: 8px;
  }

  .about-list {
    list-style: none;
    padding: 0;
    margin: 0;
  }

  .about-list li {
    margin-bottom: 14px;
  }

  .about-list li:last-child {
    margin-bottom: 0;
  }

  .about-item-title {
    font-weight: 700;
    color: #1a202c;
    display: block;
  }

  .about-item-meta {
    font-size: 0.88rem;
    color: #718096;
    display: block;
    margin-bottom: 4px;
  }

  .about-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  .about-tag {
    background: #f8fafc;
    border: 1px solid #cbd5e0;
    color: #4a5568;
    padding: 4px 10px;
    border-radius: 6px;
    font-size: 0.88rem;
  }

  @media (max-width: 680px) {
    .about-header {
      flex-direction: column;
      text-align: center;
    }

    .about-links {
      justify-content: center;
    }
  }
</style>

<div class="about-wrapper">
  <div class="about-header">
    <div class="about-avatar">
      <img src="{{ '/assets/img/retrato-iker.jpg' | relative_url }}" alt="Iker Jáuregui">
    </div>
    <div class="about-bio">
      <h2>Iker Jáuregui</h2>
      <div class="about-role">Editor y periodista · Datos, investigación y narrativa editorial</div>
      <p>
        Editor y periodista con experiencia en medios impresos y digitales, especializado en datos, investigación y contenidos culturales. Coordinación de equipos editoriales, estrategias digitales y trabajo con grandes volúmenes de información combinando rigor periodístico y sensibilidad narrativa.
      </p>
      <div class="about-links">
        <a class="about-btn about-btn-dark" href="https://muckrack.com/iker-jauregui" target="_blank" rel="noopener noreferrer">Muck Rack</a>
        <a class="about-btn" href="{{ '/' | relative_url }}">Ver proyectos</a>
      </div>
    </div>
  </div>

  <div class="about-card">
    <h3>Trayectoria</h3>
    <ul class="about-list">
      <li>
        <span class="about-item-title">El Confidencial — Redactor Unidad de datos</span>
        <span class="about-item-meta">2026 – actual</span>
        <span>Búsqueda y tratamiento de información, análisis de bases de datos, detección de enfoques noticiosos y redacción de noticias, reportajes y contenidos de investigación en colaboración con distintas áreas de la redacción.</span>
      </li>
      <li>
        <span class="about-item-title">Travesías — Coordinador editorial</span>
        <span class="about-item-meta">2022 – actual</span>
        <span>Responsable de la edición impresa mensual de una de las revistas de viajes más importantes de México, estableciendo el calendario editorial, coordinando el equipo editorial y produciendo y editando historias destacadas. Supervisión de la versión digital de la revista, desarrollando contenido para web y redes sociales.</span>
      </li>
      <li>
        <span class="about-item-title">El Financiero — Community Manager y redactor web</span>
        <span class="about-item-meta">2022</span>
        <span>Gestión de redes sociales para uno de los principales periódicos financieros en México, programando y produciendo contenidos en su ecosistema digital, monitoreando tendencias y creando contenido optimizado para SEO en el sitio web.</span>
      </li>
      <li>
        <span class="about-item-title">Quinto Elemento Lab — Asistente de investigación</span>
        <span class="about-item-meta">2021 – 2022</span>
        <span>Asistente del equipo de periodismo de Quinto Elemento, participando en investigaciones periodísticas mediante la recuperación y organización de información de grandes bases de datos.</span>
      </li>
    </ul>
  </div>

  <div class="about-card">
    <h3>Herramientas y metodología</h3>
    <div class="about-tags">
      <span class="about-tag">Análisis de bases de datos</span>
      <span class="about-tag">Periodismo de investigación</span>
      <span class="about-tag">Edición impresa y digital</span>
      <span class="about-tag">SEO y redes sociales</span>
      <span class="about-tag">Jekyll / HTML / CSS</span>
    </div>
  </div>

  <div class="about-card">
    <h3>Formación</h3>
    <ul class="about-list">
      <li>
        <span class="about-item-title">Máster en Periodismo de Investigación, Nuevas Narrativas, Datos, Factchecking, Transparencia e Inteligencia Artificial</span>
        <span class="about-item-meta">Universidad Rey Juan Carlos y El Confidencial</span>
      </li>
      <li>
        <span class="about-item-title">Grado en Comunicación con especialización en Periodismo</span>
        <span class="about-item-meta">Universidad Iberoamericana Ciudad de México</span>
      </li>
    </ul>
  </div>
</div>
