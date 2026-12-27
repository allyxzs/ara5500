# 🏞️ ARA 5500 · Planejador · Rios Urbanos

[![CI](https://github.com/allyxzs/ara5500/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5500/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5500/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5500/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5500/)

## Sobre
Agent local-first e trilíngue para **Rios Urbanos** no papel de **Planejador**. Planeje tarefas, prazos, orçamento e contagem regressiva.

- 🏞️ Fundamentos de rios urbanos
- 🏞️ Plano semanal de rios urbanos
- 🏞️ Checklist de rios urbanos
- 🏞️ Notas de rios urbanos

## Print
![ARA 5500 screenshot](docs/screenshot.png)

## Demonstração
![ARA 5500 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador.

## Privacidade e limites
Tudo roda localmente: os dados ficam no seu navegador (localStorage), sem contas e sem rastreamento. Ferramenta educativa: orientações gerais, sem substituir órgãos oficiais e profissionais.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara5500.cr` with specs in `spec/ara5500_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
