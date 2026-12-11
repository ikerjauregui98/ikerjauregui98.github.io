\---

layout: page
title: "Sobre mí"
subtitle: "Periodismo de datos, investigación y narrativa visual."
permalink: /sobre-mi/
---

<style>
  .cv-container {
    font-family: inherit;
    color: #222;
    max-width: 960px;
    margin: 0 auto;
  }

  /\* Cabecera de perfil con espacio para retrato \*/
  .cv-hero {
    display: grid;
    grid-template-columns: 200px 1fr;
    gap: 32px;
    align-items: center;
    background: #ffffff;
    border: 1px solid #e1e4e8;
    border-radius: 12px;
    padding: 28px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
    margin-bottom: 28px;
  }

  .cv-avatar-wrapper {
    width: 200px;
    height: 200px;
    border-radius: 50%;
    overflow: hidden;
    border: 3px solid #007bff;
    background-color: #f4f6f9;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    margin: 0 auto;
  }

  .cv-avatar-wrapper img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  .cv-avatar-placeholder {
    text-align: center;
    padding: 15px;
    font-size: 0.85rem;
    color: #666;
    line-height: 1.35;
  }

  .cv-bio h2 {
    margin: 0 0 6px 0;
    font-size: 1.75rem;
    font-weight: 700;
    color: #111;
  }

  .cv-role-badge {
    display: inline-block;
    background: #eef5ff;
    color: #0062cc;
    font-size: 0.85rem;
    font-weight: 600;
    padding: 4px 12px;
    border-radius: 20px;
    margin-bottom: 14px;
  }

  .cv-bio p {
    font-size: 1rem;
    line-height: 1.6;
    color: #444;
    margin: 0 0 18px 0;
  }

  /\* Enlaces de contacto y muestras \*/
  .cv-contact-bar {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }

  .cv-chip-link {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 7px 13px;
    font-size: 0.85rem;
    font-weight: 600;
    color: #333;
    background: #f8f9fa;
    border: 1px solid #d8dee4;
    border-radius: 6px;
    text-decoration: none !important;
    transition: all 0.2s ease;
  }

  .cv-chip-link:hover {
    background: #007bff;
    color: #ffffff !important;
    border-color: #007bff;
  }

  .cv-chip-link.primary {
    background: #007bff;
    color: #ffffff !important;
    border-color: #007bff;
  }

  .cv-chip-link.primary:hover {
    background: #0056b3;
  }

  /\* Navegación por pestañas interactivas \*/
  .cv-tabs {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    border-bottom: 2px solid #e1e4e8;
    padding-bottom: 12px;
    margin-bottom: 24px;
  }

  .cv-tab-btn {
    background: #f4f6f8;
    border: 1px solid #d8dee4;
    color: #444;
    padding: 8px 18px;
    border-radius: 6px;
    font-size: 0.92rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s ease;
  }

  .cv-tab-btn:hover {
    background: #e9ecef;
  }

  .cv-tab-btn.active {
    background: #007bff;
    color: #ffffff;
    border-color: #007bff;
  }

  .cv-panel {
    display: none;
    animation: fadeIn 0.25s ease;
  }

  .cv-panel.active {
    display: block;
  }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(4px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /\* Filtros dentro de experiencia \*/
  .cv-filters {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
    margin-bottom: 20px;
  }

  .cv-filters span {
    font-size: 0.85rem;
    font-weight: 600;
    color: #666;
    margin-right: 4px;
  }

  .cv-filter-pill {
    background: #ffffff;
    border: 1px solid #cfd6de;
    color: #444;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 0.82rem;
    cursor: pointer;
    transition: all 0.15s ease;
  }

  .cv-filter-pill.active,
  .cv-filter-pill:hover {
    background: #222;
    color: #fff;
    border-color: #222;
  }

  /\* Línea de tiempo interactiva \*/
  .cv-timeline {
    position: relative;
    padding-left: 24px;
    border-left: 2px solid #d0d7de;
  }

  .cv-job-card {
    position: relative;
    background: #ffffff;
    border: 1px solid #e1e4e8;
    border-radius: 10px;
    padding: 20px 22px;
    margin-bottom: 18px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.03);
    transition: transform 0.15s ease, box-shadow 0.15s ease;
  }

  .cv-job-card:hover {
    box-shadow: 0 6px 16px rgba(0, 0, 0, 0.06);
  }

  .cv-job-card::before {
    content: "";
    position: absolute;
    left: -31px;
    top: 24px;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: #007bff;
    border: 2px solid #ffffff;
    box-shadow: 0 0 0 2px #007bff;
  }

  .cv-job-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    flex-wrap: wrap;
    gap: 8px;
    cursor: pointer;
  }

  .cv-job-title {
    margin: 0;
    font-size: 1.15rem;
    font-weight: 700;
    color: #111;
  }

  .cv-job-company {
    color: #007bff;
    font-weight: 600;
  }

  .cv-job-period {
    font-size: 0.82rem;
    font-weight: 600;
    color: #555;
    background: #f1f3f5;
    padding: 3px 10px;
    border-radius: 12px;
  }

  .cv-job-body {
    margin-top: 12px;
    font-size: 0.95rem;
    line-height: 1.55;
    color: #444;
  }

  .cv-job-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-top: 12px;
  }

  .cv-tag {
    font-size: 0.76rem;
    background: #f4f6f9;
    color: #495057;
    border: 1px solid #e1e4e8;
    padding: 2px 9px;
    border-radius: 4px;
  }

  /\* Grid de Educación e Idiomas \*/
  .cv-two-col {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
    gap: 20px;
  }

  .cv-info-card {
    background: #ffffff;
    border: 1px solid #e1e4e8;
    border-radius: 10px;
    padding: 22px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.03);
  }

  .cv-info-card h3 {
    margin-top: 0;
    font-size: 1.15rem;
    border-bottom: 1px solid #eee;
    padding-bottom: 10px;
    margin-bottom: 16px;
  }

  .cv-edu-item {
    margin-bottom: 16px;
  }

  .cv-edu-item:last-child {
    margin-bottom: 0;
  }

  .cv-edu-degree {
    font-weight: 700;
    font-size: 0.98rem;
    color: #111;
    margin-bottom: 3px;
  }

  .cv-edu-school {
    font-size: 0.9rem;
    color: #555;
  }

  .cv-lang-row {
    margin-bottom: 14px;
  }

  .cv-lang-label {
    display: flex;
    justify-content: space-between;
    font-size: 0.92rem;
    font-weight: 600;
    margin-bottom: 6px;
  }

  .cv-progress-bg {
    width: 100%;
    height: 8px;
    background: #e9ecef;
    border-radius: 6px;
    overflow: hidden;
  }

  .cv-progress-fill {
    height: 100%;
    background: #007bff;
    border-radius: 6px;
  }

  @media (max-width: 720px) {
    .cv-hero {
      grid-template-columns: 1fr;
      text-align: center;
    }
    .cv-contact-bar {
      justify-content: center;
    }
  }

