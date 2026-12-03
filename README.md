# Vida+ Saúde — Painel Assistencial (Power BI)

Estudo de caso de um painel assistencial para uma rede de saúde fictícia, com dados sintéticos. O projeto demonstra modelagem em estrela, DAX, storytelling e design de dashboard em nível corporativo.

![Visão Geral](Screenshots/01-visao-geral.png)

## Visão do projeto

- **3 páginas** com narrativa executiva, operacional e de qualidade.
- **Navegação lateral** com marca, páginas e metas assistenciais.
- **Filtros de Plano e Unidade** no topo, com cartões de KPI, tendências, mix, rankings, tabela e matrizes.
- **Identidade visual própria**: teal profundo, menta e coral; superfícies claras, tipografia Segoe UI e canvas 1600 × 900.

## Páginas

### 1. Visão Geral

![Visão Geral](Screenshots/01-visao-geral.png)

- 6 KPIs: atendimentos, custo assistencial, custo médio, satisfação média, % satisfeitos e espera média.
- Atendimentos por mês com comparação 2025 × 2026.
- Custo por tipo de atendimento (participação no custo total).
- Custo assistencial por unidade e tabela de desempenho por unidade com total da rede.

### 2. Custos & Operação

![Custos & Operação](Screenshots/02-custos-operacao.png)

- 6 KPIs: custo assistencial, custo médio, custo por beneficiário, custo de internação, % custo em internação e atendimentos por beneficiário.
- Custo por especialidade e custo médio por tipo de atendimento.
- Evolução mensal do custo assistencial.
- Matriz de custo por unidade e tipo, com total por tipo.

### 3. Qualidade & Experiência

![Qualidade & Experiência](Screenshots/03-qualidade-experiencia.png)

- 6 KPIs: satisfação média, % satisfeitos, % insatisfeitos, espera média, % espera > 15 dias e beneficiários atendidos.
- Satisfação média por mês, com meta de 4,0.
- Satisfação por unidade e por especialidade.
- Matriz de atendimentos por faixa etária e plano.

## Modelo semântico

- Esquema estrela: `Atendimentos` (fato), `Beneficiarios`, `Unidades` e `Calendario`.
- Modelo em **TMDL** em `Vida+ Saude.SemanticModel/definition`.
- `Calendario` marcado como tabela de datas; `Mês` e `Mês/Ano` ordenados por `MesNumero` e `AnoMes`.
- Relacionamentos 1:N por `Data`, `BeneficiarioID` e `Unidade`.
- Medidas organizadas nas pastas `1. Volume`, `2. Custo` e `3. Qualidade`, com descrições e formatos brasileiros.

### Medidas principais

| Medida | Regra |
|---|---|
| Atendimentos | `COUNTROWS(Atendimentos)` |
| Beneficiários Atendidos | `DISTINCTCOUNT(Atendimentos[BeneficiarioID])` |
| Atendimentos por Beneficiário | Atendimentos ÷ Beneficiários Atendidos |
| Custo Assistencial | `SUM(Atendimentos[Custo]) / 100` |
| Custo Médio | Custo Assistencial ÷ Atendimentos |
| Custo por Beneficiário | Custo Assistencial ÷ Beneficiários Atendidos |
| Custo de Internação | Custo Assistencial filtrado por `Tipo = "Internação"` |
| % Custo de Internação | Custo de Internação ÷ Custo Assistencial |
| Satisfação Média | `AVERAGE(Atendimentos[Satisfacao])` |
| % Satisfeitos | Atendimentos com nota ≥ 4 ÷ total |
| % Insatisfeitos | Atendimentos com nota ≤ 2 ÷ total |
| Espera Média | `AVERAGE(Atendimentos[EsperaDias])` |
| % Espera > 15 dias | Atendimentos com espera > 15 dias ÷ total |

## Dados

- Base sintética: **2.600 atendimentos**, **1.400 beneficiários**, **8 unidades** e **jan/2025 a nov/2026**.
- Unidades com nome, código, cidade, porte e regional; planos Essencial, Plus e Premium.
- CSVs em `Data/`, delimitados por `;` e codificados em UTF-8.
- O parâmetro `PastaDados` aponta para a pasta `Data`. Se mover o projeto, ajuste o parâmetro em **Transformar dados → Editar parâmetros**.

## Como abrir

1. Abra `Vida+ Saude.pbip` no Power BI Desktop.
2. Clique em **Atualizar** para carregar os CSVs.
3. Use os botões da barra lateral para navegar. Em modo de leitura, um clique; no editor, **Ctrl + clique**.
4. Feche os painéis de Filtros/Visualizações para ver o dashboard em tela cheia.

## Design system

| Token | Cor |
|---|---|
| Fundo | `#F3F6F8` |
| Superfície | `#FFFFFF` |
| Teal profundo | `#0B3B3B` |
| Teal primário | `#0D9488` |
| Menta | `#2DD4BF` |
| Coral | `#F97362` |
| Azul | `#3B82F6` |
| Âmbar | `#F59E0B` |
| Texto principal | `#0F172A` |
| Texto secundário | `#64748B` |
| Borda | `#E2E8F0` |

O tema corporativo fica em `Vida+ Saude.Report/StaticResources/RegisteredResources/VidaMaisClaro.json` e concentra tipografia, cartões, eixos, legendas, tabelas e slicers.

## Validação

```bash
powerbi-report-author validate "Vida+ Saude.pbip"
```

O projeto passa com **0 erros**. O validador pode emitir o aviso `PBIR_SCHEMA_UNREACHABLE` quando não há acesso ao schema da Microsoft; isso é uma limitação de rede do ambiente, não do projeto.

## Nota

Projeto de portfólio. Os dados são **sintéticos** e não representam pessoas, unidades ou resultados reais. A marca Vida+ Saúde é fictícia e usada apenas para o exercício de modelagem e design.
