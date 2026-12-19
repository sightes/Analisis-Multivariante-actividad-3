# Tasks

## 1. Crear estructura y mover archivos

- [x] 1.1 Crear las carpetas `references/`, `develop/` y `requirements/` en la raíz y verificar con `ls` que las tres existen
- [x] 1.2 Mover con `git mv` los 2 PDFs a `references/`, los 3 archivos de desarrollo (2 notebooks + Excel) a `develop/` y el plan + consigna a `requirements/`; verificar con `git status` que hay 7 renames y 0 archivos nuevos/eliminados en la raíz
- [x] 1.3 Verificar con `ls` en cada carpeta que contiene exactamente los archivos esperados según specs/repo-organization/spec.md

## 2. Actualizar referencias

- [x] 2.1 Buscar con `grep` todos los nombres de archivo en los documentos de texto (`.md`) y corregir en `requirements/PLAN_taller_estudiantes.md` las rutas de la tabla de recursos a sus nuevas ubicaciones; verificar que el grep ya no arroja rutas de raíz obsoletas
- [x] 2.2 Confirmar que los cuadernos `.ipynb` no fueron modificados (`git status` sin cambios en `.ipynb`) y que siguen referenciando el Excel por nombre de archivo

## 3. Verificación final

- [x] 3.1 Verificar que la raíz queda sin archivos sueltos del proyecto (solo directorios `.git`, `openspec/`, `references/`, `develop/`, `requirements/`) con `ls`
- [x] 3.2 Ejecutar `openspec validate "reorganizar-archivos-en-carpetas" --strict` y confirmar que pasa sin errores ni advertencias

## Workflow follow-up

- Commitear la reorganización con un mensaje que describa la nueva estructura.
- Archivar el cambio tras la revisión del proyecto.