<div class="cv-container">

&#x20; <!-- BLOQUE SUPERIOR: RETRATO + PRESENTACIÓN + CONTACTO -->

<section class="cv-hero">
    <div class="cv-avatar-wrapper">
      <!-- INSTRUCCIÓN: Guarda tu foto como assets/img/retrato-iker.jpg (o .png) y actualiza la ruta si es necesario -->
      <img src="{{ '/assets/img/retrato-iker.jpg' | relative\_url }}" alt="Retrato de Iker Jáuregui" onerror="this.style.display='none'; this.nextElementSibling.style.display='block';">
      <div class="cv-avatar-placeholder" style="display: none;">
        <strong>Espacio para retrato</strong><br>
        Sube tu foto en:<br>
        <code>assets/img/retrato-iker.jpg</code>
      </div>
    </div>

&#x20;   <div class="cv-bio">
      <h2>Iker Jáuregui</h2>
      <p>
        Editor y periodista con experiencia en medios impresos y digitales, especializado en datos, investigación y contenidos culturales. He coordinado equipos editoriales, desarrollado estrategias digitales y trabajado con grandes volúmenes de información, combinando rigor periodístico con sensibilidad narrativa.
      </p>

      <div class="cv-contact-bar">
        <a href="https://muckrack.com/iker-jauregui" target="\_blank" rel="noopener noreferrer" class="cv-chip-link primary">
          Muck Rack;
        </a>
        <a href="mailto:ikerjauregui98@gmail.com" class="cv-chip-link">
          ikerjauregui98@gmail.com
        </a>
        <a href="https://wa.me/525552136979" target="\_blank" rel="noopener noreferrer" class="cv-chip-link">
          WA: (+52) 55 5213 6979
        </a>

&#x20;     </div>
    </div>

</section>

&#x20; <!-- PESTAÑAS INTERACTIVAS -->

