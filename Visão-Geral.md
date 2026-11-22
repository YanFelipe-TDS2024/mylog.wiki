
# Visão Geral

## O que é o MyLog?

O MyLog é um framework desenvolvido em PHP para facilitar o registro e a análise de acontecimentos em aplicações. Durante a execução de um sistema, diversas situações podem ocorrer, como operações realizadas com sucesso, avisos, erros ou falhas críticas. O framework permite registrar essas situações em arquivos organizados, facilitando o acompanhamento do funcionamento da aplicação e a identificação de possíveis problemas.

A ferramenta foi desenvolvida com foco na simplicidade e na reutilização, oferecendo uma estrutura que pode ser integrada a diferentes projetos PHP sem exigir a implementação de um sistema de logging próprio.

## Objetivo

O principal objetivo do MyLog é fornecer uma ferramenta centralizada para registrar informações de maneira padronizada e permitir a consulta desses registros posteriormente. Assim, desenvolvedores podem acompanhar o comportamento de suas aplicações, identificar erros e analisar acontecimentos ocorridos durante a execução do sistema.

## Funcionalidades

### Registro de logs

O framework permite registrar mensagens utilizando oito níveis de severidade, que indicam a importância ou gravidade de cada acontecimento:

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

Além dos métodos específicos para cada nível, o framework disponibiliza um método geral chamado `log()`, que permite informar diretamente o nível desejado.

### Registro de exceções

O MyLog também permite registrar exceções por meio do método `exception()`. Além da mensagem de erro, são armazenadas informações adicionais, como a classe da exceção, o arquivo, a linha em que ocorreu e o rastreamento da execução (*stack trace*).

### Armazenamento organizado

Os registros são armazenados em arquivos com extensão `.log`, utilizando o formato JSON. Cada registro contém quatro informações principais: data e horário, nível de severidade, mensagem e contexto adicional.

Os arquivos são organizados por data e recebem índices numéricos para identificar diferentes arquivos do mesmo dia. Isso permite manter os registros organizados e facilita sua localização.

### Rotação de arquivos

O framework possui um mecanismo de rotação automática. Quando o arquivo atual não possui espaço suficiente para receber um novo registro, ele é renomeado com um novo índice, e a gravação continua em outro arquivo.

O tamanho máximo dos arquivos pode ser definido durante a configuração do framework.

### Análise de registros

Além de registrar informações, o MyLog permite consultar os arquivos armazenados por meio de sua classe de análise. É possível filtrar os registros pelo nível de severidade ou por um intervalo de datas, facilitando a localização de acontecimentos específicos.

### Configuração

O framework permite configurar três propriedades principais:

- **Diretório:** local onde os arquivos de log serão armazenados.
- **Fuso horário:** referência utilizada para gerar as datas e horários dos registros.
- **Tamanho máximo:** limite de armazenamento permitido para cada arquivo.

## Tecnologias utilizadas

O MyLog foi desenvolvido utilizando PHP e recursos nativos da linguagem, como manipulação de arquivos, tratamento de exceções, conversão de dados para JSON e controle de acesso concorrente por meio de bloqueios de arquivos.
