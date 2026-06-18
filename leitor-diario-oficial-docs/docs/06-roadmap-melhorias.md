# 06 — Roadmap de Melhorias

Este roadmap sugere uma evolução gradual do sistema Leitor Diário Oficial.

## Fase 1 — Estabilização dos filtros

Objetivo: reduzir publicações irrelevantes sem deixar de capturar publicações importantes.

Tarefas:

- criar registro de falsos positivos;
- separar publicações de interesse, não interesse e análise manual;
- revisar filtros muito amplos;
- revisar palavras-chave genéricas;
- criar testes com publicações antigas;
- documentar decisões de filtro.

## Fase 2 — Melhoria da classificação

Objetivo: tornar a classificação mais confiável.

Tarefas:

- revisar condições dos extratores especializados;
- exigir evidências mínimas para classificar uma publicação;
- diferenciar captura por filtro de captura por conteúdo;
- criar níveis de confiança;
- destacar motivo da captura no relatório.

## Fase 3 — Interface interna

Objetivo: melhorar a usabilidade sem publicar o sistema na web.

Tarefas:

- melhorar tela WinForms;
- permitir seleção de período;
- exibir resultados em tabela;
- permitir marcar publicação como interesse ou não interesse;
- permitir exportação filtrada;
- exibir motivo de captura.

## Fase 4 — Automação diária

Objetivo: reduzir trabalho manual recorrente.

Tarefas:

- agendar execução diária;
- gerar relatório automaticamente;
- registrar logs;
- revisar envio de e-mail interno;
- proteger credenciais com método seguro;
- validar relatório antes do envio automático, se necessário.

## Fase 5 — Qualidade e manutenção

Objetivo: facilitar manutenção futura.

Tarefas:

- documentar arquitetura;
- criar testes unitários para validadores e extratores;
- criar testes com exemplos reais;
- organizar configurações;
- remover código comentado obsoleto;
- padronizar nomes e responsabilidades.
