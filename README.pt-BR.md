# Afiação de ferramentas · Estimador de lote · ARA 3286

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estima rendimento, perdas e material por peça acabada num lote de afiação de ferramentas.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Estima rendimento, perdas e material por peça acabada num lote de afiação de ferramentas. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- O lote esconde as perdas até o fim; inclua no preço desde o início.
- Meça a perda real por três lotes, depois confie no seu número.
- Material por peça é o número que decide se o preço fecha.
- Segundas e amostras não são perda se tiverem destino planejado.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:32860> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Material no lote (stones)** = `10.0`
- **Peças acabadas por unidade** = `60.0`
- **Taxa de perda (%)** = `3.0`
- **Preço por unidade de pedra abrasiva** = `24.0`

Saídas:

- **Peças acabadas**: `582.0`
- **Material por peça**: `0.02`
- **Custo de material por peça**: `0.41`
- **Peças perdidas**: `18.0`

```console
$ ./bin/ara3286 demo
Tool Sharpening Batch Estimator
{"agent": "ara3286", "name": "Tool Sharpening Batch Estimator", "inputs": [10.0, 60.0, 3.0, 24.0], "result": [582.0, 0.02, 0.41, 18.0]}
$ ./bin/ara3286 calculate 10.0 60.0 3.0 24.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3286","port":32860}` |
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
