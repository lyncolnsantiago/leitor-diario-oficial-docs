# 02 — Fluxo de Processamento

Este documento descreve, de forma higienizada, o fluxo lógico do sistema Leitor Diário Oficial.

## 1. Entrada de parâmetros

O usuário ou a rotina interna informa o período desejado de consulta, como dia, mês, ano ou intervalo de datas.

O fluxo pode ocorrer por:

- menu de console;
- tela WinForms;
- fluxo automatizado diário, quando habilitado.

## 2. Download ou leitura de JSON

O sistema acessa as informações do Diário Oficial e trabalha com arquivos JSON contendo itens de publicação.

O download pode ser feito com apoio de automação de navegador, em modo headless, e os arquivos são armazenados em diretório configurado internamente.

## 3. Conversão dos itens em publicações

Os itens do JSON são convertidos para objetos de publicação com campos como:

- veículo;
- órgão;
- unidade;
- série;
- link;
- documento;
- processo;
- conteúdo;
- setor afetado.

## 4. Aplicação dos filtros iniciais

O sistema compara os dados da publicação com uma árvore de filtros, normalmente estruturada por:

```text
Veículo > Órgão > Unidade > Série
```

Essa etapa ajuda a selecionar publicações que pertencem a áreas, unidades ou séries consideradas relevantes.

## 5. Enriquecimento com conteúdo HTML

Quando necessário, o sistema acessa o link da publicação para obter o conteúdo textual completo em HTML.

Esse conteúdo é importante para:

- identificar palavras-chave;
- reconhecer nomes e registros funcionais;
- extrair períodos;
- identificar tipo de ato;
- melhorar a classificação.

## 6. Validações adicionais

Além da árvore de filtros, o sistema pode aplicar regras adicionais para identificar publicações prioritárias, referências relevantes e atos de RH.

Exemplos de critérios:

- publicação relacionada a unidade prioritária;
- menção a CGP ou DGP;
- ato de RH;
- publicação da SGM com interesse para gestão de pessoas;
- comportamento textual compatível com publicação de interesse.

## 7. Extratores especializados

O sistema possui extratores especializados para transformar publicações genéricas em tipos mais específicos.

Exemplos:

- atos de RH;
- substituições;
- eventos funcionais;
- atos gerais.

Os extratores ajudam a estruturar dados como nomes, registros funcionais, períodos, motivos e resumos.

## 8. Auditoria e refinamento

Após a leitura e a classificação, a auditoria permite aplicar filtros, buscas e refinamentos adicionais.

Essa etapa é importante para analisar o conjunto final de publicações antes da exportação.

## 9. Exportação dos relatórios

O sistema pode gerar relatórios em formatos como:

- Word, com agrupamento por veículo, órgão e unidade;
- Excel, com abas ou seções por tipo de publicação.

## 10. Automação diária

Existe uma proposta ou estrutura para execução automatizada diária, com geração de relatório e possível envio interno por e-mail.

Como o sistema é interno, a automação deve priorizar:

- execução segura;
- logs de erro;
- credenciais protegidas;
- validação antes de envio automático;
- rastreabilidade dos relatórios gerados.
