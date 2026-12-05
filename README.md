# Vida+ Saúde — Painel Assistencial (Power BI)

[![Power BI](https://img.shields.io/badge/Power%20BI-PBIP-F2C811?logo=powerbi&logoColor=black)](https://github.com/jonata1200/vida-mais-saude-painel)
[![GitHub](https://img.shields.io/badge/GitHub-jonata1200-0B2545?logo=github&logoColor=white)](https://github.com/jonata1200/vida-mais-saude-painel)
[![Validação](https://img.shields.io/badge/valida%C3%A7%C3%A3o-0%20erros-1F5C9E)](https://github.com/jonata1200/vida-mais-saude-painel)

**Repositório público:** https://github.com/jonata1200/vida-mais-saude-painel

Estudo de caso de um painel assistencial para uma rede de saúde fictícia, com dados sintéticos. O projeto demonstra modelagem em estrela, DAX, storytelling e design de dashboard em nível corporativo.

![Visão Geral](Screenshots/01-visao-geral.png)

## Screenshots

| Visão Geral | Custos & Operação | Qualidade & Experiência |
|:---:|:---:|:---:|
| [![Visão Geral](Screenshots/01-visao-geral.png)](Screenshots/01-visao-geral.png) | [![Custos & Operação](Screenshots/02-custos-operacao.png)](Screenshots/02-custos-operacao.png) | [![Qualidade & Experiência](Screenshots/03-qualidade-experiencia.png)](Screenshots/03-qualidade-experiencia.png) |

Clique em qualquer imagem para abrir o screenshot em tamanho real.

## Visão do projeto

- **3 páginas** com narrativa executiva, operacional e de qualidade.
- **Banner superior** com marca, título da página, filtros de Plano e Unidade e navegação por abas.
- **4 cartões de KPI** com ícones e **faixa inferior com 5 indicadores** de contexto.
- **6 visuais analíticos por página** em grade 3 × 2: tendências, rankings, donuts, tabelas e matrizes.
- **Fundo vetorial próprio** (SVG) com moldura azul, cartões, ícones e tipografia, sobreposto pelos visuais nativos.
- **Identidade visual**: azul-marinho, azul corporativo, azul-claro e aqua; superfícies claras e canvas 1600 × 900.
- **Logo própria** em `brand/`, aplicada no banner e disponível em SVG/PNG.

## Páginas

### 1. Visão Geral

![Visão Geral](Screenshots/01-visao-geral.png)

- KPIs: atendimentos, custo assistencial, satisfação média e % satisfeitos.
- Atendimentos por mês, com comparação 2025 × 2026 em colunas agrupadas.
- Custo por tipo de atendimento (donut) e atendimentos por tipo (barras).
- Custo assistencial por unidade (barras), desempenho por unidade (tabela) e atendimentos por plano (barras).
- Faixa inferior: custo médio, espera média, beneficiários atendidos, período e data do último atendimento.

### 2. Custos & Operação

![Custos & Operação](Screenshots/02-custos-operacao.png)

- KPIs: custo assistencial, custo por beneficiário, custo de internação e % do custo em internação.
- Custo por especialidade (barras) e evolução mensal do custo (colunas agrupadas).
- Custo por plano (donut) e custo médio por tipo (barras).
- Custo por regional (barras) e matriz de custo por unidade e tipo.
- Faixa inferior: custo médio, atendimentos por beneficiário, atendimentos, período e data do último atendimento.

### 3. Qualidade & Experiência

![Qualidade & Experiência](Screenshots/03-qualidade-experiencia.png)

- KPIs: satisfação média, % satisfeitos, % insatisfeitos e espera média.
- Satisfação média por mês, com meta de 4,0 e comparação 2025 × 2026.
- Satisfação por unidade e por especialidade (barras).
- Matriz de atendimentos por faixa etária e plano.
- Espera média por unidade e satisfação por plano (barras).
- Faixa inferior: % espera > 15 dias, beneficiários atendidos, atendimentos, período e data do último atendimento.

## Modelo semântico

- Esquema estrela: `Atendimentos` (fato), `Beneficiarios`, `Unidades` e `Calendario`.
- Modelo em **TMDL** em `Vida+ Saude.SemanticModel/definition`.
- `Calendario` marcado como tabela de datas; `Mês` e `Mês/Ano` ordenados por `MesNumero` e `AnoMes`.
- Relacionamentos 1:N por `Data`, `BeneficiarioID` e `Unidade`.
- Medidas organizadas nas pastas `1. Volume`, `2. Custo`, `3. Qualidade` e `4. Contexto`, com descrições e formatos brasileiros.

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
| Período dos Dados | Mês/ano mínimo e máximo dos atendimentos |
| Dados até | Data do último atendimento disponível |

## Dados

- Base sintética: **2.600 atendimentos**, **1.400 beneficiários**, **8 unidades** e **jan/2025 a nov/2026**.
- Unidades com nome, código, cidade, porte e regional; planos Essencial, Plus e Premium.
- CSVs em `Data/`, delimitados por `;` e codificados em UTF-8.
- O parâmetro `PastaDados` aponta para a pasta `Data`. Se mover o projeto, ajuste o parâmetro em **Transformar dados → Editar parâmetros**.

## Design system

| Token | Cor |
|---|---|
| Fundo | `#EAF2F9` |
| Superfície | `#FFFFFF` |
| Azul-marinho | `#0B2545` |
| Azul corporativo | `#1F5C9E` |
| Azul médio | `#2E86C1` |
| Azul-claro | `#7FB3E3` |
| Aqua | `#7FD8E8` |
| Texto principal | `#0B2545` |
| Texto secundário | `#4A6580` |
| Texto de apoio | `#71869C` |
| Borda | `#C9D9EA` |
| Âmbar (meta) | `#D99A2B` |
| Coral (exceção) | `#D97757` |

- Tipografia **Segoe UI / Segoe UI Semibold**.
- O tema corporativo fica em `Vida+ Saude.Report/StaticResources/RegisteredResources/VidaMaisClaro.json` e concentra paleta, eixos, legendas, cartões, tabelas, matrizes e slicers.
- Os fundos vetoriais ficam em `brand/backgrounds/` e em `Vida+ Saude.Report/StaticResources/RegisteredResources/`.
- A logo fica em `brand/` (SVG e PNG, versões clara e escura) e é aplicada via visual de imagem no banner.

## Marca

- `brand/vida-logo-light.svg` — versão para fundos escuros (banner).
- `brand/vida-logo-dark.svg` — versão para fundos claros.
- `brand/vida-mark.svg` — símbolo isolado.
- `brand/vida-logo-light.png` e `brand/vida-logo-dark.png` — exports em 1280 × 320.
- Detalhes de uso em `brand/README.md`.

## Estrutura do repositório

```text
Vida+ Saude.pbip                 # projeto que abre no Power BI Desktop
Vida+ Saude.Report/             # páginas, visuais, tema e imagens (PBIR)
Vida+ Saude.SemanticModel/      # tabelas, relações e medidas em TMDL
Data/                           # CSVs sintéticos que alimentam o modelo
brand/                          # logo e fundos vetoriais
Screenshots/                    # prints das três páginas
README.md                       # esta documentação
AGENTS.md                       # regras de trabalho para agentes/humanos
```

## Como abrir

```bash
git clone https://github.com/jonata1200/vida-mais-saude-painel.git
```

1. Abra `Vida+ Saude.pbip` no Power BI Desktop.
2. Clique em **Atualizar** para carregar os CSVs.
3. Use as abas no topo para navegar entre as páginas.
4. Feche os painéis de Filtros/Visualizações para ver o dashboard em tela cheia.

## Validação

```bash
powerbi-report-author validate "Vida+ Saude.pbip"
```

O projeto passa com **0 erros**. O validador pode emitir o aviso `PBIR_SCHEMA_UNREACHABLE` quando não há acesso ao schema da Microsoft; isso é uma limitação de rede do ambiente, não do projeto. A validação offline (`--no-schema`) também passa com **0 erros e 0 avisos**.

## Autor

- GitHub: [@jonata1200](https://github.com/jonata1200)

## Nota

Projeto de portfólio. Os dados são **sintéticos** e não representam pessoas, unidades ou resultados reais. A marca Vida+ Saúde é fictícia e usada apenas para o exercício de modelagem e design.
