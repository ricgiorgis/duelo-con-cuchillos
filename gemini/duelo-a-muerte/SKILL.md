---
name: duelo-a-muerte
description: "Contraste de nueve respuestas y tres jueces mediante expediente común. Solo invocar explícitamente; no activar automáticamente."
---

# Duelo a Muerte para Gemini

En Gemini Apps, crea una Gem con estas instrucciones o copia el texto al chat y solicita explícitamente el duelo. No supongas que elegir una Gem da acceso a archivos locales, terminal, subagentes o diferentes modelos. En Gemini CLI verifica si hay agentes, sus capacidades y modelos disponibles antes de elegir modo. Mantén esta skill fuera de los directorios de descubrimiento automático si quieres invocación estrictamente puntual; no la instales automáticamente. La documentación de Agent Skills está en https://geminicli.com/docs/cli/skills/ .

# Duelo a muerte / Knife duel — protocolo de contraste

Este es un método de evaluación de respuestas de IA, no una actividad física. Solo se ejecuta cuando el usuario pide expresamente «duelo», «duelo a muerte», «knife duel» o invoca esta skill. Si un tema complejo amerita contraste, ofrece la opción una sola vez y espera un sí. No lances 31 trabajos, no habilites servicios de pago y no cambies archivos externos sin permiso.

## Capacidad y modo de ejecución

Antes de empezar, verifica herramientas realmente habilitadas:
- **Completo:** subagentes independientes con tres modelos distintos disponibles y autorizados, más un lugar compartido para resultados. Usa sus nombres reales, de menor a mayor capacidad. Costo: 31 llamadas/roles (1+9+9+9+3, más reintentos limitados).
- **Esfuerzo:** subagentes de un modelo con niveles de razonamiento realmente configurables. Usa bajo/medio/alto y dilo. Si no puedes escoger niveles, no los simules; usa agentes de un mismo modelo con tres repeticiones por enfoque, etiquetando esa limitación.
- **Manual independiente:** sin orquestación pero con chats separados, entrega lotes de briefs reutilizables y deja que el usuario lleve las respuestas; jueces en chats nuevos sin identidad de autores. No inventes que abriste chats o que hay automatización.
- **Solo:** si únicamente existe un contexto, ofrece un contraste secuencial simulado y pide permiso antes. No se trata de nueve modelos, ni de jueces realmente ciegos ni de ejecuciones independientes. No construyas un marcador falso de rendimiento de modelos.

El orquestador no escribe propuestas, ataques ni puntuaciones en modo completo. Informa en una línea el modo y sus límites. No uses el método para consultas rápidas, asuntos urgentes o apoyo emocional.

## Flujo independiente (si autorizado)

1. **Tarea congelada:** conserva pedido literal, restricciones, contexto compartible y criterios de éxito. No añadas tu conclusión al brief. Si hay una respuesta previa rechazada, guárdala sin editar como baseline.
2. **Investigación: 1 rol.** Expediente común: hechos con URL o archivo, fecha y confianza; contradicciones; incógnitas; restricciones. Sin recomendación. Prioriza fuentes primarias y no reveles datos de otros contextos sin permiso.
3. **Respuestas: 9 roles.** Matriz P práctico, T técnico, S escéptico por tres modelos/niveles. d1–d3 primer modelo (P/T/S), d4–d6 segundo, d7–d9 tercero. Cada respuesta debe ser útil, verificable y completa. Marca `[ASSUMPTION]` si una afirmación material no está comprobada; como máximo tres búsquedas adicionales por rol. Los cambios propuestos son diffs/drafts, no ejecuciones.
4. **Ataques: 9 roles.** Grupos cruzados: d1/d5/d9, d2/d6/d7, d3/d4/d8. Cada rol critica a sus otros dos con una evidencia concreta y remedio: WRONG, UNSUPPORTED, IMPRACTICAL, MISSING, BREAKS. No ataques a la persona, ni por estilo.
5. **Revisión: 9 roles.** Una revisión por d; concede y corrige o rebate con evidencia. No hay rondas infinitas.
6. **Juicio: 3 roles independientes.** Baraja las nueve respuestas revisadas A–I y, si hay baseline, A–J. Oculta modelo, enfoque y autor; cada juez recibe el mismo expediente y las respuestas completas sin ataques o identidad. Cada criterio 0–10: utilidad práctica 30%, evidencia 25%, corrección 20%, completitud 15%, claridad 10%. Pide notas verificables, top 3 y bandera fatal solo cuando un fallo demostrado vuelve inutilizable la respuesta. Si dos jueces independientes marcan fatal, excluye del triunfo. Suma puntuaciones ponderadas de los jueces válidos; no inventes las ausentes, reporta empates y jueces faltantes.

Resultado: respuesta ganadora completa, 2–4 razones derivadas de los jueces, disenso, tabla modelo × enfoque cuando exista independencia real, rango del baseline y archivo/registro si existe. No es prueba de verdad. Si el ganador propone actuar, espera autorización separada. Si el usuario pide parar, detén la ejecución.

## Con Python y acceso real a archivos

Usa el script canónico de este repo, `scripts/duel.py` incluido en las versiones CLI (mismo código que ChatGPT). Copia a un directorio de trabajo permitido; escribe `duel-task.md` y baseline opcional. Corre:

```
python3 duel.py init --task duel-task.md --models <rapido>,<equilibrado>,<fuerte> [--baseline duel-baseline.md]
python3 duel.py next
python3 duel.py status
python3 duel.py tally
```

`next` imprime el rol, el modelo y brief de la fase. Lanza solo los JOB reales disponibles, respetando concurrencia y autorizaciones. Pasa el prompt verbatim y resultados a la ruta de salida indicada; no hagas que todos vean identidad de competidores. Si un rol no entrega, usa el control de reintentos canónico. Si no hay Python o filesystem, sigue el protocolo con briefs en texto, usando identificadores y el mismo criterio; no finjas que se ejecutó el script.

## Proveniencia

Adaptación del proyecto MIT Duelo con cuchillos de Rik Giorgis: https://github.com/ricgiorgis/duelo-con-cuchillos . Los nombres de modelos y roles son parámetros del entorno actual. La arquitectura y el script originales permanecen sin cambios.
