# Spec Delta

## Purpose

Define la organización del repositorio del taller de Análisis Multivariante: qué carpetas existen, en cuál vive cada archivo del proyecto y que las referencias entre documentos sigan siendo válidas después de la reorganización.

## ADDED Requirements

### Requirement: Carpetas de organización
El repositorio SHALL contener las carpetas de primer nivel `references/`, `develop/` y `requirements/`, y ningún archivo de material del proyecto SHALL permanecer suelto en la raíz después de la reorganización.

#### Scenario: Estructura presente tras la reorganización
- **WHEN** se lista la raíz del repositorio después de aplicar el cambio
- **THEN** existen las carpetas `references/`, `develop/` y `requirements/` y los 7 archivos del proyecto están dentro de ellas

### Requirement: Ubicación de cada archivo
Cada archivo del proyecto SHALL residir en la carpeta que corresponde a su naturaleza: material de apoyo en `references/`, cuadernos y datos en `develop/`, y documentos de plan y consigna en `requirements/`.

#### Scenario: Material de apoyo en references
- **WHEN** se inspecciona `references/`
- **THEN** contiene `Analisis_de_Componentes_Principales_ACP_y_Biplot.pdf` y `People & Capacity - Chile.pdf`

#### Scenario: Desarrollo y datos en develop
- **WHEN** se inspecciona `develop/`
- **THEN** contiene `ACP_Biplots_Alzheimer_Colab.ipynb`, `Taller_estudiantes_Colab.ipynb` y `BASE_FINAL_alzheimer_2015_2024_PREPARADA.xlsx`

#### Scenario: Requisitos en requirements
- **WHEN** se inspecciona `requirements/`
- **THEN** contiene `PLAN_taller_estudiantes.md` y `Taller_estudiantes.docx`

### Requirement: Referencias entre documentos válidas
Las referencias a archivos que aparezcan en los documentos de texto del proyecto (por ejemplo, la tabla de recursos de `PLAN_taller_estudiantes.md`) SHALL apuntar a la ubicación correcta tras la reorganización.

#### Scenario: Tabla de recursos del plan actualizada
- **WHEN** se lee `requirements/PLAN_taller_estudiantes.md` después del cambio
- **THEN** las rutas de los archivos listados en su tabla de recursos corresponden a sus nuevas ubicaciones (`references/`, `develop/`)

### Requirement: Cuadernos compatibles con Colab
Los cuadernos `.ipynb` SHALL conservar su comportamiento en Colab, donde los archivos de datos se suben por nombre a la carpeta de trabajo.

#### Scenario: Rutas de datos sin cambios
- **WHEN** se comparan los cuadernos antes y después de la reorganización
- **THEN** sus celdas de código no cambian y siguen referenciando el Excel por nombre de archivo
