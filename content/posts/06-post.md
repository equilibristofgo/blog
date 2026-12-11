---
title: "Sesión 06: Cómo Meter un Agente IA Local en Código Legacy (555 Errores → 0 Deuda)"
date: 2026-12-11T19:00:00+01:00
draft: false
---

![Cómo Meter un Agente IA Local en Código Legacy (555 Errores → 0 Deuda)](/blog/images/06-post/miniatura_video6_1280x720.png)

> 🎬 **Vídeo del episodio en YouTube:** [Cómo Meter un Agente IA Local en Código Legacy (555 Errores → 0 Deuda)](https://youtu.be/fkZylg2VsLQ)  
> 📦 **Código oficial de `gojig` (Apache-2.0):** [github.com/equilibristofgo/gojig](https://github.com/equilibristofgo/gojig)  
> 🎯 **Repositorio *legacy* auditado en vivo:** [github.com/TwiN/gatus](https://github.com/TwiN/gatus) (224 archivos `.go`, 51.000 LOC, 1.712 commits)

En la [Sesión 05](https://equilibristofgo.github.io/blog/posts/05-post/) demostramos que un modelo local en 12 GB de VRAM puede escribir Go sin alucinar cuando lo rodeas de un arnés determinista MCP (`gojig`).

Pero en el mundo real casi nunca empiezas en un sandbox limpio de 3 archivos. En esta **Sesión 06 (Parte 2)** soltamos `gojig` sobre un proyecto Go real de producción con 7 años de historia y **555 incidencias heredadas**, manteniendo nuestro límite estricto de **12 GB de VRAM (Intel Arc B580)**.

---

## 1. Cara a Cara en 12 GB: `llama.cpp` + Vulkan vs. OpenVINO `2026.5`

En el episodio anterior necesitábamos `ovms-tool-proxy` porque `Qwen 2.5 Coder 7B` devolvía las llamadas a herramientas como texto plano. Al dar el salto a **`Qwen3.5-9B`** (con soporte nativo de *tool calling* en XML), medimos los dos motores en la misma Intel Arc B580:

![Cara a cara llama.cpp Vulkan vs OVMS 2026.5](/blog/images/06-post/slide_01_vulkan_vs_ovms_1080p.png)

- **`OVMS 2026.5.0` (`OpenVINO/Qwen3.5-9B-int4-ov`):** incluye los grafos del *Visual Language Model* completo sobre OpenCL; incluso acotando `--cache_size 3`, rompe al arrancar con `[GPU] clFinish, error code: -5 CL_OUT_OF_RESOURCES` (`Exit 139`).
- **`llama.cpp` + Vulkan (`Qwen3.5-9B-Q4_K_M`, 5,3 GB, solo texto):** arranca en 14 s con un único comando (`make up-qwen35-9b`), corre 100% en GPU (`-ngl 99 -fa on -ctk q8_0 -ctv q8_0 --jinja --reasoning-budget 0`), entrega **114 tok/s prompt / 23 tok/s gen** y emite **`finish_reason: "tool_calls"` nativo**. **Adiós `ovms-tool-proxy`.**

---

## 2. Búsqueda Quirúrgica en 3 Niveles (0 Tokens, 0 MB VRAM)

En 51.000 líneas de Go no puedes inyectar el repo entero a la KV-cache. `gojig` filtra primero en Go puro:

![Búsqueda en 3 niveles sobre TwiN/gatus](/blog/images/06-post/slide_02_busqueda_3_niveles_1080p.png)

1. **Nivel 0 (`go_search_relative_code`):** BM25 + trigramas + AST localizan los 5 símbolos relevantes de `AlertProvider` sin leer los 224 archivos.
2. **Nivel 1 (`go_discover_package`):** descubre librerías open-source filtrando licencias permisivas (`MIT`, `Apache-2.0`, `BSD`).
3. **Nivel 2 (`go_inspect_package`):** extrae firmas reales del AST de dependencias externas (`github.com/TwiN/logr v0.3.1`, `github.com/gofiber/fiber/v2`) para que el modelo nunca alucine métodos inexistentes.

*(Al pasar de sandboxes a 224 archivos también endurecimos el harness con tope de **6 KB** en contratos hermanos, guardrail de interfaces acotado estrictamente a archivos editados y `MaxTokens: 4096`).*

---

## 3. Calibre de Precisión: «Git Propone, el Humano Decide» (`go_mine_conventions`)

En **0,22 segundos**, `go_mine_conventions` cruza `go/parser` con **1.712 commits** de `TwiN/gatus`:

![Minería Git y AST en TwiN/gatus](/blog/images/06-post/slide_03_mineria_git_1080p.png)

- **Hallazgo estrella (confianza `0.90`):** **210 usos** de `github.com/TwiN/logr` frente a **1 único `log.Printf` olvidado** en `watchdog/alerting.go:57` (justo 7 líneas debajo de un `logr.Infof`), generando automáticamente la regla `.clef/mined_conventions.go` con **`Canonical example: storage/store/sql/sql.go`**.

---

## 4. Campo Minado Legacy: *Shrinking Baseline* (`555 → 550`) y Reglas a Deuda `0`

Al activar nuestro perfil comunitario embebido de **`golangci-lint v2.16`** (sin `.golangci.yml` propio en `gatus`), saltan **555 violaciones heredadas**.

![Shrinking Baseline y promoción de reglas](/blog/images/06-post/slide_04_shrinking_baseline_1080p.png)

Con **`go_baseline_snapshot`** las congelamos en `.clef/baseline.json` usando huellas sintácticas inmunes a cambios de línea:
- **Lint acotado al paquete tocado (`./watchdog`):** **628 ms** frente a **25,6 s** del repo completo (**~40× más rápido**).
- **Cierre del círculo — Deuda a `0` → Reglas promovidas:**
  - **`structured_logging`: `1 → 0`** (migrado `watchdog/alerting.go:57` a `logr.Infof`, `go test -race ./watchdog` en verde).
  - **`nilerr`: `5 → 0`** (corregidas las 5 incidencias, incluido un bug real en `storage/store/sql/sql.go:557` que tragaba errores de BBDD en lugar de comprobar `sql.ErrNoRows`).
  - El baseline encogió automáticamente de **`555 → 550`** y ambas reglas quedaron promovidas a obligatorias sin excepciones.

---

## 5. Corte Limpio en Vivo: `GET /api/v1/summary`

Ya bajo las reglas promovidas a deuda cero, añadimos una feature real en `api/summary.go` + `api/api.go` (`GET /api/v1/summary`) con `TestEndpointSummary`, pasando `go test -race ./api` (1,28 s) y respondiendo en vivo al arrancar `Gatus`:

![Feature real GET /api/v1/summary + HUD](/blog/images/06-post/slide_05_acto5_summary_hud_1080p.png)

```json
GET http://127.0.0.1:8089/api/v1/summary -> HTTP 200
{"total":1,"healthy":1,"unhealthy":0,"status":"UP"}
```

---

## 6. Experimento A/B (`traces.jsonl`) y Próximo Episodio

Medimos sobre `Qwen3.5-9B` (Vulkan) si conviene inyectar las reglas `ruleguard` en el prompt inicial:

![Experimento A/B con traces.jsonl](/blog/images/06-post/slide_06_ab_benchmark_1080p.png)

- **`zero-token`:** 3.294 tokens totales (2.327 prompt) · 46,7 s
- **`one-liner`:** 3.539 tokens (+245 prompt) · **45,8 s**
- **`full-dsl`:** 4.052 tokens (+694 prompt, **+23% gasto**) · 51,2 s

En el **Episodio 07** convertiremos arreglos reales verificados como los de hoy en un **generador automático de Pull Requests Open-Source (`go_prepare_pr`)** con confirmación humana (cero *AI slop*), y abriremos la **Parte 3**: OpenAPI Contract-First (`oapi-codegen` + `kin-openapi`), `sqlc` y documentación viva (`llms.txt` + ADRs).
