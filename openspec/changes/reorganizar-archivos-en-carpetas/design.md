# Design

## Context

El repositorio contiene 7 archivos en la raíz mezclando material teórico (PDFs), requisitos (plan en Markdown, consigna en Word) y desarrollo (2 notebooks Colab + 1 Excel de datos). Los cuadernos cargan el Excel por nombre de archivo (`BASE_FINAL_alzheimer_2015_2024.xlsx` con fallback a `_PREPARADA`), pensados para subida en Colab, no para rutas locales. `PLAN_taller_estudiantes.md` lista los archivos en una tabla de recursos y en una tabla de riesgos (filas 1, 2 y 4 mencionan archivos). No existen specs previos. Ver proposal.md para la motivación.

## Goals / Non-Goals

**Goals:**
- Mover los 7 archivos a `references/`, `develop/` y `requirements/` conservando el historial de Git.
- Mantener válidas las referencias en `PLAN_taller_estudiantes.md`.
- Dejar los cuadernos byte idénticos (compatibilidad Colab intacta).

**Non-Goals:**
- Cambiar celdas de código o rutas de datos dentro de los notebooks.
- Renombrar archivos, eliminar material ni crear archivos nuevos fuera de `openspec/`.
- Modificar `.git`, `openspec/` ni configuración de Git/GitHub.

## Decisions

1. **`git mv` para mover** en lugar de `mv` + `git add`: preserva el historial de renames y hace el diff legible. Alternativa descartada: mover sin Git (pierde trazabilidad).
2. **Actualizar solo referencias en `PLAN_taller_estudiantes.md`**: la tabla de recursos usará rutas relativas a la raíz (`develop/BASE_FINAL_...xlsx`, etc.). Las tablas de riesgos mencionan archivos por nombre en prosa; se actualiza solo donde la mención implicaría una ruta incorrecta, evitando reescrituras innecesarias.
3. **No tocar los notebooks**: en Colab el usuario sube el Excel a la carpeta de trabajo; la ruta local no interviene. Actualizarlos rompería el requisito "sin cambios" sin beneficio. Alternativa descartada: rutas relativas `../` (romperían la subida en Colab).
4. **El Excel va en `develop/`** junto a sus cuadernos, ya que es el insumo de datos del desarrollo, no un requisito ni material de referencia.

## Risks / Trade-offs

- [Scripts o personas con rutas antiguas en la raíz] → Búsqueda de referencias (`grep` de nombres de archivo) antes de cerrar; actualizar las encontradas en documentos.
- [Archivos binarios grandes (PDF/Excel) en diffs] → `git mv` no reescribe contenido; el diff solo registra la rename.
- [Colab/usuarios con enlaces antiguos a la raíz] → Aviso en el PR/commit describiendo la nueva estructura.

## Migration Plan

1. Crear las tres carpetas y `git mv` de cada archivo a su destino.
2. Actualizar referencias en `PLAN_taller_estudiantes.md`.
3. Verificar estructura (`ls` por carpeta) y que los notebooks no cambiaron (`git status` sin modificaciones en `.ipynb`).
4. Commit único con la reorganización; rollback = revert del commit.

## Open Questions

Ninguna: la clasificación de los 7 archivos fue confirmada por el usuario.
