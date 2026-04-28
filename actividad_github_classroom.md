# Práctica Temática: Propuesta Documentada de Mini Proyecto en Terminal

## 1) Título de la actividad
**Diseño de Práctica Temática Pequeña con Enfoque en Documentación**

> Ejemplos de título de proyecto que puedes elegir:
> - **Mini Toolkit en ARM64**
> - **Asistente de Estudio en Terminal**
> - **Reporteador de Información del Sistema**
> - **Organizador de Archivos**
> - **Juego de Aprendizaje en Línea de Comandos**

---

## 2) Descripción general
En esta actividad vas a **diseñar la propuesta completa** de un proyecto pequeño para terminal, priorizando la documentación y la planeación técnica.

Tu propuesta debe centrarse en un solo lenguaje principal (elige uno):
- **ARM64 Assembly**
- **C**
- **Python**
- **Bash**

### Recomendación importante
Si eliges **ARM64 Assembly**, limita el alcance a un programa **muy pequeño** (por ejemplo: calculadora básica de operaciones enteras, conversor simple, parser mínimo de argumentos o mini juego textual con reglas simples).

### Enfoque pedagógico de la práctica
Antes de escribir mucho código, debes demostrar:
1. Claridad del problema a resolver.
2. Justificación técnica de tu elección de lenguaje.
3. Organización limpia del repositorio.
4. Definición de pruebas básicas y criterios de aceptación.

> **Nota:** Esta práctica está diseñada para trabajo ligero y realizable con herramientas gratuitas (incluyendo IAs con límites de uso). Evita ideas de gran escala.

---

## 3) Entregables del estudiante
Tu repositorio debe incluir, como mínimo, los siguientes archivos:

- `README.md`
- `docs/propuesta.md`
- `docs/caso_de_uso.md`
- `docs/estructura_repositorio.md`
- `docs/plan_de_pruebas.md`
- opcional: `src/`
- opcional: `scripts/`
- opcional: `tests/`

### Contenido mínimo esperado por archivo

#### `README.md`
Incluye:
- Nombre del proyecto.
- Objetivo en 1–2 párrafos.
- Lenguaje principal seleccionado y justificación breve.
- Instrucciones mínimas para ejecutar (aunque sea un prototipo).
- Estado actual del proyecto (solo diseño, prototipo parcial, etc.).

#### `docs/propuesta.md`
Incluye:
- Tema y problema concreto que atenderá el proyecto.
- Alcance (qué sí hará y qué no hará).
- Público objetivo o usuario principal.
- Funcionalidades mínimas (3 a 5).
- Restricciones técnicas (sin frameworks pesados, sin nube, sin BD, etc.).

#### `docs/caso_de_uso.md`
Incluye:
- Escenario de uso realista.
- Actor principal.
- Flujo principal paso a paso.
- Entradas esperadas y salidas esperadas.
- Casos límite básicos.

#### `docs/estructura_repositorio.md`
Incluye:
- Explicación de carpetas y archivos.
- Convenciones de nombres.
- Estrategia para separar código, scripts y pruebas.

#### `docs/plan_de_pruebas.md`
Incluye:
- Lista de pruebas funcionales mínimas.
- Pruebas de entradas válidas e inválidas.
- Criterios de aceptación medibles.
- Evidencia esperada (capturas de terminal, logs simples o salida de comandos).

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

> `main.<ext>` debe corresponder al lenguaje elegido (`.s`, `.c`, `.py`, `.sh`).

---

## 5) Reglas de alcance (obligatorias)
Para mantener la práctica pequeña y viable:

- No usar frameworks complejos.
- No usar APIs pagadas.
- No usar bases de datos.
- No usar despliegue en nube.
- No usar contenedores.
- No agregar dependencias difíciles de instalar.
- Priorizar solución ejecutable en entorno local de terminal.

---

## 6) Criterios de evaluación sugeridos (rúbrica)

| Criterio | Porcentaje | Qué se evalúa |
|---|---:|---|
| Claridad de la propuesta | 25% | Problema, objetivo, alcance y justificación técnica |
| Calidad de documentación | 30% | Estructura, redacción, coherencia y nivel técnico |
| Diseño del caso de uso | 20% | Flujo, entradas/salidas, casos límite |
| Plan de pruebas | 15% | Cobertura mínima, criterios de aceptación, evidencia |
| Organización del repositorio | 10% | Estructura limpia y consistente |

---

## 7) Entrega en GitHub Classroom
1. Acepta la tarea en GitHub Classroom.
2. Crea tu repositorio con el nombre indicado por el docente.
3. Sube primero la documentación (`README.md` y carpeta `docs/`).
4. Agrega código solo si ya definiste claramente tu alcance.
5. Realiza al menos 3 commits con mensajes descriptivos.

Formato sugerido de commits:
- `docs: propuesta inicial del proyecto`
- `docs: caso de uso y estructura del repositorio`
- `docs: plan de pruebas y criterios de aceptación`

---

## 8) Recomendaciones por lenguaje

### Si eliges ARM64 Assembly
- Limita funciones al mínimo.
- Documenta registros usados, syscalls y flujo principal.
- Incluye diagrama simple de flujo en Markdown (texto o ASCII).

### Si eliges C
- Define funciones pequeñas y modulares.
- Documenta entradas por línea de comandos.
- Incluye manejo básico de errores.

### Si eliges Python
- Evita librerías externas innecesarias.
- Prioriza scripts claros y funciones legibles.
- Incluye ejemplos de ejecución en terminal.

### Si eliges Bash
- Enfócate en automatización simple de tareas locales.
- Documenta cada comando crítico.
- Valida parámetros de entrada.

---

## 9) Plantilla breve de inicio para `docs/propuesta.md`
Puedes apoyarte en esta base:

```md
# Propuesta del proyecto

## Nombre tentativo

## Lenguaje principal

## Problema que resuelve

## Objetivo general

## Alcance
### Incluye
- 

### No incluye
- 

## Funcionalidades mínimas
1. 
2. 
3. 

## Usuario objetivo

## Justificación técnica

## Riesgos y limitaciones

## Plan de implementación (mini)
- Semana 1:
- Semana 2:
```

---

## 10) Resultado esperado
Al finalizar, debes tener un repositorio bien estructurado y documentado que permita entender **qué vas a construir, por qué, cómo lo vas a probar y cuáles son sus límites**, aun cuando el código implementado sea mínimo.
