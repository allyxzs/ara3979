# Guía de Cuentas Compartidas · ARA 3979

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Cuentas Compartidas logo">

**Guía interactiva de cuentas compartidas del hogar con ejemplos calculados, trampas comunes y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de cuentas compartidas del hogar con ejemplos calculados, trampas comunes y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Los ejemplos calculados muestran cada paso: cambia un número por vez y observa el resultado.
- Trampa común: un cargo fijo mensual bajo puede comerse en silencio la parte de intereses del ejemplo.
- Interés compuesto versus simple es toda la lección: compara las dos salidas.
- Las preguntas frecuentes aquí son educativas, nunca una recomendación para tu caso.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:39790> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Valor del ejemplo calculado** = `1000.0`
- **Tasa mensual del ejemplo (%)** = `0.42`
- **Meses en el ejemplo** = `12.0`
- **Cargo fijo mensual del ejemplo** = `10.0`

Salidas:

- **Valor final del ejemplo (compuesto)**: `1051.58`
- **Parte de intereses del ejemplo**: `51.58`
- **Cargos fijos en el ejemplo**: `120.0`
- **Comparación con interés simple**: `1050.4`

```console
$ ./bin/ara3979 demo
Shared Bills Guide
{"agent": "ara3979", "name": "Shared Bills Guide", "inputs": [1000.0, 0.42, 12.0, 10.0], "result": [1051.58, 51.58, 120.0, 1050.4]}
$ ./bin/ara3979 calculate 1000.0 0.42 12.0 10.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3979","port":39790}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números financieros nunca salen de esta máquina; la exportación e importación son archivos JSON locales que tú controlas.

## Límites honestos

Herramienta educativa de organización solamente: sin recomendación financiera personalizada, sin conectar cuenta bancaria, sin promesa de retorno y sin recomendación de producto, inversión, préstamo, impuesto o seguro para tu caso. Cada número lo escribes tú, las tasas son supuestos que eliges y los escenarios son aritmética, no previsión. Las decisiones reales piden tu propia investigación y, cuando importa, un profesional cualificado y fuentes oficiales (extractos, contratos, hacienda, aseguradora).

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso financiero verificado a mano, variante, validación, límites educativos en los tres idiomas, exportación/importación locales, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, textos alternativos - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (39xx · Personal Finance & Everyday Economy).
