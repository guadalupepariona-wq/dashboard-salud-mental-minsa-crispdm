# 📊 Dashboard Interactivo de Salud Mental – MINSA Perú (2023–2025)

Proyecto Integrador desarrollado en **Tecsup** bajo la metodología **CRISP-DM**, orientado al análisis descriptivo, monitoreo territorial y evaluación de factores sociodemográficos de vulnerabilidad en las atenciones de salud mental del Ministerio de Salud del Perú (periodo **2023–2025**).

---

## 🎯 Objetivos del Proyecto
* **Objetivo General:** Implementar una solución de Inteligencia de Negocios en Power BI Service para monitorear la evolución, cobertura y brechas de atención en salud mental en las 25 regiones del Perú (2023–2025).
* **Objetivos Específicos:**
  1. Estandarizar y depurar la base nacional del MINSA (57,310 registros agregados) mediante pipelines ETL reproducibles en Python (Google Colab).
  2. Modelar indicadores clave (DAX) de demanda, concentración de atenciones por paciente, cobertura de Centros de Salud Mental Comunitarios (CSMC) y brecha rural.
  3. Desplegar el tablero ejecutivo en la nube (Power BI Service) con gobernanza de datos (Row-Level Security) y vista adaptada a dispositivos móviles.

---

## 🏗️ Arquitectura y Estructura del Repositorio (CRISP-DM)

```text
dashboard-salud-mental-minsa-crispdm/
├── 01_data/                  # Dataset limpio y validado (2023–2025) listo para Power BI
├── 02_notebooks_etl/         # Notebook de Google Colab con limpieza, auditoría y validación ETL
├── 03_powerbi_dashboard/     # Archivo fuente (.pbix) y enlace de despliegue en Power BI Service
Disponible para descarga directa en la carpeta 03_powerbi_dashboard (SALUD MENTAL_PBcon movil.pbix).
└── 04_documentacion/         # Informe técnico final (Word/PDF), diccionario de datos y costos
