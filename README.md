# ¡Hola! Soy Lautaro Saez :wave:

### **Tech Lead & R&D Engineer @ Pilot X | Full-Stack & DevOps | Ingeniero Electrónico**

📍 Río Negro, Argentina  
✉️ [lautaro.saez@pilot-solutions.ai](mailto:lautaro.saez@pilot-solutions.ai) · 🔗 [LinkedIn](https://linkedin.com/in/lautaroasaez/)

<br />

<p align="center">
  <img src="./banner.png" style="border-radius: 1rem; width: 100%;" alt="Full-Stack, Cloud & AI Architecture"/>
</p>

<br />

## Sobre Mí

### ¿Quién soy?

Soy **Ingeniero Electrónico** (graduado en la Universidad Nacional del Comahue) y actualmente me desempeño como **Tech Lead en Pilot X**. Cuento con más de 5 años de experiencia con un fuerte foco en **Investigación y Desarrollo (I+D)**, diseñando e implementando desde cero soluciones full-stack, sistemas con IA, tooling interno y arquitecturas cloud/on-prem escalables.

Gran parte de mi recorrido profesional consiste en **explorar nuevas tecnologías, diseñar pruebas de concepto (PoCs) y transformarlas en arquitecturas y productos productivos**: desde la investigación de plataformas de agentes de IA, runners de ML y SDKs declarativos, hasta la modernización de infraestructuras distribuidas. Combino el desarrollo técnico *hands-on* con el liderazgo de equipos: defino arquitecturas de software, tomo decisiones técnicas, mentoreo desarrolladores y conecto la innovación técnica con los objetivos del negocio sobre **TypeScript (Node.js, NestJS, React), Python (FastAPI, ML/AI) y plataformas containerizadas (Docker, Kubernetes)**.

### ¿Qué me interesa?

Además de la tecnología, el I+D, la automatización y el ecosistema Linux, desde muy chico me apasiona el gaming. También disfruto entrenar para despejar la mente del día a día, y durante toda mi jornada me acompaña la música, la cual voy variando según la tarea en la que esté concentrado.

---

## Experiencia Profesional

### **Pilot X** — *Tech Lead & I+D*
*Octubre 2024 – Actualidad*

- **Liderazgo técnico e I+D:** investigación, diseño de arquitectura de código, prototipado de nuevas soluciones tecnológicas, toma de decisiones técnicas y mentoría del equipo.
- **I+D en Plataformas & MLOps:** concepción y desarrollo de **Launchpad** y **Launchpad SDK** (herramientas declarativas en Python para compilación de grafos de infraestructura on-prem), runners de modelos ML runtime-agnósticos e integración con **MLflow** (registro, versionado y serving).
- **I+D en IA Aplicada:** investigación e integración de agentes autónomos, flujos multi-agente y arquitecturas RAG con **LangChain, LangGraph y Azure OpenAI**.
- Diseño e implementación de arquitecturas cloud e híbridas (cloud + on-prem) sobre **Azure, Docker y Kubernetes**, e infraestructura como código con **Terraform**.
- Definición de stacks, estándares de ingeniería y flujos de trabajo guiados por especificaciones (**OpenSpec**).
- Desarrollo de servicios backend con **NestJS** y **FastAPI**, integrando bases de datos relacionales (**PostgreSQL**) y NoSQL (**MongoDB**).
- Participación activa en preventa técnica, validación de factibilidad (PoCs), estimaciones y onboarding.

### Trayectoria Previa

- **Twin Dimension** — *Backend & R&D Engineer* *(Nov 2023 – Feb 2026)*  
  Fuerte rol en **I+D de arquitectura e infraestructura**: investigación, validación y migración de servicios legacy hacia microservicios (**Node.js, MoleculerJS, MongoDB**); investigación e implementación desde cero del stack de observabilidad (**Loki, Prometheus y Grafana**); y diseño de la evolución del despliegue desde PM2 hacia **Kubernetes** con **Helm, Kustomize y ArgoCD** (GitOps).
- **ICARO** — *Profesor Full-Stack* *(Nov 2022 – Mar 2024)*  
  Creación de material didáctico, dictado de clases y mentoría en proyectos prácticos de desarrollo web (Git, HTML, CSS, JavaScript, Express, MySQL y React).
- **Doppler Solutions** — *Software Engineer* *(Mar 2022 – Oct 2023)*  
  Desarrollo de aplicaciones web con TypeScript, React, NestJS, Python y Docker; automatización con Bash/Python e I+D aplicando modelos de Deep Learning para optimizar pipelines (reduciendo tiempos de procesamiento de 10 a 1 minuto).
- **Municipalidad de General Roca** — *Software Developer* *(Oct 2021 – Mar 2022)*  
  Desarrollo y containerización de aplicaciones web internas con Node.js, React, TypeScript, MySQL y Docker.
- **Freelance** — *Software Developer* *(Ene 2021 – Oct 2021)*  
  Automatización y procesamiento de datos con Python y desarrollo de aplicaciones de escritorio con ElectronJS, React y SQLite.

---

## Proyectos Destacados

> *Nota: Proyectos corporativos e iniciativas de I+D desarrollados en entornos privados.*

### **Launchpad & Launchpad SDK – Pilot X** *(I+D · Plataforma Industrial & MLOps)*
Iniciativa central de **I+D** de Pilot X: plataforma híbrida (cloud + on-prem) sobre la que se construyen soluciones industriales que conectan datos operativos en tiempo real (PI System / PI Web API) con modelos de Machine Learning. Combina un *control plane* en la nube (frontend, API y agente de IA) con un stack on-prem y un SDK declarativo propio en Python.
- **Rol:** Tech Lead & R&D Lead — investigación, concepción de la arquitectura cloud + on-prem, diseño del SDK y liderazgo del equipo.
- **Implementación clave:**
  - Desarrollo de servicios cloud en **NestJS** (API) y **FastAPI + LangGraph** (agente de IA), junto con interfaz en **React 19**.
  - Investigación y diseño de un runner de modelos ML on-prem runtime-agnóstico (*PyFunc-style*) integrado con **MLflow** para registro, versionado y ejecución de modelos.
  - Diseño y creación de **Launchpad SDK**, un SDK declarativo en Python donde el código del ML Engineer define tanto el pipeline de ejecución como el grafo de infraestructura on-prem (`plan` / `build`), compilando releases listos para desplegar sin configuración manual de infraestructura.
- **Stack:** `TypeScript` `NestJS` `React 19` `Vite` `Python` `FastAPI` `LangGraph` `LangChain` `MLflow` `MongoDB` `Azure Service Bus` `Docker`

### **Florence – Hospital Británico** *(Healthcare & Enterprise AI)*
Asistente y agente de IA diseñado para equipos clínicos y administrativos hospitalarios, equipado con autenticación corporativa federada y una base de conocimiento RAG segmentada por área médica.
- **Rol:** Tech Lead — arquitectura de la solución, decisiones técnicas y mentoría del equipo.
- **Implementación clave:**
  - Diseño de la arquitectura de identidad y autenticación enterprise con **Keycloak (OIDC)** integrada a directorios **LDAP / Active Directory**.
  - Diseño del flujo de ingesta, indexación y *seeding* de la base de conocimiento **RAG** por especialidad clínica.
  - Estandarización del entorno de desarrollo y despliegue containerizado (Frontend + API + IAM).
- **Stack:** `TypeScript` `React 19` `Vite` `NestJS` `Keycloak` `OpenLDAP / AD` `RAG` `Docker Compose`

### **Akiles – Plataforma Multi-tenant** *(Animal Welfare & SaaS)*
Plataforma SaaS multi-tenant para organizaciones de bienestar animal que centraliza la gestión de poblaciones, historiales clínicos y conductuales, intervenciones, donaciones y procesos de adopción.
- **Rol:** Tech Lead — arquitectura de software, modelado de datos, code reviews y mentoría.
- **Implementación clave:**
  - Modelado del dominio multi-tenant y diseño de esquemas relacionales con **Prisma ORM** y **PostgreSQL**.
  - Diseño y aprovisionamiento de infraestructura cloud en **Azure** mediante **Terraform** (PostgreSQL, Azure Blob Storage y servicios asociados).
  - Integración de autenticación con **Auth0** y configuración de entornos locales completos con Docker Compose (Postgres, Azurite, Mailpit, API y Frontend).
- **Stack:** `TypeScript` `NestJS 11` `Prisma 7` `PostgreSQL` `React 19` `Vite` `MUI` `TanStack` `Zustand` `Auth0` `Azure` `Terraform`

---

## Stack Tecnológico

| Categoría | Tecnologías |
| :--- | :--- |
| **Lenguajes** | TypeScript, JavaScript, Python, Bash, C |
| **Backend** | Node.js, NestJS, FastAPI, Express, MoleculerJS, Prisma, Mongoose |
| **Frontend** | React, Vite, MUI, TanStack (Router / Query), Zustand, Redux |
| **IA & MLOps** | LangChain, LangGraph, Azure OpenAI, RAG, MLflow, Model Registry & Serving |
| **Bases de Datos** | PostgreSQL, MongoDB, MySQL, MariaDB, Redis, SQLite |
| **DevOps & Cloud** | Docker, Kubernetes, Helm, Kustomize, ArgoCD, Terraform, Azure, AWS, GCP |
| **Observabilidad & Auth** | Loki, Prometheus, Grafana, Keycloak (OIDC / LDAP), Auth0 |
| **Herramientas & OS** | Git, GitHub, GitLab, OpenSpec, Linux (Fedora / Arch / Debian), GNOME / Qtile |

---

## Educación

- **Ingeniero Electrónico** — *Universidad Nacional del Comahue (UNCo)*

