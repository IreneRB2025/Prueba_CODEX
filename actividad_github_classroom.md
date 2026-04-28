# Práctica Temática: Propuesta de Mini Proyecto Documentado

## 1) Título de la práctica
**Diseño de Práctica Temática Pequeña (Documentación Primero)**

> Ejemplos de título para tu propuesta final:
> - “Mini Toolkit en ARM64”
> - “Asistente de Estudio en Terminal”
> - “Reporteador de Información del Sistema”
> - “Organizador de Archivos”
> - “Juego de Aprendizaje en Línea de Comandos”

---

## 2) Descripción general
En esta actividad vas a **diseñar y documentar** la propuesta de un proyecto pequeño orientado a terminal.  
El objetivo principal **no es programar mucho**, sino **planear bien**: justificar el problema, delimitar alcance, organizar tu repositorio y definir pruebas básicas.

Debes elegir **un lenguaje principal** para tu propuesta:
- ARM64 Assembly
- C
- Python
- Bash

### Nota importante sobre ARM64 Assembly
Si eliges ARM64 Assembly, tu proyecto debe ser **muy pequeño y acotado** (por ejemplo: operaciones simples, manejo básico de entrada/salida o utilidades mínimas), porque el enfoque de la actividad es la documentación y no el desarrollo extenso.

### Restricciones de alcance
Para mantener la práctica viable con herramientas gratuitas (Codex u otras IA con límites):
- Proyecto **pequeño**.
- Sin frameworks grandes.
- Sin APIs pagadas.
- Sin base de datos.
- Sin despliegue en nube.
- Sin contenedores.
- Sin dependencias complejas.

---

## 3) Entregables del estudiante
Tu repositorio debe incluir, como mínimo:

- `README.md`
- `docs/propuesta.md`
- `docs/caso_de_uso.md`
- `docs/estructura_repositorio.md`
- `docs/plan_de_pruebas.md`

Elementos opcionales:
- `src/`
- `scripts/`
- `tests/`

### Contenido esperado por archivo

#### `README.md`
Incluye:
1. Nombre tentativo del proyecto.
2. Lenguaje principal elegido.
3. Resumen de 5 a 8 líneas.
4. Estado del proyecto: “Propuesta académica”.
5. Tabla de contenidos con enlaces a los documentos en `docs/`.

#### `docs/propuesta.md`
Incluye:
1. Problema que se quiere resolver.
2. Objetivo general y 2-3 objetivos específicos.
3. Alcance (qué sí hará y qué no hará).
4. Usuarios objetivo.
5. Requisitos mínimos (funcionales y no funcionales).
6. Riesgos o limitaciones técnicas.

#### `docs/caso_de_uso.md`
Incluye:
1. Caso de uso principal (actor, objetivo, precondiciones, flujo principal, resultado esperado).
2. Al menos 1 caso alterno o de error.
3. Ejemplo de interacción en terminal (entrada/salida esperada).

#### `docs/estructura_repositorio.md`
Incluye:
1. Árbol del repositorio propuesto.
2. Explicación breve de cada carpeta/archivo.
3. Convenciones de nombres (archivos, scripts, funciones).
4. Estrategia mínima de versionado (commits claros y frecuentes).

#### `docs/plan_de_pruebas.md`
Incluye:
1. Lista de pruebas manuales mínimas (al menos 5).
2. Formato de casos: entrada, pasos, salida esperada, criterio de aceptación.
3. Pruebas de error y validación de entradas.
4. Criterios de “proyecto aceptable” para entregar.

---

## 4) Estructura recomendada del repositorio
Usa esta estructura mínima como base:

```text
nombre-del-proyecto/
├── README.md
├── docs/
│   ├── propuesta.md
│   ├── caso_de_uso.md
│   ├── estructura_repositorio.md
│   └── plan_de_pruebas.md
├── src/
│   └── main.<ext>
├── scripts/
│   └── run.sh
└── tests/
    └── test_plan.md
```

> Donde `<ext>` puede ser: `s` (ARM64), `c`, `py` o `sh` según tu lenguaje principal.

---

## Criterios de evaluación sugeridos (100%)
1. **Claridad de la propuesta** (25%)  
   Problema, objetivo y alcance bien definidos.
2. **Calidad de documentación** (30%)  
   Documentos completos, coherentes y bien redactados.
3. **Viabilidad técnica** (20%)  
   Proyecto realista para tamaño pequeño y herramientas disponibles.
4. **Diseño de estructura del repositorio** (15%)  
   Organización lógica, mantenible y consistente.
5. **Plan de pruebas** (10%)  
   Casos útiles, verificables y alineados al alcance.

---

## Recomendaciones finales para estudiantes
- Empieza por delimitar un problema sencillo y cotidiano.
- Prioriza una primera versión mínima funcional (MVP).
- Evita “sobre diseñar”; entre más pequeña y clara la propuesta, mejor.
- Usa ejemplos concretos de entradas/salidas en terminal.
- Si usas ARM64, mantén el alcance aún más pequeño que en otros lenguajes.

---

## Entrega
Sube tu repositorio a GitHub Classroom con todos los documentos solicitados.  
Asegúrate de que cualquier persona pueda entender tu propuesta **solo leyendo la documentación**.
