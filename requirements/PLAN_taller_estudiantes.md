# Plan · Taller estudiantes — ACP de perfiles provinciales de egresos por Alzheimer (Ecuador, 2015–2024)

Documento de planificación con dos bloques:
**Parte I** — desarrollo y validación del material (rol instructor) · **Parte II** — guía de ejecución y entrega (rol estudiante).

## 0. Contexto

| Archivo | Rol |
|---|---|
| `requirements/Taller_estudiantes.docx` | Consigna: Partes A–F (16 preguntas) + 8 preguntas conceptuales |
| `develop/Taller_estudiantes_Colab.ipynb` | Cuaderno guiado (16 pasos, celdas «✍️ Su respuesta» para D–F) |
| `develop/BASE_FINAL_alzheimer_2015_2024_PREPARADA.xlsx` | Base de datos (10 hojas); el análisis usa la hoja `Base_2015_2024` |
| `develop/ACP_Biplots_Alzheimer_Colab.ipynb` | Material de clase; funciones reutilizables (`indicadores`, `acp_correlaciones`, `biplot`, `acm`, `afdm`) |
| `references/Analisis_de_Componentes_Principales_ACP_y_Biplot.pdf` | Apoyo teórico |

**Entrega** (según el docx): cuaderno `.ipynb` ejecutado (todas las celdas con salida) + PDF de máximo 3 páginas con gráficos y respuestas. Trabajo individual. En clase se completan las Partes A–C; D–F se entregan después.

**Unidad de análisis:** provincia (el análisis de clase fue por año). **Indicadores (7):** % fallecidos, % mujeres, % rural, % sector público, % ≥80 años, % G30.9, % estancia ≥15 días.

### Correspondencia consigna ↔ notebook

| Parte | Preguntas | Pasos del notebook | Celdas |
|---|---|---|---|
| A · Auditoría y preparación | A1–A4 | 0–4 | 2, 4, 6, 8, 10 |
| B · Selección del método | B1–B3 | 5–6 | 12, 14 |
| C · Gráficos | C1–C4 | 7–11 | 16, 18, 20, 22, 24 |
| D · Interpretación | D1–D3 | 12–13 | 26, 27, 29, 30 |
| E · Información perdida | E1–E2 | 14 | 32, 33 |
| F · Conclusiones | F (≤250 palabras) | 15 | 35, 36 |
| Conceptuales | 1–8 | — (sin código) | — |

### Datos de referencia (verificados sobre la base)

- Hoja `Base_2015_2024`: **1.675 filas × 11 columnas**; 0 celdas vacías; **5 filas idénticas a otra** (se marcan, no se eliminan: no hay identificador de paciente).
- `con_egrpa`: Vivo 1.413 · Fallecido <48 h 37 · Fallecido ≥48 h 225 → **Fallecido 262 (15,6 %)**.
- `sexo`: Mujer 1.017 · Hombre 658. `area_ubi`: Urbana 1.531 · Rural 144. `sector`: Público 1.048 · Privado c/lucro 426 · Privado s/lucro 201.
- `cau_cie10` (prefijo 4 car.): G309 1.366 · G301 165 · G308 122 · G300 22. Edad: 21–109 años. Días de estancia: 1–2.530.
- **24 provincias**: Pichincha 840 · Guayas 167 · Manabí 134 · Chimborazo 74 · Sto. Domingo 61 · Azuay 60 · Tungurahua 56 · El Oro 55 · Los Ríos 39 · Loja 39 · Imbabura 33 · Esmeraldas 28 · Cotopaxi 20 · Cañar 20 · Sucumbíos 11 · Bolívar 7 · Carchi 6 · Santa Elena 6 · Pastaza 4 · Morona Santiago 4 · Napo 4 · Zamora 3 · Galápagos 2 · Orellana 2.
- **Umbrales** (A2): 20 → 14 provincias / 1.626 egresos · **30 → 11 provincias / 1.558 egresos** · 40 → 8 provincias / 1.447 egresos · 50 → 8 provincias / 1.447 egresos. Error típico máximo con n = 30: ±9,1 puntos porcentuales.
- El `UMBRAL = 30` del notebook reproduce exactamente la hoja `Indicadores_provincia` del xlsx (11 filas) y el «≈11 filas» citado en B3.

