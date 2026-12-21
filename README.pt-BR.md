# Sapataria · Guia de técnica · ARA 3253

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Monta um plano de sessão cronometrado passo a passo para praticar sapataria, com pausas.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Monta um plano de sessão cronometrado passo a passo para praticar sapataria, com pausas. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Pausas curtas protegem mãos, olhos e julgamento melhor que força de vontade.
- Termine cada sessão escrevendo o primeiro passo da próxima.
- Técnica cresce em repetições contáveis, não em horas estimadas.
- Se um passo sempre falha, divida em dois antes de acelerar.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:32530> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Passos da sessão** = `8.0`
- **Minutos por passo** = `45.0`
- **Pausa entre passos (min)** = `10.0`
- **Sessões planejadas** = `3.0`

Saídas:

- **Minutos por sessão**: `430.0`
- **Horas totais de prática**: `21.5`
- **Trabalho focado (min/sessão)**: `360.0`
- **Parcela de pausa (%)**: `16.28`

```console
$ ./bin/ara3253 demo
Shoemaking Technique Coach
{"agent": "ara3253", "name": "Shoemaking Technique Coach", "inputs": [8.0, 45.0, 10.0, 3.0], "result": [430.0, 21.5, 360.0, 16.28]}
$ ./bin/ara3253 calculate 8.0 45.0 10.0 3.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3253","port":32530}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

É um auxílio de planejamento, não substitui a experiência de bancada: rendimentos, perdas e preços são suas entradas, e material real varia. Confira números críticos numa peça de teste antes de comprometer estoque caro. A moeda é sem unidade — use a sua.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
