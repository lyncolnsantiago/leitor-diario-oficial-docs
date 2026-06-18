# 01 — Visão Geral do Sistema

## Objetivo

O **Leitor Diário Oficial** é um sistema interno criado para automatizar a coleta, leitura, filtragem e organização de publicações de interesse no Diário Oficial da Prefeitura de São Paulo.

A necessidade surgiu porque a busca manual por publicações relevantes consome tempo, exige atenção constante e pode deixar passar informações importantes. O sistema busca acelerar esse processo, apoiar a rotina interna e gerar relatórios mais organizados.

## Uso interno

O sistema é destinado a uso interno. Ele não precisa ser publicado na web, nem disponibilizado como portal público.

As decisões técnicas devem priorizar:

- execução local ou em ambiente interno;
- simplicidade operacional;
- segurança;
- facilidade de manutenção;
- clareza nos filtros;
- geração de relatórios úteis;
- automação diária quando necessário.

## Problema atual

O sistema já consegue localizar publicações relevantes, mas ainda pode retornar publicações que não são de interesse da equipe.

Esse comportamento é esperado em uma fase de amadurecimento dos filtros. A prioridade atual é reduzir os **falsos positivos** sem criar **falsos negativos**.

## Conceitos centrais

### Publicação relevante

Publicação que possui relação direta ou indireta com os assuntos acompanhados pela equipe, especialmente temas ligados a RH, CGP, DGP, SGM, atos de pessoal, eventos funcionais e rotinas administrativas de interesse.

### Falso positivo

Publicação capturada pelo sistema, mas que não possui interesse real para a equipe.

### Falso negativo

Publicação que deveria ter sido capturada pelo sistema, mas não apareceu no resultado. Esse caso deve ser evitado com atenção, pois pode fazer a equipe perder uma publicação importante.

## Papel do agente

O agente especializado deve atuar como um assistente técnico e funcional para o sistema, ajudando a:

- explicar o funcionamento geral;
- orientar melhorias no código;
- sugerir ajustes de filtro;
- analisar publicações irrelevantes;
- documentar decisões;
- criar critérios de triagem;
- apoiar testes e validação.

O agente não deve substituir a validação humana sobre a relevância administrativa de uma publicação.