---

# PARTE I · Desarrollo y validación del material (instructor)

## I.1 Desajustes detectados y corrección

| # | Desajuste | Corrección |
|---|---|---|
| 1 | La celda 4 (Paso 1) busca `BASE_FINAL_alzheimer_2015_2024.xlsx`; el archivo real es `BASE_FINAL_alzheimer_2015_2024_PREPARADA.xlsx` | Cambiar `RUTA` en la celda 4 por el nombre real, o entregar el xlsx con el nombre esperado. Alternativa robusta: probar ambos nombres antes del fallback de Colab |
| 2 | El docx exige `Variables.docx` (diccionario de categorías) y **no está en la carpeta** | Sustituto disponible: hoja `Recodificacion` del xlsx (32 filas: variable, valor original, categoría preparada, etiqueta del diccionario). Añadir nota al pie en el notebook o conseguir el docx original |
| 3 | Las hojas `ACP_autovalores`, `ACP_cargas`, `ACP_puntuaciones` del xlsx corresponden al ACP **por año** (actividad de clase), no al del estudiante (por provincia) | No usarlas como clave de corrección. Añadir advertencia para evitar confusión |
| 4 | `~$ller_estudiantes.docx` en la carpeta es un archivo temporal de Word (bloqueo), no un documento | Ignorar / eliminarlo al entregar |
| 5 | El docx menciona reutilizar funciones del cuaderno `ACP_Biplots_Alzheimer_Colab.ipynb`, pero el notebook del taller ya implementa todo (`indicadores`, `acp`, biplot) | Sin cambio; dejar la referencia solo como lectura opcional |

## I.2 Checklist de verificación del notebook

- [ ] Ejecución completa *top-to-bottom* sin errores, en entorno limpio (Colab).
- [ ] Paso 3: los `assert` de categorías documentadas pasan (`con_egrpa`, `sexo`, `area_ubi`, `sector`).
- [ ] Paso 7: la comparación DVS vs `sklearn.PCA` coincide (`assert` de la celda 16).
- [ ] Paso 8: el análisis paralelo es reproducible (`default_rng(2024)`, 2.000 simulaciones).
- [ ] Paso 4: `UMBRAL = 30` → 11 provincias / 1.558 egresos; contrastar `ind` calculado con la hoja `Indicadores_provincia` (mismas 7 proporciones, tolerancia de redondeo).
- [ ] Todos los gráficos (pasos 4, 6, 9, 10, 11) se renderizan con etiquetas legibles.
- [ ] Las celdas «✍️ Su respuesta» (27, 30, 33, 36) están vacías y listas para el estudiante.
- [ ] La tabla del docx (A–F ↔ pasos) del notebook es correcta.

## I.3 Ajustes mínimos recomendados

1. **Celda 4 — ruta robusta** (mantener el fallback de Colab):
   ```python
   RUTA = "BASE_FINAL_alzheimer_2015_2024.xlsx"
   if not os.path.exists(RUTA):
       RUTA = "BASE_FINAL_alzheimer_2015_2024_PREPARADA.xlsx"   # nombre real del archivo
   if not os.path.exists(RUTA):
       from google.colab import files
       RUTA = list(files.upload().keys())[0]
   ```
2. **Nota en el Paso 3**: el mapeo de categorías equivale al diccionario `Variables.docx`; la hoja `Recodificacion` del xlsx lo documenta.
3. **Nota en el Paso 1 o en la celda 0**: las hojas `ACP_*` del xlsx pertenecen al análisis por año; este taller calcula su propio ACP por provincia.

---

# PARTE II · Guía de ejecución y entrega (estudiante)

## II.1 Preparación del entorno

