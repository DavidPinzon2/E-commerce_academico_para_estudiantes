# E-commerce Académico para Estudiantes (Educommerce)
**Proyecto de Grado - Universidad Nacional Abierta y a Distancia (UNAD)**  
**Escuela de Ciencias Básicas, Tecnología e Ingeniería (ECBTI)**  
**Programa de Ingeniería de Sistemas**

---

## 📌 Información General
* **Curso:** Proyecto de Grado (Código: 202016907)
* **Fase:** Fase 5 - Sustentación del Proyecto
* **Nivel de Maduración Tecnológica:** TRL 5 (Prototipo funcional validado en entorno simulado)
* **Tutor:** Cesar Felipe Henao Villa

---

## 👥 Integrantes del Proyecto
* **Luis David Pinzón Roa**
* **Sebastián Hernández Buitrago**
* **María Camila Reales Forero**

---

## 🔗 Enlaces y Entregables Principales
* **Repositorio Oficial:** [E-commerce_academico_para_estudiantes](https://github.com/DavidPinzon2/E-commerce_academico_para_estudiantes)
* **Diseño UI/UX en Figma:** [Ver Diseño en Figma - Educommerce](https://www.figma.com/design/a76Cb9NsdeKE6F6ZXoKn44/Educommerce?node-id=0-1&t=SSuDEN3VJvIrGbhR-1)
* **Prototipo Interactivo en Figma:** [Ejecutar Prototipo Funcional](https://www.figma.com/proto/a76Cb9NsdeKE6F6ZXoKn44/Educommerce?node-id=4-935&p=f&t=rkH8JJOTD1G7isrx-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=4%3A935)
* **Video de Sustentación (TRL 5):** [Ver Video en SharePoint UNAD](https://unadvirtualedu-my.sharepoint.com/:v:/g/personal/mcrealesf_unadvirtual_edu_co/IQCZeuFiMYQpQ69wvBXna060Aah_QVBvnGVyzeFfhoulp-E?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=HNVkui)
* * **Artículo Científico (IEEE):** [Plantilla Articulo IEEE Proyecto de Grado.doc]([PEGA_AQUI_LA_URL_COPIADA_DESDE_EL_NAVEGADOR](https://github.com/DavidPinzon2/E-commerce_academico_para_estudiantes/blob/main/docs/Plantilla%20Articulo%20IEEE%20%20Proyecto%20de%20Grado.doc))

---

## 🔄 Metodología Ágil (Scrum) y Cumplimiento Normativo
El desarrollo del prototipo se estructuró bajo el marco **Scrum** en tres Sprints de dos semanas, alineado con criterios de calidad **ISO/IEC 25010:2023**, controles de seguridad **OWASP Top 10** y normativa colombiana (**Ley 1581 de 2012**, **Ley 527 de 1999** y **Ley 1273 de 2009**):
* **Sprint 1 (Arquitectura Base y Autenticación):** Estructura del repositorio en GitHub, entorno web y módulo de registro, inicio de sesión y gestión de roles (`HU-01`).
* **Sprint 2 (Gestión de Recursos y Catálogo Interactivo):** Interfaz principal, formulario de publicación de materiales académicos y motor de búsqueda con filtros (`HU-02`, `HU-03`).
* **Sprint 3 (Pasarela Conceptual, Reputación y Validación Integral):** Carrito de compras con pasarela de pago simulada, sistema de calificaciones y reseñas (1 a 5 estrellas), y panel de administración (`HU-04`, `HU-05`, `HU-06`).

📄 *Documentación ágil en el repositorio:* [`docs/Desarrollo de la Metodología Ágil (Scrum).docx`](docs/Desarrollo%20de%20la%20Metodolog%C3%ADa%20%C3%81gil%20(Scrum).docx)

---

## 📁 Estructura del Repositorio
```text
├── database/            # Scripts DDL/DML, modelos relacionales (3FN) y migraciones de BD
├── src/                 # Código fuente del backend y lógica de negocio (TRL 5)
├── docs/                # Metodología Scrum, Product Backlog, UML y Plantilla Articulo IEEE Proyecto de Grado
├── .gitignore           # Exclusiones de Git para entorno de Python
├── LICENSE              # Licencia MIT
└── README.md            # Documentación general del proyecto
