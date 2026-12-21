# Zapatería · Guía de técnica · ARA 3253

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Arma un plan de sesión cronometrado paso a paso para practicar zapatería, con pausas.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Arma un plan de sesión cronometrado paso a paso para practicar zapatería, con pausas. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Las pausas cortas protegen manos, ojos y juicio mejor que la voluntad.
- Termina cada sesión escribiendo el primer paso de la siguiente.
- La técnica crece en repeticiones contables, no en horas estimadas.
- Si un paso siempre falla, divídelo antes de acelerar.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:32530> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Pasos de la sesión** = `8.0`
- **Minutos por paso** = `45.0`
- **Pausa entre pasos (min)** = `10.0`
- **Sesiones planificadas** = `3.0`

Salidas:

- **Minutos por sesión**: `430.0`
- **Horas totales de práctica**: `21.5`
- **Trabajo enfocado (min/sesión)**: `360.0`
- **Parte de pausa (%)**: `16.28`

```console
$ ./bin/ara3253 demo
Shoemaking Technique Coach
{"agent": "ara3253", "name": "Shoemaking Technique Coach", "inputs": [8.0, 45.0, 10.0, 3.0], "result": [430.0, 21.5, 360.0, 16.28]}
$ ./bin/ara3253 calculate 8.0 45.0 10.0 3.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3253","port":32530}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda de planificación, no sustituye la experiencia de taller: rendimientos, pérdidas y precios son tus entradas, y el material real varía. Verifica las cifras críticas con una pieza de prueba antes de comprometer material caro. La moneda no tiene unidad: usa la tuya.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