<div class="cv-tabs" role="tablist">
    <button class="cv-tab-btn active" data-tab="experiencia" role="tab">Experiencia Laboral</button>
    <button class="cv-tab-btn" data-tab="educacion" role="tab">Educación e Idiomas</button>
    <button class="cv-tab-btn" data-tab="perfil" role="tab">Enfoque y Competencias</button>
  </div>

&#x20; <!-- PANEL 1: EXPERIENCIA LABORAL CON FILTRO INTERACTIVO -->

<div id="panel-experiencia" class="cv-panel active">
    <div class="cv-filters">
      <span>Filtrar por área:</span>
      <button class="cv-filter-pill active" data-filter="all">Todas (4)</button>
      <button class="cv-filter-pill" data-filter="datos">Periodismo de Datos e Investigación</button>
      <button class="cv-filter-pill" data-filter="edicion">Edición y Coordinación</button>
      <button class="cv-filter-pill" data-filter="digital">Estrategia Digital y SEO</button>
    </div>

&#x20;   <div class="cv-timeline">
      <!-- El Confidencial -->
      <article class="cv-job-card" data-category="datos">
        <div class="cv-job-header">
          <div>
            <h3 class="cv-job-title">Redactor \&mdash; <span class="cv-job-company">El Confidencial (Unidad de Datos)</span></h3>
          </div>
          <span class="cv-job-period">2026 \&ndash; Actualidad</span>
        </div>
        <div class="cv-job-body">
          El trabajo combina la búsqueda y tratamiento de información, análisis de bases de datos, detección de enfoques noticiosos y redacción de noticias, reportajes y contenidos de investigación, en colaboración con distintas áreas de la redacción.
        </div>
        <div class="cv-job-tags">
          <span class="cv-tag">Análisis de microdatos</span>
          <span class="cv-tag">Visualización interactiva</span>
          <span class="cv-tag">Reportajes de investigación</span>
        </div>
      </article>

      <!-- Travesías -->
      <article class="cv-job-card" data-category="edicion digital">
        <div class="cv-job-header">
          <div>
            <h3 class="cv-job-title">Coordinador editorial \&mdash; <span class="cv-job-company">Travesías</span></h3>
          </div>
          <span class="cv-job-period">2022 \&ndash; Actualidad</span>
        </div>
        <div class="cv-job-body">
          Responsable de la edición impresa mensual de una de las revistas de viajes más importantes de México, estableciendo el calendario editorial, coordinando el equipo editorial, produciendo y editando historias destacadas. Supervisión de la versión digital de la revista, desarrollando contenido para web y redes sociales.
        </div>
        <div class="cv-job-tags">
          <span class="cv-tag">Coordinación de equipos</span>
          <span class="cv-tag">Edición impresa y digital</span>
          <span class="cv-tag">Periodismo cultural y narrativo</span>
        </div>
      </article>

      <!-- El Financiero -->
      <article class="cv-job-card" data-category="digital">
        <div class="cv-job-header">
          <div>
            <h3 class="cv-job-title">Community Manager y redactor web \&mdash; <span class="cv-job-company">El Financiero</span></h3>
          </div>
          <span class="cv-job-period">2022</span>
        </div>
        <div class="cv-job-body">
          Gestión de redes sociales para uno de los principales periódicos financieros en México. Programación y producción de contenidos a través de su ecosistema digital, monitorización de tendencias y creación de contenido optimizado para SEO en el sitio web.
        </div>
        <div class="cv-job-tags">
          <span class="cv-tag">SEO editorial</span>
          <span class="cv-tag">Distribución en redes</span>
          <span class="cv-tag">Actualidad económica</span>
        </div>
      </article>

      <!-- Quinto Elemento Lab -->
      <article class="cv-job-card" data-category="datos">
        <div class="cv-job-header">
          <div>
            <h3 class="cv-job-title">Asistente de investigación \&mdash; <span class="cv-job-company">Quinto Elemento Lab</span></h3>
          </div>
          <span class="cv-job-period">2021 \&ndash; 2022</span>
        </div>
        <div class="cv-job-body">
          Asistente del equipo de periodismo de investigación de Quinto Elemento, participando en investigaciones destacadas mediante la recuperación, limpieza y organización de información proveniente de grandes bases de datos.
        </div>
        <div class="cv-job-tags">
          <span class="cv-tag">Periodismo de investigación</span>
          <span class="cv-tag">Minería y limpieza de datos</span>
          <span class="cv-tag">Transparencia</span>
        </div>
      </article>
    </div>

