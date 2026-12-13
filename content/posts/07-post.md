---
title: "Sesión 07: Documentación Viva, OpenAPI y Qwen 3.5 9B Local — Cierre de gojig MCP"
date: 2026-12-13T21:00:00+01:00
draft: false
---

![Documentación Viva, OpenAPI y Qwen 3.5 9B Local: Cierre de gojig MCP](/blog/images/07-post/miniatura_video7_1280x720.jpg)

> 🎬 **Vídeo del episodio en YouTube:** [Documentación Viva, OpenAPI y Qwen 3.5 9B Local: Cierre de gojig MCP](https://youtu.be/YVqDe9m93m4)  
> 📦 **Código oficial de `gojig` (Apache-2.0):** [github.com/equilibristofgo/gojig](https://github.com/equilibristofgo/gojig)  
> 📡 **Inspector HTML interactivo con TODOS los prompts, respuestas y trazas reales del proxy y MCP:** [Abrir inspector interactivo en el navegador](/blog/demos/07-post/proxy_mcp_inspector.html) · [Ver archivo oficial en `sandboxes/10_sagas/proxy_mcp_inspector.html` (GitHub)](https://github.com/equilibristofgo/gojig/blob/main/sandboxes/10_sagas/proxy_mcp_inspector.html)

En la [Sesión 05](https://equilibristofgo.github.io/blog/posts/05-post/) demostramos los 11 guardarraíles deterministas de Go vía MCP y en la [Sesión 06](https://equilibristofgo.github.io/blog/posts/06-post/) soltamos `gojig` sobre 51.000 líneas de código *legacy* (`TwiN/gatus`).

En esta **Sesión 07 (Cierre de la trilogía)** resolvemos el último bloque: **transparencia total del harness**, **documentación viva con mecanismo reverso en Antora**, **contratos estrictos (OpenAPI + AsyncAPI/MQTT + SQL)** y una prueba de fuego **100% real y sin maquillaje** donde únicamente **`Qwen 3.5 9B` en local (12 GB VRAM)** construye un orquestador de Sagas guiado por preguntas humanas en Continue.dev.

---

## 1. Abrir la Caja Negra (`go_explain_harness`) y el Doble Candado Anti-Drift

Al acumular más de 20 guardarraíles aparece la paradoja de automatizar demasiado bien: pierdes de vista qué se está ejecutando realmente.

![Dashboard HTML autocontenido generado a 0 tokens](/blog/images/07-post/cap_harness_html.png)

- **`go_explain_harness` (`-explain-format=html|markdown|compact|json|mermaid`):** sondea en vivo binarios en `PATH`, preset de `golangci-lint`, reglas `.clef/*.go`, `.clef/baseline.json`, targets de `Fuzz*`/`Benchmark*` y genera un dashboard autocontenido a **0 tokens**.
- **Doble Candado (*dogfooding*):** reglas AST propias impiden añadir una herramienta o guardarraíl sin explicación/ejemplos, y `TestMCPServerToolCatalogParity` + `TestCLIFlagsDocumentedInHelp` rompen el CI si el servidor MCP, el catálogo de introspección y la ayuda del CLI dejan de coincidir 1 a 1.

---

## 2. Documentación Viva con Mecanismo Reverso en Antora (10 Sandboxes)

En lugar de pedir al LLM que documente un repositorio a ciegas, **invertimos el control (`MCP → LLM`)**:

1. **`go_doc_next_slice` (0 tokens):** analiza el AST, ordena los paquetes topológicamente de hoja a raíz y detecta *traits* reales (`interface`, `errors`, `concurrency`, `http_routes`, `benchmarks`, `doc_comment_coverage`, etc.), formulando preguntas concretas para **un único paquete acotado**.
2. **`go_doc_commit_slice`:** ejecuta un **dead-symbol check** (si el modelo alucina un símbolo inexistente, rechaza el guardado) y calcula el hash AST en `.clef/doc_state.json`.
3. **Doble audiencia sin drift:** separa hechos deterministas (`partials/*-facts.adoc` con cobertura `-coverpkg=./...` y enlaces directos a GitHub `#L<línea>`) de la narrativa verificada (`pages/*.adoc`), genera automáticamente **ADRs ejecutables (`rules.adoc`)** a partir de `.clef/*.go`, **glosarios nativos `[glossary]`** y un `.clef/repo-map.md` compacto para otros LLMs.

![Portal Antora compilado con Executable ADRs y buscador Lunr](/blog/images/07-post/cap_antora_08_rules.png)

![Glosario de dominio Antora en 10_sagas](/blog/images/07-post/cap_antora_10_glossary.png)

Además, `go_search_relative_code` unifica la búsqueda sobre **código + documentación viva + glosario**, y `-doc-module` permite inyectar una sección técnica en portales Antora ya existentes sin pisar contenido previo.

---

## 3. Prueba en Vivo `10_sagas`: Solo `Qwen 3.5 9B` (12 GB VRAM) + Preguntas Humanas

Para evitar demos de juguete, partimos de un workspace limpio (`/tmp/demo_10_sagas`) únicamente con los contratos (`openapi.yaml`, `asyncapi.yaml`, `sql/schema.sql`, `sql/queries.sql` y las paredes `.clef/arch_hexagonal.go` + `.clef/contract_first.go`) y dejamos que **solo `qwen3.5:9b`** escribiera el código dentro de VS Code Web + Continue.dev, capturando cada intercambio real en `ovms-tool-proxy` (`-log-bodies`) y `MCP_WIRE_LOG`.

> 🔍 **Explora todos los prompts exactos, respuestas de Qwen, latencias, tokens y tramas JSON-RPC 2.0 reales:**  
> - 👉 **[Abrir Inspector HTML interactivo (Pasos 1 → 7)](/blog/demos/07-post/proxy_mcp_inspector.html)**  
> - 👉 **[Ver `sandboxes/10_sagas/proxy_mcp_inspector.html` en GitHub](https://github.com/equilibristofgo/gojig/blob/main/sandboxes/10_sagas/proxy_mcp_inspector.html)**

### Qué pasó paso a paso (sin maquillar nada)

1. **Paso 1 — Sin guardarraíles:** con un prompt natural pidiendo implementar `HandleCreateOrder`, `qwen3.5:9b` metió `*sql.DB` directo en `handler/`, alucinó un import inexistente `"your-repo/db"`, inventó columnas SQL que no existían en `sql/schema.sql` y dejó `db: nil` en `RegisterRoutes`.

![Paso 1 en vivo: Qwen 3.5 9B sin guardarraíles](/blog/images/07-post/clip_10_sagas_continue_pass1_1080p.png)

2. **Paso 1b — Rollback automático por contrato:** al activar `gojig`, `ruleguard` cazó `openapiFirstRoutes` en `mux.HandleFunc` y abortó con rollback transaccional en Git.
3. **Paso 2 — Primera pregunta humana (contratos primero):** al pedirle leer `openapi.yaml`, `asyncapi.yaml`, `sql/schema.sql` y `.clef/arch_hexagonal.go` antes de tocar el handler, Qwen clavó `domain/saga.go` puro a la primera (solo `import "time"`, puertos `SagaStore` y `EventBus`, y los 6 comandos/eventos MQTT) pasando `go_audit_contracts`.
4. **Paso 3 → 4c — Lo bueno: bucle autónomo de 4 rondas:** tras limpiar `handler/order_handler.go` (sin `*sql.DB` ni SQL crudo), Qwen encadenó él solo **4 llamadas consecutivas** a `go_verify_and_autofix` (`id=2 → 3 → 4 → 5`) hasta obtener `Clean: true` (`go build`, `go vet` y `ruleguard` en verde).

![Paso 4c: 4 rondas autónomas de auto-corrección hasta Clean: true](/blog/images/07-post/clip_10_sagas_step4c_compile_green_1080p.png)

5. **Paso 5 → 6a — Revisión humana + `go vet` real:** compilar no garantiza lógica correcta; como humano detectamos un método `publish()` vacío y un `select` moneda-al-aire, y al rehacer el orquestador con puertos reales `go vet` cazó en vivo el bug clásico de Go `string(req.AmountCents)` (convierte `int64` a runa Unicode). En Paso 6a Qwen cerró un `service/orchestrator.go` de 89 líneas limpio con canales buffered suscritos antes de publicar (`Clean: true` + `go_audit_contracts` PASS).
6. **Paso 6b → 6c — Deadlock real de `sync.Mutex` → `-race` PASS:** al escribir los tests unitarios de camino feliz (`COMPLETED`) y compensación (`COMPENSATED`), `fakeEventBus.Publish` bloqueó el mutex con `defer f.mu.Unlock()` llamando dentro a `invokeHandlers` (que volvía a hacer `f.mu.Lock()`). Al señalarle el deadlock, Qwen lo corrigió en **54,8 s** pasando `TestStartSaga_Completed` y `TestStartSaga_PaymentFailedCompensates` con `-race`.

![Paso 6c: Deadlock de sync.Mutex resuelto -> go test -race PASS](/blog/images/07-post/clip_10_sagas_step6c_deadlock_fixed_green_1080p.png)

*(Nota documentada en el `README.md` de `gojig`: con `llama.cpp` + `qwen3.5:9b` ya **no necesitas `ovms-tool-proxy`** en el día a día; solo se activa cuando quieres grabar trazas completas con `-trace-file -log-bodies` o dar soporte a servidores OVMS antiguos.)*

---

## 4. Balance Honesto en 12 GB VRAM → Mejoras `gojig` v2 (Prueba A/B en Vivo)

La sesión real nos mostró **4 dolores concretos** de operar un 9B en 12 GB VRAM y los resolvimos directamente en `gojig`:

| Problema real observado en v1 | Solución implementada en `gojig` v2 | Impacto medido en vivo (A/B) |
| :--- | :--- | :--- |
| 31 schemas (21 MCP + 10/12 IDE) quemaban **5.762 tokens** antes de saludar | Fases dinámicas **`-mcp-phase` / `go_set_phase`** + **`go_guide(intent)`** en español natural + `notifications/tools/list_changed` + 4 MCP Prompts | **31 → 18 tools**, **`5.762 → 4.139 tokens`** (−1.623 tok/turno, **−64,5% schemas MCP**) |
| `llama-server` dividía `-c 16384` entre slots paralelos (`500 Context exceeded` a 8k) | `-np 1` + healthcheck `:8081/health` en `docker-compose.yml` | **16.384 tokens reales** para el slot activo (0 MB VRAM extra) |
| Qwen repetía `read_file` enteros en cada fallo inflando el historial | Respuestas HATEOAS en `go_verify_and_autofix`: **`SNIPPET ±5 líneas`** con marcadores `>>` + `STATUS:` + `NEXT_STEP:` | **0 llamadas a `read_file`** en toda la sesión de corrección |
| Atajos de 9B (`publish() {}` vacío, `_, _ = fn(...)`) y deadlocks colgando Continue 60 s | **`.clef/anti_stubs.go`** (`noEmptyProdMethod`, `noSwallowedMultiAssign`) + `go test -race -timeout 20s` (junto a `gremlins`) | Ambos atajos cazados a **0 tokens** y resueltos en **45,6 s** (`5.985 tok` tras 6 turnos) |

![Prueba A/B v2 en vivo: 4.139 tokens iniciales, 0 read_file y STATUS: PASS en 45.6s](/blog/images/07-post/clip_10_sagas_step7_v2_ab_proof_1080p.png)

---

## 5. ¿Y fuera de Go? Java/Spring y React/TypeScript

El patrón neuro-simbólico es 100% agnóstico al lenguaje; solo cambias el motor determinista detrás del MCP:
- **Java / Spring:** Eclipse JDT LS + **ArchUnit** (paredes hexagonales) + OpenAPI Generator + **jOOQ** + **PITest** + JaCoCo.
- **React / TypeScript:** `tsc` + ESLint/Biome + `dependency-cruiser` + Orval/Zod + **Stryker** + Vitest.
- **Reutilizable al 100%:** mecanismo reverso de documentación viva en Antora, *Shrinking Baseline*, `Canonical example`, fases dinámicas MCP y puerta `prepare_pr` con firma humana obligatoria.

Con **21 tools MCP**, **11 playbooks**, **23 guardarraíles** y **10 sandboxes vivos en Antora**, cerramos la trilogía de `gojig` con una conclusión clara: programar bien con IA local en hardware doméstico no va de prompts interminables, sino de **buenas preguntas humanas, contratos estrictos, guardarraíles deterministas y transparencia total**.
