
# DentiTech — Sistema de Gestión Integral para Clínica Odontológica
## Entregas del repositorio

- **Entrega 1 (`PFC/E1/`):** Plan de elicitación, contexto, partes interesadas e instrumentos base.
- **Entrega 2 (`TA-PFC-02/`):** Elicitación con evidencias (SHA-256), requisitos, MoSCoW, casos de uso UML y trazabilidad — ver [`TA-PFC-02/README.md`](TA-PFC-02/README.md).

Proyecto Fin de Curso (PFC) desarrollado para la asignatura **Ingeniería de Requerimientos (ISR-401)**, 4.° nivel, Paralelo A, de la **Universidad Técnica Estatal de Quevedo (UTEQ)**, correspondiente al período académico SPA 2026-2027.

- **Organización cliente:** Clínica Odontológica Medicus (sector Cooperativa Jet, Quevedo, Los Ríos, Ecuador).
- **Docente:** Gleiston Cicerón Guerrero Ulloa, PhD.
- **Repositorio oficial:** https://github.com/kcontrerasc3-cloud/DentiTech

## Integrantes del Equipo

| N.° | Apellidos y Nombres | Rol en el PFC (Entrega 1) |
| :--- | :--- | :--- |
| 1 | Alcívar Vélez Anderson Adonis | Analista de Negocio y Partes Interesadas |
| 2 | Contreras Chávez Kevin Germán | Integrador LaTeX, Arquitectura del Repositorio y Gestión del Proyecto |
| 3 | Fuertes Calvo Landy Lorena | Arquitecta de Contexto y Modelado Visual |
| 4 | Morán Pilaguano Frixon Fernando | Especialista en Elicitación, Instrumentos y Ética de Datos |

## Índice de Carpetas

```text
DentiTech/
├── README.md                        # Documentación general
└── PFC/
    └── E1/                          # Entrega 1
        ├── main.tex                 # Documento principal LaTeX
        ├── main.pdf                 # Informe técnico compilado
        ├── DentiTech.zip            # Archivo histórico; no usar para compilar
        ├── referencias.bib          # Bibliografía en formato IEEE
        ├── figuras/                 # Diagramas exportados en PNG
        ├── modelos/                 # Diagramas editables Draw.io
        ├── instrumentos/            # Instrumentos de elicitación en PDF
        ├── evidencias/              # Manifiesto y registro de evidencias
        └── aportes/                 # Aportes individuales del equipo
```

## Contenido de la Entrega 1

El informe incluye:

1. Caracterización de la Clínica Odontológica Medicus, visión y alcance.
2. Identificación y análisis de partes interesadas.
3. Matriz poder-interés y diagrama de contexto.
4. Plan de elicitación de requisitos.
5. Instrumentos de entrevista, cuestionario y observación.
6. Consideraciones éticas y protección de datos personales.
7. Gestión del proyecto, cronograma, comunicación y riesgos.
8. Declaración de uso de inteligencia artificial.

Se consideran ocho actores en el modelo de contexto. Los roles de Asistente dental y Responsable de contabilidad son propuestas complementarias pendientes de validación con Medicus.

## Documentos de la Entrega 1

- **Informe PDF:** `PFC/E1/main.pdf`
- **Archivo principal:** `PFC/E1/main.tex`
- **Bibliografía:** `PFC/E1/referencias.bib`
- **Aportes individuales:** `PFC/E1/aportes/`
- **Figuras:** `PFC/E1/figuras/`
- **Evidencias:** `PFC/E1/evidencias/MANIFIESTO.md`

El archivo `DentiTech.zip` corresponde a una versión
anterior y no debe utilizarse para compilar.

## Compilación local desde el repositorio

Se requiere Git y una instalación de LaTeX,
como TeX Live o MiKTeX.

Clonar el repositorio:

```bash
git clone https://github.com/kcontrerasc3-cloud/DentiTech.git
cd DentiTech/PFC/E1
```

Ejecutar los siguientes comandos:

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

El resultado esperado es el archivo main.pdf.

## Compilación en Overleaf

1. Descargar el repositorio actualizado mediante Code > Download ZIP.
2. Descomprimir e ingresar a PFC/E1.
3. Comprimir main.tex, referencias.bib y las carpetas
   aportes/ y figuras/.
4. Subir el nuevo ZIP a Overleaf.
5. Seleccionar main.tex como documento principal.
6. Utilizar pdfLaTeX como compilador.
7. Compilar y revisar los mensajes de error.

El documento principal incorpora el aporte de partes
interesadas y contexto mediante el comando `\input`.
Debe conservarse la estructura de carpetas del repositorio.

## Evidencias y Validación

El archivo `evidencias/MANIFIESTO.md` registra los documentos disponibles y las evidencias de campo pendientes de documentación.

Los datos operativos y las propuestas de roles que aún no hayan sido confirmados deberán validarse con la Clínica Odontológica Medicus.

Por protección de datos personales, no deben publicarse historias clínicas, identificadores de pacientes, consentimientos firmados ni otros documentos sensibles.

## Estado del Proyecto

**Entrega 1:** En proceso de corrección según la
retroalimentación de mi docente.

**Correcciones realizadas:**

- Actualización de las ocho perspectivas del contexto.
- Revisión de partes interesadas.
- Actualización de la matriz poder-interés.
- Actualización del diagrama de contexto.
- Integración del aporte individual en main.tex.
- Corrección de la referencia LaTeX.
- Actualización de las instrucciones de compilación.

**Pendiente:** Verificar la compilación, actualizar el PDF
y completar las evidencias y validaciones.
