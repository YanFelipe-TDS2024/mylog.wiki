
---
title: Visão Geral
---

# Visão Geral

## O que é o MyLog?

O MyLog é um framework desenvolvido em PHP para facilitar o registro e a análise de acontecimentos em aplicações.

Durante a execução de um sistema, diversas situações podem ocorrer, como operações realizadas com sucesso, avisos, erros ou falhas críticas. O MyLog permite registrar essas situações em arquivos organizados, facilitando o acompanhamento e a identificação de problemas.

O framework foi desenvolvido com foco na simplicidade, reutilização de código e separação de responsabilidades.

## Objetivo

O principal objetivo do MyLog é fornecer uma ferramenta que permita registrar informações de maneira padronizada e analisar esses registros posteriormente.

Dessa forma, desenvolvedores podem acompanhar o comportamento de suas aplicações e identificar situações que precisam de atenção.

## Funcionalidades

### Registro de logs

O framework permite registrar mensagens utilizando diferentes níveis de severidade:

| Nível | Descrição |
|---|---|
| DEBUG | Informações detalhadas para depuração. |
| INFO | Informações gerais sobre a execução. |
| NOTICE | Situações importantes que merecem atenção. |
| WARNING | Avisos sobre possíveis problemas. |
| ERROR | Erros ocorridos durante a execução. |
| CRITICAL | Problemas graves que comprometem funcionalidades. |
| ALERT | Situações que exigem atenção imediata. |
| EMERGENCY | Situações extremamente críticas. |

### Armazenamento organizado

Os registros são armazenados em arquivos `.log`, utilizando o formato JSON.

Os arquivos são organizados por data, facilitando a localização dos registros de determinado dia.

### Análise de registros

Além de registrar informações, o MyLog permite consultar os registros armazenados.

É possível filtrar os logs por nível de severidade ou por um intervalo de datas.

### Configuração

O framework permite configurar:

- Diretório de armazenamento dos logs.
- Fuso horário utilizado nos registros.
- Tamanho máximo permitido para os arquivos.

## Tecnologias utilizadas

O MyLog foi desenvolvido utilizando PHP e recursos nativos da linguagem, como manipulação de arquivos, tratamento de exceções, JSON e controle de acesso concorrente.