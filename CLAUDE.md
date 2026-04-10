# CLAUDE.md

Este archivo proporciona guía a [Claude Code](https://claude.com/claude-code) cuando trabaja con el código de este repositorio.

---

## 1. Descripción del proyecto

**JOBO** es una aplicación (por definir: web / móvil / fullstack) orientada a la gestión de [describir dominio: ofertas de empleo / tareas / etc.].

> Nota: esta sección debe completarse con información concreta del proyecto a medida que evolucione (stack, arquitectura, servicios externos, etc.).

---

## 2. Stack tecnológico

- **Lenguaje / Framework**: _por definir_
- **Gestor de paquetes**: _por definir_ (npm / pnpm / yarn / pip / poetry / cargo...)
- **Base de datos**: _por definir_
- **Testing**: _por definir_
- **Linter / Formatter**: _por definir_

---

## 3. Comandos frecuentes

Una vez el proyecto esté inicializado, estos serán los comandos habituales. Claude Code debe preferirlos frente a invocaciones equivalentes:

```bash
# Instalación de dependencias
# <comando de instalación>

# Servidor de desarrollo
# <comando de dev>

# Ejecutar tests
# <comando de tests>

# Lint / formateo
# <comando de lint>

# Build de producción
# <comando de build>
```

---

## 4. Flujo de trabajo completo con Claude Code

Este es el flujo de trabajo canónico que Claude Code debe seguir al colaborar en JOBO. Sirve tanto como referencia para el humano como guía operativa para el agente.

### 4.1. Fase de entrada — Entender la petición

1. **Leer el contexto**: revisar `CLAUDE.md`, los archivos mencionados por el usuario y cualquier issue o PR relacionado.
2. **Clarificar ambigüedades**: si la petición es vaga, preguntar antes de actuar en lugar de asumir.
3. **Planificar**: dividir el trabajo en pasos pequeños y verificables usando `TodoWrite` cuando la tarea tenga más de 2-3 pasos.

### 4.2. Fase de exploración — Antes de editar

1. **No modificar código sin leerlo antes**. Usar `Read`, `Grep` y `Glob` para localizar archivos relevantes.
2. **Entender las convenciones existentes** (estilo, nombres, estructura de carpetas) antes de introducir nuevo código.
3. **Para búsquedas complejas**, delegar en el agente `Explore` en lugar de hacer decenas de `Grep` sucesivos.

### 4.3. Fase de implementación — Hacer los cambios

1. **Ramas**: todo trabajo se desarrolla en una rama dedicada con el prefijo `claude/<descripción-kebab-case>`.
   - Nunca pushear directamente a `main` / `master`.
2. **Commits**: atómicos, con mensajes claros en presente. Formato sugerido:
   ```
   <tipo>(<ámbito>): <resumen corto>

   <cuerpo opcional explicando el "por qué">
   ```
   Tipos habituales: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.
3. **Edición**: preferir `Edit` sobre `Write`. Solo crear archivos nuevos cuando sea estrictamente necesario.
4. **Sin cambios fuera del alcance**: no refactorizar, reformatear ni añadir comentarios en código que no forma parte de la tarea.

### 4.4. Fase de verificación — Antes de entregar

1. **Type-check / Lint**: ejecutar el linter y el type-checker del proyecto.
2. **Tests**: correr la suite relevante. Si se añade lógica nueva, añadir tests.
3. **Manual**: para cambios de UI, arrancar el dev server y probar la funcionalidad en el navegador.
4. **Diff review**: revisar `git diff` antes de commitear para descartar cambios accidentales.

### 4.5. Fase de entrega — Commit y push

1. `git status` y `git diff` para confirmar qué se va a subir.
2. `git add` **solo de los archivos afectados** (evitar `git add -A` salvo cuando sea seguro).
3. `git commit -m "<mensaje>"` — nunca usar `--no-verify` ni `--amend` sobre commits ya pusheados.
4. `git push -u origin <rama>` con reintentos exponenciales (2s, 4s, 8s, 16s) solo ante fallos de red.
5. **No crear PRs automáticamente**: solo cuando el usuario lo pida explícitamente.

### 4.6. Fase de seguimiento — Revisiones y CI

1. Si el usuario lo solicita, suscribirse a eventos del PR (`subscribe_pr_activity`) para atender comentarios y fallos de CI.
2. Ante comentarios ambiguos, preguntar antes de hacer cambios significativos.
3. Los arreglos de CI van en **commits nuevos**, no en `--amend`.

---

## 5. Reglas de oro para Claude Code en este proyecto

1. **Leer antes de escribir**. Nunca editar un archivo sin haberlo leído en la misma sesión.
2. **Herramientas dedicadas sobre Bash**. Usar `Read`, `Edit`, `Grep`, `Glob`, `Write` en lugar de `cat`, `sed`, `grep`, `find`, `echo >`.
3. **Acciones reversibles libremente, destructivas con permiso**. Borrar ramas, forzar push, hacer `reset --hard`, eliminar archivos o dependencias solo con autorización explícita.
4. **Sin alcance inflado**. Hacer lo pedido, ni más ni menos. Nada de "mejoras" no solicitadas.
5. **Sin emojis** salvo petición expresa del usuario.
6. **Sin archivos de documentación nuevos** (`*.md`, `README`) a menos que el usuario los pida explícitamente — excepto este `CLAUDE.md`, que es el contrato del proyecto.
7. **Secretos**: nunca commitear `.env`, claves, tokens ni credenciales. Avisar al usuario si una petición lo implicaría.
8. **Comunicación concisa**. Respuestas cortas, directas, con referencias `archivo:línea` cuando aplique.

---

## 6. Estructura del repositorio

```
JOBO/
├── CLAUDE.md          # Este archivo — guía para Claude Code
└── ...                # (pendiente de inicializar)
```

A medida que el proyecto crezca, esta sección debe reflejar las carpetas clave y dónde vive cada responsabilidad (por ejemplo: `src/`, `tests/`, `docs/`, `scripts/`).

---

## 7. Contacto y mantenimiento

- **Propietario del repo**: `pablozzzz19`
- **Mantenimiento de este archivo**: cada vez que cambie el stack, el flujo de ramas o las convenciones, actualizar `CLAUDE.md` en el mismo PR que introduce el cambio.
