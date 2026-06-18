# 05 — Mapa Técnico Sanitizado

Este documento descreve a estrutura técnica do sistema sem expor código-fonte completo ou configurações sensíveis.

## Visão geral

O sistema é desenvolvido em C#/.NET e organizado em projetos e camadas de responsabilidade.

## Áreas principais

### Aplicação principal

Responsável por iniciar o sistema, configurar dependências e expor menus de uso.

Componentes conhecidos:

- `Program.cs`;
- `MenuAuditoria.cs`;
- `MenuInterativo.cs`.

### Interface WinForms

Responsável por oferecer uma interface gráfica interna para uso local.

Componentes conhecidos:

- `Form1.cs`;
- `Program.cs` do projeto WinForms.

### Serviços

Responsáveis por coordenar as operações principais do sistema.

Componentes conhecidos:

- `DiarioOficialApp`: coordena extração, enriquecimento, passagem por especialistas e exportação;
- `AuditoriaService`: mantém conjunto de publicações e aplica filtros, buscas e regras iniciais;
- `NavegadorService`: apoia automação de navegação/download;
- `HtmlReader`: lê conteúdo HTML das publicações;
- `JsonReader`: lê arquivos JSON;
- `CalendarioService`: auxilia em datas e períodos;
- `ExchangeEmailService`: estrutura de envio interno de e-mail, quando configurada;
- `OrquestradorVigia`: estrutura para fluxo diário automatizado.

### Configuração e validadores

Responsáveis por filtros, regras auxiliares e diretórios.

Componentes conhecidos:

- `FiltroService`: trabalha com árvore de filtros por veículo, órgão, unidade e série;
- `ValidadorPublicacaoSgm`: valida publicações prioritárias relacionadas à SGM;
- `ValidadorComportamento`: apoia identificação de comportamentos textuais genéricos ou indesejados;
- `Diretorios`: representa caminhos configuráveis;
- `BancoDeDados`: apoio para base auxiliar/local quando necessário.

### Processamento e extratores

Responsáveis por transformar publicações brutas em publicações classificadas.

Componentes conhecidos:

- `ExtratorJson`: transforma itens JSON em publicações e coordena enriquecimento/classificação;
- `IExtratorEspecializado`: contrato comum para extratores;
- `ExtratorRH`: identifica atos relacionados a RH, como nomeação, exoneração, designação e dispensa;
- `ExtratorSubstituicao`: identifica publicações de substituição;
- `ExtratorEventoFuncional`: identifica eventos funcionais;
- `ExtratorAtoGeral`: identifica atos gerais relevantes.

### Modelos

Responsáveis por representar os dados do sistema.

Componentes conhecidos:

- `Publicacao`;
- `PublicacaoNomeacao`;
- `PublicacaoSubstituicao`;
- `PublicacaoEventoFuncional`;
- `PublicacaoAtoGeral`;
- `DiarioOficialJsonDto`.

### Exportadores

Responsáveis por gerar relatórios.

Componentes conhecidos:

- `ExportadorWord`;
- `ExportadorExcel`;
- `IExportador`.

## Fluxo técnico resumido

```text
Entrada de data/período
        ↓
Download ou leitura de JSON
        ↓
Conversão em publicações
        ↓
Filtro por veículo, órgão, unidade e série
        ↓
Enriquecimento com HTML
        ↓
Validações adicionais
        ↓
Extratores especializados
        ↓
Auditoria e refinamento
        ↓
Exportação em Word/Excel
```

## Pontos técnicos para investigar falsos positivos

Quando uma publicação aparecer indevidamente, revisar:

1. configuração da árvore de filtros;
2. critérios de publicação prioritária;
3. referências textuais a CGP, DGP, SGM ou RH;
4. condições dos extratores especializados;
5. regras de auditoria;
6. etapa de exportação.

## Cuidados

Este documento não substitui a leitura do código real. Ele serve como mapa para orientar o agente e as discussões de desenvolvimento.