- **Opción recomendada — Google Colab**: subir el xlsx cuando lo pide la celda 4. Librerías preinstaladas: `pandas`, `numpy`, `matplotlib`, `scikit-learn`.
- **Opción local**: Python ≥3.10 con `pandas numpy matplotlib scikit-learn openpyxl` (`openpyxl` es obligatorio para leer el xlsx).
- Colocar el xlsx en la carpeta de trabajo con el nombre que espera la celda 4 (ver I.1 #1).
- Abrir `Taller_estudiantes_Colab.ipynb` y ejecutar las celdas en orden; no reordenar ni borrar las celdas de código.

## II.2 Secuencia de trabajo por partes

### Parte A · Auditoría y preparación (pasos 0–4 · 5 min)

| Paso | Qué hacer | Qué observar |
|---|---|---|
| 0 (celdas 1–2) | Ejecutar imports y estilo | Sin entrada de datos |
| 1 (celdas 3–4) | Cargar la base sin modificar el original | Dimensiones 1.675 × 11; tipos de datos |
| 2 (celdas 5–6) | Auditoría rápida | 0 vacías; 5 filas repetidas (se marcan); categorías por variable; rangos de edad y días |
| 3 (celdas 7–8) | Recodificar según el diccionario | Mapas: mortalidad (3→2 categorías), sexo, área, sector (3→2); `cie10` = primeros 4 caracteres (G300/G301/G308/G309) |
| 4 (celdas 9–10) | Tamaños por provincia y umbral | 24 provincias; con `UMBRAL = 30` → 11 provincias / 1.558 egresos; error típico ±9,1 p.p.; gráfico de barras en escala log |

**Plantilla de respuesta — A1**
- Calcule/reportar: tabla de egresos por provincia (mín, máx, mediana).
- Identifique el problema: la varianza de una proporción es \(p(1-p)/n\); con n pequeño el porcentaje oscila enormemente.
- Ejemplo concreto: ___ (provincia con n mínimo) vs ___ (n máximo).

**Plantilla de respuesta — A2**
- Umbral propuesto: ___ egresos. Justificación: error típico objetivo ___ p.p. (usar \(100\sqrt{0{,}25/n}\)) y/o estabilidad de las 7 proporciones.
- Resultado con ese umbral: ___ provincias y ___ egresos (repetir el paso 4 con otro valor de `UMBRAL` para comparar 20/30/40).

**Plantilla de respuesta — A3** (tabla de 7 filas)

| Indicador | Numerador | Denominador | Categoría de referencia |
|---|---|---|---|
| % fallecidos | egresos con `mortalidad = Fallecido` | egresos de la provincia | Vivo |
| % mujeres | `sexo = Mujer` | … | Hombre |
| % rural | `area = Rural` | … | Urbana |
| % público | `sector = Público` | … | Privado (ambas categorías fusionadas) |
| % ≥80 años | `edad ≥ 80` | … | <80 años |
| % G30.9 | `cie10 = G309` | … | G300/G301/G308 |
| % estancia ≥15 d | `dias ≥ 15` | … | <15 días |

**Plantilla de respuesta — A4**
- Concluir: % mujeres y % hombres son complementarios (suman 1). Incluir ambas → correlación exacta −1 → matriz singular → el ACP tendría una dimensión redundante.

### Parte B · Selección del método (pasos 5–6 · 5 min)

| Paso | Qué hacer | Qué observar |
|---|---|---|
| 5 (celdas 11–12) | Construir los indicadores provinciales | Una sola proporción por variable (la complementaria); `n` de control; tabla de 11 × 7 |
| 6 (celdas 13–14) | Desviaciones típicas y matriz de correlaciones | Cociente máx/mín de las desviaciones; mapa de calor de correlaciones (7 × 7) |

**Plantilla de respuesta — B1**
- Egresos individuales (7 variables nominales): método ___ (ACM o AFDM) porque ___ (el ACP requiere variables cuantitativas; los códigos numéricos de categorías no son cantidades).
- Indicadores provinciales (7 proporciones continuas): ACP, porque ___.

**Plantilla de respuesta — B2**
- Reportar las desviaciones típicas en puntos porcentuales y el cociente máx/mín (salida del paso 6).
- Decisión: correlaciones, porque ___ (unidades comparables pero varianzas muy distintas; S dominaría con la variable de mayor dispersión).

**Plantilla de respuesta — B3**
- Con ≈11 filas y 7 variables: la matriz de correlaciones es estimable pero inestable (cada r depende de pocos puntos); no hay grados de libertad para validar; sensibilidad a provincias extremas (se cuantifica en D2).

### Parte C · Gráficos (pasos 7–11 · 7 min)

| Paso | Qué hacer | Salida |
|---|---|---|
| 7 (celdas 15–16) | Ajustar el ACP sobre correlaciones por DVS | Autovalores, cargas, puntuaciones; `assert` vs scikit-learn |
| 8 (celdas 17–18) | Tabla de autovalores + análisis paralelo | % varianza, % acumulado, Kaiser (λ>1), P95 (2.000 sims, seed 2024) |
| 9 (celdas 19–20) | Sedimentación y varianza acumulada | Figura para el PDF (C1) |
| 10 (celdas 21–22) | Puntuaciones (tamaño ∝ n) y cargas | Figura para el PDF (C2–C3) |
| 11 (celdas 23–24) | Biplot α = 0, círculo de radio 1, cos² | Figura para el PDF (C3–C4) |

**Plantilla de respuesta — C1 a C4**: son salidas numéricas/gráficas; en el PDF incluya las figuras con pie de figura que cite: nº de componentes que superan Kaiser y el paralelo, % de CP1 y CP2, acumulado. No hace falta texto interpretativo (eso es D).

### Parte D · Interpretación (pasos 12–13 · entrega)

| Paso | Qué hacer | Salida |
|---|---|---|
| 12 (celdas 25–26) | Cargas ordenadas de cada componente | Listas de cargas CP1/CP2 y provincia extrema |
| 13 (celdas 28–29) | Sensibilidad: repetir el ACP sin la provincia extrema + crosstab `sector_detalle` × área de esa provincia | Comparación de cargas y % de varianza |

**Plantilla de respuesta — D1** (celda 27)
1. Listar indicadores con carga ≥ +0,5 y ≤ −0,5 en CP1 (y CP2).
2. Frase de contraste para cada componente: «CP1 separa provincias con ___ de provincias con ___».
3. No nombrar CP1 «gravedad»/«calidad»: el ACP describe composición de los egresos, no severidad clínica ni calidad asistencial.

**Plantilla de respuesta — D2–D3** (celda 30)
1. Reportar % de CP1 con/sin la provincia extrema y cambios de signo/tamaño de cargas (tabla de la celda 29).
2. Conclusión sobre la estabilidad del mapa: ___.
3. D3: contrastar la composición de establecimientos (crosstab y medianas de estancia del paso 13). ¿El componente refleja el tipo de prestador que registra? Justificar con números de la tabla.

### Parte E · Información perdida (paso 14 · entrega)

| Paso | Qué hacer | Salida |
|---|---|---|
| 14 (celdas 31–32) | Varianza fuera del plano, cos² < 0,5, egresos excluidos por el umbral | Valores para responder |

**Plantilla de respuesta — E1** (celda 33)
1. % fuera del plano CP1–CP2 = ___ (100 − acumulado). Provincias con cos² < 0,5: ___; significa que su posición en el plano es poco fiel a sus distancias reales → no interpretar su cercanía/lejanía.
2. Quedaron fuera: etnia, edad exacta, año, provincias < umbral, y ___ → la conclusión cambiaría en ___.

### Parte F · Conclusiones y limitaciones (paso 15 · entrega · ≤250 palabras)

Celda 35 imprime los números de apoyo; **la redacción es propia** (celda 36).

**Plantilla — párrafo de Resultados (5–7 líneas)**
- Unidad de análisis (provincia) y n (11 provincias / 1.558 egresos, umbral 30).
- Método (ACP sobre correlaciones) y justificación (varianzas distintas; 7 proporciones).
- Varianza del plano (CP1 + CP2), componentes que superan el paralelo.
- Contraste principal de CP1 (según D1) y estabilidad (según D2).

**Plantilla — párrafo de Limitaciones (4–6 líneas, mínimo 3)**
- Denominadores = egresos, no población → no hay tasas ni riesgos.
- Tamaños desiguales y umbral que excluye ___ provincias / ___ egresos.
- Falacia ecológica: el perfil provincial no describe a los pacientes individuales.
- Ausencia de población de referencia; registro administrativo (calidad/codificación); filas repetidas no verificables.

## II.3 Preguntas conceptuales (8 · para el PDF)

Plantillas (escriba la respuesta con sus palabras; use la notación del docx):

1. **Etnia codificada 1…7**: los números son etiquetas sin orden ni distancia; el ACP sobre sus covarianzas no tiene significado → usar ACM/AFDM. Idea a incluir: ___.
2. **(1+|r|)/2**: con dos variables estandarizadas los autovalores de la matriz de correlaciones son \(1 \pm r\); proporción de CP1 = ___ (derivar en 2 líneas).
3. **S vs R con unidades distintas**: S domina con la variable de mayor varianza/unidad → CP1 ≈ esa variable. Ejemplo con este taller: ___.
4. **70 % acumulado no basta**: la varianza explicada mide dispersión retenida, no calidad predictiva ni validez del modelo; las componentes pueden no ser interpretables. Mencionar: ___.
5. **Coseno del ángulo = correlación**: solo en biplot de correlaciones (α = 0) y para variables bien representadas (cos² alto). Condición: ___.
6. **Punto en el centro**: perfil con puntuación ≈ 0 = combinación media de indicadores, no «año promedio» en sentido causal; y con cos² bajo puede ser mala representación. Idea: ___.
7. **Más egresos ≠ mayor riesgo**: cuenta de egresos sin denominador poblacional (ni ajuste por edad/estructura). Dato faltante: población en riesgo / tasa. Escribir: ___.
8. **ACM/AFDM vs ACP**: cuando hay variables nominales/mixtas; los % de inercia del ACM son bajos porque la inercia total se infla con categorías raras → corrección de Benzécri (ajusta autovalores y descarta los no interpretables). Definir en 2 líneas: ___.

## II.4 Ensamblaje de la entrega

1. Reiniciar el entorno y **ejecutar todo el notebook de arriba abajo** (sin estados intermedios); comprobar que cada celda tiene salida y que las figuras se ven completas.
2. Escribir las respuestas en las celdas «✍️ Su respuesta» (D–F) y, para A–C y las conceptuales, en el documento del PDF.
3. Exportar a PDF (Colab: *File → Download → PDF* o imprimir a PDF) y recortar a **máximo 3 páginas**: seleccionar las figuras clave (pasos 4, 9, 10, 11) + respuestas condensadas.
4. **Checklist final**
   - [ ] Notebook ejecutado, todas las celdas con salida.
   - [ ] Respuestas A1–A4, B1–B3, C1–C4, D1–D3, E1–E2, F y 8 conceptuales.
   - [ ] Parte F ≤ 250 palabras, con los 3+ ejes de limitaciones exigidos.
   - [ ] PDF ≤ 3 páginas con gráficos.
   - [ ] Entrega individual en el formato que indique el curso.

---

# III. Riesgos y control de calidad

| Riesgo | Detalle | Mitigación |
|---|---|---|
| Sensibilidad del umbral | 20 → 14 provincias / 40 → 8 provincias; cambia `ind`, cargas y % de varianza | Fijar `UMBRAL = 30` como estándar del taller y mencionar la alternativa en A2 |
| Dominio de Pichincha | 840/1.675 ≈ 50 % de los egresos; los tamaños de punto y la estabilidad dependen de ella | Paso 13 (sin la extrema) y transparencia en el gráfico de tamaños |
| Filas repetidas | 5 duplicados exactos sin ID de paciente: podrían ser reingresos o errores | Se marcan y no se eliminan; citarlo en limitaciones |
| Signo arbitrario de los CP | La DVS fija un signo; otro software puede invertirlo | Interpretar contrastes, no el signo aislado (el notebook ya fija el signo con `np.sign`) |
| Interpretación ecológica | Perfil provincial ≠ perfil del paciente individual | Eje de limitaciones obligatorio en F |
| Confusión con las hojas `ACP_*` del xlsx | Son del análisis por año (clase) | Advertencia en el notebook (ver I.3 #3) |
| Entorno sin `openpyxl` (local) | `pd.read_excel` falla | Instalar `openpyxl` o usar Colab |