</div>

&#x20; <!-- PANEL 2: EDUCACIÓN E IDIOMAS -->

<div id="panel-educacion" class="cv-panel">
    <div class="cv-two-col">
      <div class="cv-info-card">
        <h3>Formación Académica</h3>
        <div class="cv-edu-item">
          <div class="cv-edu-degree">Máster en Periodismo de Investigación, Nuevas Narrativas, Datos, Factchecking, Transparencia e Inteligencia Artificial</div>
          <div class="cv-edu-school">Universidad Rey Juan Carlos y El Confidencial</div>
        </div>
        <div class="cv-edu-item">
          <div class="cv-edu-degree">Grado en Comunicación con especialización en Periodismo</div>
          <div class="cv-edu-school">Universidad Iberoamericana Ciudad de México</div>
        </div>
      </div>

&#x20;     <div class="cv-info-card">
        <h3>Idiomas</h3>
        <div class="cv-lang-row">
          <div class="cv-lang-label">
            <span>Español</span>
            <span>Nativo</span>
          </div>
          <div class="cv-progress-bg">
            <div class="cv-progress-fill" style="width: 100%;"></div>
          </div>
        </div>

        <div class="cv-lang-row">
          <div class="cv-lang-label">
            <span>Inglés</span>
            <span>Avanzado \&bull; Cambridge / IELTS (C2)</span>
          </div>
          <div class="cv-progress-bg">
            <div class="cv-progress-fill" style="width: 95%;"></div>
          </div>
        </div>
      </div>
    </div>

</div>

&#x20; <!-- PANEL 3: ENFOQUE Y COMPETENCIAS -->

<div id="panel-perfil" class="cv-panel">
    <div class="cv-two-col">
      <div class="cv-info-card">
        <h3>Periodismo de Datos e IA</h3>
        <p style="font-size: 0.94rem; line-height: 1.55; color: #444; margin-bottom: 0;">
          Tratamiento y cruce de microdatos públicos (encuestas oficiales, registros administrativos, resultados electorales), verificación de hechos (fact-checking), auditoría de modelos de inteligencia artificial y narrativa visual interactiva (Datawrapper, Flourish).
        </p>
      </div>
      <div class="cv-info-card">
        <h3>Edición y Narrativa</h3>
        <p style="font-size: 0.94rem; line-height: 1.55; color: #444; margin-bottom: 0;">
          Planificación de calendarios editoriales, edición de reportajes de largo aliento, coordinación entre redacción, diseño y visualización, y adaptación multiplataforma entre formato impreso y digital.
        </p>
      </div>
    </div>
  </div>

<div style="margin-top: 32px; display: flex; justify-content: space-between; flex-wrap: wrap; gap: 12px; border-top: 1px solid #e1e4e8; padding-top: 18px;">
    <a href="{{ '/' | relative\_url }}" style="font-weight: 600; text-decoration: none;">\&larr; Volver al portfolio de investigaciones</a>
    <a href="https://muckrack.com/iker-jauregui" target="\_blank" rel="noopener noreferrer" style="font-weight: 600; text-decoration: none;">Ver archivo completo en Muck Rack \&rarr;</a>
  </div>

</div>

<script>
  document.addEventListener("DOMContentLoaded", function () {
    // Control de pestañas
    const tabButtons = document.querySelectorAll(".cv-tab-btn");
    const panels = document.querySelectorAll(".cv-panel");

    tabButtons.forEach((btn) => {
      btn.addEventListener("click", () => {
        const target = btn.getAttribute("data-tab");

        tabButtons.forEach((b) => b.classList.remove("active"));
        panels.forEach((p) => p.classList.remove("active"));

        btn.classList.add("active");
        document.getElementById("panel-" + target).classList.add("active");
      });
    });

    // Control de filtros de experiencia
    const filterPills = document.querySelectorAll(".cv-filter-pill");
    const jobCards = document.querySelectorAll(".cv-job-card");

    filterPills.forEach((pill) => {
      pill.addEventListener("click", () => {
        const category = pill.getAttribute("data-filter");

        filterPills.forEach((p) => p.classList.remove("active"));
        pill.classList.add("active");

        jobCards.forEach((card) => {
          const cardCats = card.getAttribute("data-category").split(" ");
          if (category === "all" || cardCats.includes(category)) {
            card.style.display = "block";
          } else {
            card.style.display = "none";
          }
        });
      });
    });
  });

