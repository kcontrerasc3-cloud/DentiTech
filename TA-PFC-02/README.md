# DentiTech — TA-PFC-02 (Entrega 2)

**Proyecto:** Sistema de Gestión para Clínica Odontológica Medicus (Cooperativa Jet, Quevedo, Los Ríos)  
**Asignatura:** Ingeniería de Requerimientos (ISR-401) — 4.° Nivel, Paralelo A  
**Docente:** Gleiston Cicerón Guerrero Ulloa, PhD  
**Institución:** Universidad Técnica Estatal de Quevedo (UTEQ) — Facultad de Ciencias de la Computación  
**Cierre de entrega:** 26 de diciembre de 2026, 23:59  
**Repositorio:** https://github.com/kcontrerasc3-cloud/DentiTech

## Integrantes del equipo
- Contreras Chávez Kevin Germán
- Fuertes Calvo Landy Lorena
- Morán Pilaguano Frixon Fernando

## Contenido de la entrega
Esta entrega (TA-PFC-02) documenta el análisis, priorización y modelado de requisitos para DentiTech bajo ISO/IEC/IEEE 29148:2018, MoSCoW y UML: registro de correcciones de la Entrega 1 (C-01 a C-08), registro de primer contacto por intermediario (DOC-E1, sin reunión confirmada) y de 12 entrevistas codificadas (MED-ODO-01 a MED-ODO-03 y EXT-PAC-01 a EXT-PAC-09), 18 requisitos funcionales candidatos (RF-01 a RF-18) y 3 requisitos no funcionales clave (RNF-01 a RNF-03), análisis de conflictos, dependencias y completitud, priorización MoSCoW de los 21 requisitos (propuesta pendiente de validación con Medicus) y exclusión EXC-01, 6 casos de uso UML (CU-01 a CU-06) y diagrama general, matriz de trazabilidad y manifiesto de evidencias con SHA-256, y declaración de uso de inteligencia artificial.

## Estructura de la carpeta
```text
TA-PFC-02/
├── evidencias/
│   ├── MANIFIESTO.md        # Inventario sanitizado de evidencias y huellas SHA-256
│   └── TRAZABILIDAD.md      # Trazabilidad entre evidencias, requisitos y casos de uso
├── figuras/
│   ├── casos_uso_general.png     # Diagrama general de casos de uso UML exportado
│   ├── casos_uso_general.drawio  # Fuente editable del diagrama en Draw.io
│   └── README.md                 # Documentación de las figuras de la entrega
├── main.tex                 # Fuente LaTeX del informe técnico
├── main.pdf                 # Informe compilado
├── referencias.bib          # Bibliografía en formato IEEE
└── README.md                # Guía general y de compilación de TA-PFC-02
```

---
## Requisitos para compilar
Distribución LaTeX con pdflatex y bibtex (TeX Live, MiKTeX o MacTeX), o compilación en Overleaf. Paquetes utilizados en main.tex: inputenc, fontenc, babel (español), geometry, graphicx, booktabs, tabularx, longtable, array, float, enumitem, microtype, adjustbox y hyperref.

### Instrucciones de compilación

Desde una terminal ubicada en la carpeta de `main.tex`:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Si compilas en Overleaf, sube main.tex, referencias.bib y las carpetas figuras/ y evidencias/ (según corresponda), y compila con pdfLaTeX.

También se puede ejecutar `tectonic -X compile main.tex` desde esta carpeta. Los originales de las entrevistas se guardan fuera del repositorio.

---
## Declaración de uso de inteligencia artificial
* **Landy Lorena Fuertes Calvo**
Utilicé ChatGPT (OpenAI) como una herramienta de apoyo para la revisión del documento que le proporcioné. Me ayudó a identificar inconsistencias, organizar la información, elaborar el diagrama general de casos de uso y relacionar los requisitos con la matriz de trazabilidad. Con base en estas orientaciones, realicé las incorporaciones y correcciones correspondientes en el repositorio GitHub. Queda pendiente la comprobación final de las evidencias y la compilación del documento.

* **Morán Pilaguano Frixon Fernando**
* **Herramienta y versión:** Google Gemini (modelo Gemini 3 Flash, versión de diciembre de 2026).
* **Finalidad de uso:** Apoyo limitado exclusivamente a la revisión ortográfica y gramatical, así como al diagnóstico de errores de compilación en LaTeX.
* **Forma de verificación:** Cotejo directo línea por línea de `main.tex` y `main.pdf`, compilación local con `pdflatex` / `bibtex` y verificación manual de todos los datos y cálculos.

* **Contreras Chávez Kevin Germán**
* **Herramientas y versiones:** ChatGPT de OpenAI (Codex, GPT-6) y TurboScribe (transcripción automática, versión sin identificar).
* **Finalidad de uso:** Apoyo en la revisión ortográfica y gramatical, organización de evidencias, preparación de formatos de entrevista y actas, cálculo de huellas SHA-256, revisión de trazabilidad y comprobación de la compilación del documento LaTeX.
* **Verificación:** Se recalcularon las huellas sobre los archivos privados y se contrastaron los códigos de las actas con las transcripciones de TurboScribe. La propuesta de prioridades para los tres requisitos no funcionales, la integración en LaTeX y la preparación de los commits se realizaron con asistencia de Codex. Kevin Contreras confirmó que cotejó las cuatro transcripciones con los audios, verificó las fotografías y los consentimientos por participante y guardó las evidencias en el espacio institucional privado.
