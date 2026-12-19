# Proposal

## Why

Los 7 archivos del proyecto (notebooks, PDFs, datos, plan y consigna) están sueltos en la raíz del repositorio, lo que dificulta encontrar materiales y mezcla material de apoyo, requisitos y desarrollo. Se necesita una estructura de carpetas clara y estable (`references/`, `develop/`, `requirements/`) que perdure para futuras entregas.

## What Changes

- Crear las carpetas `references/`, `develop/` y `requirements/` en la raíz del repositorio.
- Mover `Analisis_de_Componentes_Principales_ACP_y_Biplot.pdf` y `People & Capacity - Chile.pdf` a `references/`.
- Mover `PLAN_taller_estudiantes.md` y `Taller_estudiantes.docx` a `requirements/`.
- Mover `ACP_Biplots_Alzheimer_Colab.ipynb`, `Taller_estudiantes_Colab.ipynb` y `BASE_FINAL_alzheimer_2015_2024_PREPARADA.xlsx` a `develop/`.
- Actualizar las referencias a rutas/archivos en `PLAN_taller_estudiantes.md` para que apunten a las nuevas ubicaciones.
- Los notebooks quedan intactos: las rutas de datos en los cuadernos son para subida en Colab (nombre de archivo, no ruta local), por lo que no requieren cambios.

## Capabilities

### New Capabilities

- `repo-organization`: Estructura de carpetas del repositorio y ubicación de cada archivo del proyecto (`references/`, `develop/`, `requirements/`), incluida la validez de las referencias entre documentos.

### Modified Capabilities

<!-- Ninguna: no existen specs previos en el proyecto. -->

## Impact

- Archivos movidos en la raíz del repositorio (7 archivos; los directorios `.git` y `openspec/` no se tocan).
- Contenido de [PLAN_taller_estudiantes.md](../../PLAN_taller_estudiantes.md): referencias a archivos en su tabla de recursos y en notas de riesgo.
- Sin cambios de código ni dependencias; los notebooks conservan sus rutas de datos para Colab.
