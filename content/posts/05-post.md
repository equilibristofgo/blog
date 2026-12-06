---
title: "Sesión 05: Cómo un LLM Local 7B Programa Go sin Alucinar — 11 Guardarraíles + MCP (gojig)"
date: 2026-12-06T11:00:00+01:00
draft: false
---

![Cómo un LLM Local 7B Programa Go sin Alucinar: 11 Guardarraíles + MCP](/blog/images/05-post/miniatura_video5_1280x720.png)

> 🎬 **Vídeo del episodio en YouTube:** [Cómo un LLM Local 7B Programa Go sin Alucinar: 11 Guardarraíles + MCP](https://youtu.be/I6TICG51Ymo)  
> 📦 **Código oficial del servidor MCP:** [github.com/equilibristofgo/gojig](https://github.com/equilibristofgo/gojig)  
> 🧪 **Las 11 demos autocontenidas de Go:** [github.com/equilibristofgo/sandbox/tree/main/15_golang_tools](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools)

En la sesión anterior ([Sesión 04: Go & Machine Learning](https://equilibristofgo.github.io/blog/posts/04-post/)) bajamos al barro con tensores nativos, Ebiten a 60 FPS y ensamblador RISC-V. En esta quinta entrega nos enfrentamos al gran reto del desarrollo asistido por IA:

**¿Puede un modelo local pequeño (7B parámetros en 12 GB de VRAM) escribir Go de producción sin alucinar, sin romper contratos y sin despilfarrar tokens?**

La respuesta corta es **sí, pero no por fuerza bruta, sino rodeándolo de un arnés determinista en Go puro**.

---

## 1. Harnesses de pago vs. Trabajar contra APIs abiertas

Si utilizas harnesses comerciales como **Antigravity**, **Cursor** o **Claude Code**, toda la maquinaria de contexto, edición y verificación ya viene empaquetada de fábrica.

Pero cuando decides trabajar **vía API** —ya sea contra un modelo local en tu propia gráfica (`OVMS`, `Ollama`, `llama.cpp`) o contra una API remota OpenAI-compatible— descubres rápido la realidad: **el LLM solo sabe generar texto**. No compila, no entiende el grafo real de tipos del paquete ni detecta condiciones de carrera.

Ahí nace **[gojig](https://github.com/equilibristofgo/gojig)**: un servidor **MCP (Model Context Protocol)** abierto y escrito íntegramente en Go que actúa como factoría determinista detrás de cualquier IDE (`Continue.dev`, VS Code Web, etc.) y cualquier API.

---

## 2. Las 11 Herramientas Deterministas de Go (El Embudo)

En lugar de gastar tokens pidiéndole al LLM que "revise si compila" o que "arregle imports", `gojig` delega todo lo verificable al toolchain nativo de Go. En el repositorio [15_golang_tools](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools) tienes **11 mini-proyectos autocontenidos** (rojo → verde) que demuestran cada pieza por separado:

![Mapa de las 11 herramientas deterministas de Go](/blog/images/05-post/slide_resumen_gojig_1080p.png)

| # | Herramienta | Qué resuelve a 0 tokens | Demo |
|---|---|---|---|
| **01** | **`gopls` (LSP)** | Ubicación exacta de símbolos, referencias y `rename` sin leer el repo entero. | [01_gopls_lsp](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools/01_gopls_lsp) |
| **02** | **`go/ast` & `go/types`** | Validación estática de interfaces (`MissingMethod`) y stubs automáticos. | [02_ast_and_types](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools/02_ast_and_types) |
| **03** | **`goimports` & `gofmt`** | Imports y formato canónico garantizados tras cada parche. | [03_goimports_gofmt](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools/03_goimports_gofmt) |
| **04** | **`go vet`** | Detecta copias de `sync.Mutex`, `context.CancelFunc` perdidos y bugs clásicos. | [04_go_vet](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools/04_go_vet) |
| **05** | **`go/ssa` + `nilness`** | Análisis de flujo SSA para cazar desreferencias `nil` antes de ejecutar nada. | [05_ssa_nilness](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools/05_ssa_nilness) |
| **06** | **`fieldalignment`** | Reordena campos de `struct` para eliminar padding desperdiciado en 64 bits. | [06_fieldalignment](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools/06_fieldalignment) |
| **07** | **`-race` & `goleak`** | Caza data races y fugas de goroutines en código concurrente. | [07_race_and_goleak](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools/07_race_and_goleak) |
| **08** | **Delve (`dlv`)** | Depuración real con inspección de stack y variables cuando un test falla. | [08_delve_debug](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools/08_delve_debug) |
| **09** | **`ruleguard` (.clef)** | "Paredes" de arquitectura ejecutables (ej. prohibir `switch d.Kind` donde debe ir Strategy). | [09_ruleguard_walls](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools/09_ruleguard_walls) |
| **10** | **Gremlins** | *Mutation testing*: muta tu código para demostrar que tus tests realmente prueban algo. | [10_gremlins_mutation](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools/10_gremlins_mutation) |
| **11** | **`-fuzz` & Escape** | Millones de entradas mutadas en segundos + análisis de escapes al heap (`-gcflags=-m`). | [11_fuzz_and_escape](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools/11_fuzz_and_escape) |

---

## 3. Rayos X del Tráfico Real: `IDE → API #1 → MCP → [Go ↔ API #2] → IDE`

En la demo en vivo dentro de **VS Code Web + Continue.dev**, partimos de un `duck.go` casi vacío (6 líneas) y pedimos implementar el patrón *Strategy* con `gojig`. En menos de un minuto aparecen **50 líneas de Go idiomático verificadas en verde**.

¿Qué ha pasado exactamente por debajo? Aquí está la separación de responsabilidades que hace que funcione incluso con un modelo de 7B:

### Evidencia 1/3 · Continue.dev ↔ `ovms-tool-proxy` (:8001)
Muchos modelos locales de 7B devuelven las llamadas a herramientas como texto JSON dentro de `content` en vez de en el campo estándar `tool_calls`. Nuestro proxy en Go (`ovms-tool-proxy`) promociona ese bloque al vuelo y valida su esquema en CPU (**0 MB de VRAM extra**) antes de dejárselo ejecutar al IDE:

![Tráfico real en ovms-tool-proxy](/blog/images/05-post/slide_json_proxy_1080p.png)

### Evidencia 2/3 · Por dentro de `gojig`: *"0 tokens… ¡hasta que falla!"*
Una vez Continue lanza `gojig -serve-mcp`, el binario en Go toma el volante y orquesta su propio bucle interno contra la API del LLM:

1. **`[0 TOKENS]`** `gopls` + AST ubican `duck.go` y extraen el contrato real de `duck_test.go`.
2. **`[API LLM #2]`** El propio MCP llama por HTTP a `/v1/chat/completions` enviando *solo* ese contexto mínimo para que el LLM genere el parche Go.
3. **`[0 TOKENS]`** Se aplica el parche (`patch.go` + `goimports` + `gofmt`) y pasa la cascada de guardarraíles (`gopls`, `go vet`, `ruleguard`, `go test -race`).
4. **`[SI FALLA → RETRY API]`** Si cualquier guardarraíl salta en rojo, `gojig` rebota el **error exacto del compilador o test** a la API del LLM para corregir únicamente esa línea y vuelve a validar.

![Logs internos reales de gojig MCP](/blog/images/05-post/slide_logs_internos_gojig_1080p.png)

### Evidencia 3/3 · El contrato JSON-RPC 2.0 por `stdio`
Para el IDE, toda esa complejidad queda encapsulada detrás de un contrato mínimo: entra una línea con la intención de negocio y sale un resultado verificado en verde.

![Contrato JSON-RPC 2.0 entre Continue y gojig](/blog/images/05-post/slide_json_mcp_1080p.png)

> **La moraleja arquitectónica:** el LLM y el IDE son intercambiables; el **Embudo determinista en Go** es tu activo permanente.

---

## 4. Escalado Real y la Lección Honesta de los 12 GB de VRAM

Con esta misma arquitectura hemos validado:
- **Los 12 patrones de *Head First Design Patterns*** con 0 falsos positivos.
- Dos aplicaciones multi-paquete reales (**Pet Clinic** y **Online Store** con 20 compradores concurrentes bajo `-race` y 100% en *Gremlins*).
- **-92% de gasto de tokens** al inyectar únicamente contratos exportados entre paquetes hermanos.

Y la lección más honesta sobre hardware real (**Intel Arc B580 de 12 GB**): probamos a subir a **Qwen 2.5 Coder 14B INT4** solo (apagando el modelo auxiliar), pero en sesiones encadenadas saltaba `CL_OUT_OF_RESOURCES` en OpenCL. El ganador indiscutible del día a día en 12 GB es **`qwen2.5-coder:7b` (`4.2 GB`)** arropado por las 11 herramientas de Go.

### Las 3 redes de seguridad contra bucles infinitos
1. **Parches tolerantes (`patch.go`):** soporta pequeñas variaciones de espaciado e inserciones limpias sin sobreescribir el archivo entero.
2. **Stagnation Breaker:** si el mismo error de compilación o test se repite dos rondas seguidas, corta el bucle en seco.
3. **Transacciones Git con rollback:** si no se alcanza el 100% en verde, el repositorio vuelve intacto a su estado inicial.

---

## 5. Stack Utilizado y Próximo Episodio

- **GPU:** Intel Arc B580 (12 GB VRAM)
- **Inferencia:** OpenVINO Model Server (`OVMS`) sirviendo `qwen2.5-coder:7b` INT4
- **Proxy + Validación en CPU:** `ovms-tool-proxy` (`:8001`, 0 MB VRAM extra)
- **IDE + Cliente MCP:** VS Code Web + `Continue.dev` + `gojig -serve-mcp`

En el **Episodio 06** abriremos la **Parte 2**: migración a `llama.cpp` con **Vulkan** en 12 GB de VRAM y evaluadores ligeros en CPU como **Ranger-Mini 0.6B**.

---

## Recursos

- 📂 **Servidor MCP y arnés determinista:** [github.com/equilibristofgo/gojig](https://github.com/equilibristofgo/gojig)
- 🧪 **Las 11 demos autocontenidas de Go:** [github.com/equilibristofgo/sandbox/tree/main/15_golang_tools](https://github.com/equilibristofgo/sandbox/tree/main/15_golang_tools)
- 📜 **Código de conducta de la comunidad:** [CODE_OF_CONDUCT.md](https://github.com/equilibristofgo/blog/blob/main/CODE_OF_CONDUCT.md)
