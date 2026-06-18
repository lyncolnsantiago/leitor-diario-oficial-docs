# 04 — Guia de Análise de Falsos Positivos

## Objetivo

Este guia orienta a investigação de publicações que apareceram no relatório, mas não são de interesse da equipe.

## Pergunta principal

Quando uma publicação irrelevante aparece, a pergunta central é:

> Por qual regra essa publicação entrou no resultado?

## Ordem recomendada de análise

1. Identificar a publicação indesejada.
2. Verificar veículo, órgão, unidade e série.
3. Ler o conteúdo textual da publicação.
4. Identificar palavras-chave ou padrões que podem ter causado a captura.
5. Verificar se a publicação veio por filtro configurado.
6. Verificar se ela entrou por referência textual a CGP, DGP, SGM ou RH.
7. Verificar se foi classificada por algum extrator especializado.
8. Avaliar se existe publicação semelhante que deve continuar sendo capturada.
9. Definir o menor ajuste possível para reduzir o falso positivo.
10. Testar a alteração com casos reais anteriores.

## Possíveis causas

### 1. Filtro de órgão, unidade ou série amplo demais

A publicação pode ter entrado porque a árvore de filtros inclui uma unidade ou série que gera muitos ruídos.

Possível ajuste:

- refinar a série;
- exigir combinação com palavra-chave;
- criar exceção para assunto sem interesse;
- revisar se a unidade deve continuar no filtro principal.

### 2. Palavra-chave genérica

Algumas palavras aparecem em publicações relevantes e irrelevantes.

Possível ajuste:

- usar contexto ao redor da palavra;
- exigir mais de uma evidência textual;
- criar lista de termos negativos;
- diferenciar ocorrência no título, série, órgão e corpo do texto.

### 3. Publicação de gabinete sem impacto em RH

Publicações de gabinete podem conter termos administrativos amplos, mas nem sempre têm relação com pessoal.

Possível ajuste:

- validar se envolve servidor, cargo, função, designação ou substituição;
- tratar gabinete genérico como caso de análise manual;
- evitar aprovar somente por menção vaga.

### 4. Publicação prioritária ampla demais

Algumas publicações podem ser consideradas prioritárias por órgão ou unidade, mesmo sem conteúdo relevante.

Possível ajuste:

- combinar prioridade institucional com evidência textual;
- revisar unidades prioritárias;
- criar nível de prioridade: alta, média, baixa ou análise manual.

### 5. Extrator especializado aceitando conteúdo amplo demais

Um extrator pode classificar uma publicação de forma incorreta quando o padrão textual é muito genérico.

Possível ajuste:

- revisar a condição `PodeProcessar`;
- revisar expressões regulares;
- exigir campos mínimos extraídos;
- descartar classificações sem evidência suficiente.

## Locais prováveis de ajuste

Em termos técnicos, os ajustes costumam envolver:

- configuração da árvore de filtros;
- serviço de auditoria;
- serviço de filtros;
- validador de publicações prioritárias;
- validador de comportamento textual;
- extratores especializados;
- etapa de exportação, se o problema for apenas exibição no relatório final.

## Como o agente deve responder

Quando receber uma publicação irrelevante, o agente deve retornar:

1. hipótese de captura;
2. critérios que provavelmente causaram a inclusão;
3. local provável de ajuste;
4. sugestão segura de correção;
5. risco de falso negativo;
6. teste recomendado após a alteração.
