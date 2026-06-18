# Leitor Diário Oficial — Documentação do Agente

Este repositório contém uma documentação higienizada para ser usada como base de conhecimento de um agente especializado no sistema interno **Leitor Diário Oficial**.

O objetivo do agente é apoiar o desenvolvimento, manutenção, documentação e melhoria dos filtros usados para identificar publicações de interesse no Diário Oficial da Prefeitura de São Paulo.

## Importante

Este repositório **não contém código-fonte completo**, credenciais, arquivos de configuração reais, senhas, tokens, connection strings ou informações internas sensíveis.

A documentação aqui publicada serve apenas para orientar o agente sobre:

- objetivo do sistema;
- fluxo geral de processamento;
- critérios de publicações de interesse;
- análise de falsos positivos;
- pontos técnicos de atenção;
- perguntas de teste para validar o agente.

## Estrutura

```text
leitor-diario-oficial-docs/
├── README.md
├── docs/
│   ├── 01-visao-geral.md
│   ├── 02-fluxo-processamento.md
│   ├── 03-publicacoes-interesse-nao-interesse.md
│   ├── 04-guia-falsos-positivos.md
│   ├── 05-mapa-tecnico-sanitizado.md
│   ├── 06-roadmap-melhorias.md
│   ├── 07-perguntas-teste-agente.md
│   └── 08-instrucoes-agent-builder.md
└── modelos/
    └── modelo-registro-falso-positivo.md
```

## Como usar no Agent Builder

1. Publique este repositório como público no GitHub.
2. Copie a URL pública do repositório.
3. Cole a URL na área de conhecimento do Agent Builder, em "Adicionar sites específicos".
4. Teste o agente com as perguntas do arquivo `docs/07-perguntas-teste-agente.md`.
5. Ajuste as instruções conforme as respostas obtidas.

## Escopo do agente

O agente deve ajudar principalmente em:

- explicação do funcionamento do sistema;
- melhoria dos filtros;
- análise de publicações irrelevantes;
- redução de falsos positivos;
- prevenção de falsos negativos;
- documentação técnica;
- apoio ao planejamento de novas funcionalidades internas.

## Limites

O agente não deve:

- tomar decisão administrativa definitiva;
- interpretar publicações como parecer jurídico ou institucional oficial;
- sugerir publicação web do sistema, salvo pedido explícito;
- sugerir armazenamento de credenciais no código;
- inventar regras que não estejam documentadas.
