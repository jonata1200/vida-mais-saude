<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/vida-logo-light.svg">
    <img src="brand/vida-logo-dark.svg" alt="Vida+Saúde" width="320">
  </picture>
</p>

<h1 align="center">Vida+Saúde — Painel Assistencial</h1>

<p align="center">
  <strong>Projeto pessoal de Business Intelligence desenvolvido por Jonata Jesus</strong><br>
  Analista de Dados · Power BI · DAX · Modelagem Dimensional
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-PBIP-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-15%20medidas-1F5C9E" alt="DAX">
  <img src="https://img.shields.io/badge/Modelagem-Estrela-2E86C1" alt="Modelagem estrela">
  <img src="https://img.shields.io/badge/Status-Conclu%C3%ADdo-0B2545" alt="Status">
</p>

> **Projeto pessoal de portfólio com dados sintéticos.** A Vida+Saúde é uma rede fictícia de saúde. Unidades, beneficiários, atendimentos, custos e notas de satisfação foram criados para este estudo de caso e não representam uma operação real.

---

## Sobre este projeto

Meu nome é **Jonata Jesus** e sou **analista de dados**. Este é um **projeto pessoal** de Business Intelligence, desenvolvido de ponta a ponta por mim como parte do meu portfólio: partindo de uma base sintética de atendimentos, construí um painel assistencial em **Power BI** para acompanhar volume, custo e qualidade de uma rede de saúde.

O projeto cobre o período **de janeiro de 2025 a novembro de 2026** e simula uma rede com **8 unidades**, **3 planos** (Essencial, Plus e Premium), **8 especialidades**, **4 tipos de atendimento** e **1.400 beneficiários**. Os nomes das unidades seguem o padrão `Vida+ <praça>` (por exemplo, `Vida+ Savassi`).

Fui responsável por todo o ciclo do projeto: definição das perguntas de negócio, preparação da base, modelagem dimensional, escrita das medidas DAX, design do dashboard, documentação e publicação.

Mais do que um dashboard, este projeto reúne:

- **Modelagem dimensional** em estrela, com 4 tabelas e 3 relacionamentos.
- **15 medidas DAX**, cobrindo volume, custo, qualidade e contexto.
- **Design system próprio**, com tema claro, fundos vetoriais e grid 3 × 2.
- **Documentação técnica** e versionamento do relatório em PBIP/TMDL/PBIR.
- **Leitura em três camadas**: executiva, operacional e experiência do beneficiário.

---

## O desafio

Para simular um cenário real de negócio, imaginei a rotina de uma operadora de saúde que precisa equilibrar **custo assistencial** e **experiência do beneficiário**. Todos os meses, a área precisava responder a quatro perguntas:

| Pergunta de negócio | O que o painel entrega |
|---|---|
| **Como está o volume e o custo da rede?** | Atendimentos, custo assistencial, custo médio, beneficiários atendidos e evolução 2025 × 2026. |
| **Onde o custo se concentra?** | Custo por unidade, especialidade, plano, tipo de atendimento, regional e porte. |
| **Qual é a experiência do beneficiário?** | Satisfação média, % satisfeitos/insatisfeitos, espera média e % de espera acima de 15 dias. |
| **O que priorizar?** | Cruzamento entre custo e qualidade para identificar unidades e especialidades que exigem ação. |

O painel funciona como a camada de leitura executiva da operação assistencial, com navegação entre três páginas.

---

## O painel

### Visão Geral

![Visão Geral](Screenshots/01-visao-geral.png)

*4 KPIs, evolução mensal dos atendimentos, custo por tipo, atendimentos por tipo, custo por unidade, desempenho por unidade e atendimentos por plano.*

### Custos & Operação

![Custos & Operação](Screenshots/02-custos-operacao.png)

*Custo assistencial, custo por beneficiário, custo de internação, custo por especialidade, evolução mensal, custo por plano/regional e matriz unidade × tipo.*

### Qualidade & Experiência

![Qualidade & Experiência](Screenshots/03-qualidade-experiencia.png)

*Satisfação média, % satisfeitos/insatisfeitos, espera média, evolução mensal, satisfação por unidade/especialidade, faixa etária × plano e espera por unidade.*

---

## Resultados da base sintética

> Os números abaixo são resultados da base fictícia do projeto. Eles demonstram a análise construída, não representam uma operação real.

**Base completa (jan/2025–nov/2026):**

| Indicador | Resultado |
|---|---:|
| Atendimentos | 2.600 |
| Custo assistencial | R$ 2,38 mi |
| Custo médio por atendimento | R$ 914 |
| Custo por beneficiário | R$ 2.002 |
| Beneficiários atendidos | 1.187 |
| Satisfação média | 4,14 / 5 |
| % satisfeitos | 80,2% |
| Espera média | 19,6 dias |
| Unidades na rede | 8 |

**2026 vs. 2025 (jan–nov):**

| Indicador | 2026 | Variação vs. 2025 |
|---|---:|---:|
| Atendimentos | 1.247 | +2,1% |
| Custo assistencial | R$ 1,19 mi | +12,2% |
| Custo médio | R$ 954 | +9,9% |
| Beneficiários atendidos | 833 | +4,3% |
| Custo por beneficiário | R$ 1.428 | +7,7% |
| Satisfação média | 4,13 | -0,02 |
| % satisfeitos | 79,6% | -1,3 p.p. |
| Espera média | 19,5 dias | -0,2 dia |

**O que os dados mostram:**

- **A internação concentra 74,3% do custo de 2026 com apenas 8,3% dos atendimentos** (103 de 1.247). É o principal vetor de custo e o primeiro lugar para uma análise de protocolos, permanência e negociação.
- **O custo cresceu 12,2% com volume de apenas +2,1%**; o custo médio subiu 9,9% e o custo por beneficiário, 7,7%. O problema não é só volume: é custo por atendimento.
- **Savassi, Asa Sul e Setor Campinas concentram 43,3% do custo de 2026.** Savassi lidera (15,0%) e também tem a maior satisfação (4,26) — um caso de eficiência a estudar.
- **Fisioterapia (18,7%) e Neurologia (15,6%) lideram o custo por especialidade**; juntas, representam 34,3% do custo assistencial de 2026.
- **Itaigara tem a menor satisfação (3,96) e 73,1% de satisfeitos**; Setor Bueno tem a maior proporção de satisfeitos (85,2%), satisfação 4,21, mas a maior espera média (21,8 dias).
- **60,2% dos atendimentos de 2026 tiveram espera acima de 15 dias.** A experiência é o contraponto de custo na priorização.

---

## Como o projeto foi construído

### 1. Entendimento do negócio e definição dos indicadores

Antes de abrir o Power BI, traduzi o problema assistencial em perguntas, KPIs e níveis de análise. A partir disso, defini as três páginas, os filtros de Plano e Unidade e a granularidade necessária para cada resposta.

### 2. Preparação e qualidade dos dados

A base foi estruturada em CSVs com **2.600 atendimentos**, **1.400 beneficiários**, **8 unidades** e calendário de jan/2025 a nov/2026. Também validei:

- unicidade dos 2.600 IDs de atendimento;
- integridade das chaves de beneficiário, unidade e data;
- cobertura completa das datas no calendário;
- satisfação entre 1 e 5;
- espera entre 0 e 39 dias;
- custo positivo em todas as linhas.

### 3. Modelagem dimensional

Modelei um **star schema** com 4 tabelas e 3 relacionamentos, mantendo o grão de atendimento compatível com os filtros do negócio.

```text
                 Calendario
                     │
   Beneficiarios ─ Atendimentos ─ Unidades
```

Decisões principais:

- **Fato no grão atendimento:** cada linha representa um atendimento, com beneficiário, unidade, especialidade, tipo, custo, satisfação e espera.
- **Custo em centavos:** o CSV armazena o custo em centavos e a medida converte para reais (`/ 100`), evitando arredondamentos no ETL.
- **Calendário único:** `Calendario` marcado como tabela de datas, com relacionamento 1:N para `Atendimentos`.
- **Dimensões simples:** `Beneficiarios` e `Unidades` filtram a fato por relacionamentos 1:N, sem bidirecionalidade.

### 4. Camada semântica em DAX

Escrevi **15 medidas** organizadas em quatro pastas:

| Grupo | Medidas principais |
|---|---|
| `1. Volume` | Atendimentos, Beneficiários Atendidos, Atendimentos por Beneficiário |
| `2. Custo` | Custo Assistencial, Custo Médio, Custo por Beneficiário, Custo de Internação, % Custo de Internação |
| `3. Qualidade` | Satisfação Média, % Satisfeitos, % Insatisfeitos, Espera Média, % Espera > 15 dias |
| `4. Contexto` | Período dos Dados, Dados até |

Exemplo das medidas de custo:

```dax
Custo Assistencial = SUM ( Atendimentos[Custo] ) / 100

Custo por Beneficiário =
DIVIDE ( [Custo Assistencial], [Beneficiários Atendidos] )
```

### 5. Design e experiência

Criei um design system claro e corporativo, com canvas **1600 × 900**, banner superior com marca, título, filtros e navegação por abas. Cada página combina **4 KPIs**, **5 indicadores de contexto** na faixa inferior e **6 visuais analíticos** em grid 3 × 2.

| Elemento | Especificação |
|---|---|
| Fundo | `#EAF2F9` |
| Superfície | `#FFFFFF` |
| Azul-marinho | `#0B2545` |
| Azul corporativo | `#1F5C9E` |
| Azul médio / aqua | `#2E86C1` / `#7FD8E8` |
| Meta / exceção | `#D99A2B` / `#D97757` |
| Tipografia | Segoe UI / Segoe UI Semibold |

Os fundos são vetoriais (SVG), com cartões, ícones e tipografia desenhados para o layout; os visuais nativos do Power BI ficam sobrepostos. A logo está disponível em SVG e PNG, nas versões clara e escura, e os visuais têm **alt text** para leitura assistiva.

### 6. Documentação e versionamento

O relatório é versionado em **PBIP**, com o modelo em **TMDL** e o layout em **PBIR**. O repositório também mantém o guia de marca (`brand/README.md`), as regras de trabalho (`AGENTS.md`) e este README. Isso permite revisar mudanças em Git, validar o relatório por linha de comando e manter a documentação próxima do código.

---

## Stack e competências

| Competência | Como aparece neste projeto |
|---|---|
| **Power BI** | Relatório PBIP com 3 páginas, tema claro, banner e navegação por abas. |
| **DAX** | 15 medidas para volume, custo, qualidade, comparativos e contexto. |
| **Power Query (M)** | Ingestão dos CSVs com parâmetro de pasta (`PastaDados`). |
| **Modelagem dimensional** | Star schema com 4 tabelas, 3 relacionamentos e calendário marcado. |
| **Design de dashboard** | Grid 3 × 2, KPIs, componentes, logo e fundos vetoriais em 1600 × 900. |
| **Storytelling** | Narrativa executiva, operacional e de experiência do beneficiário. |
| **Engenharia de BI** | PBIP/TMDL/PBIR, validação, Git/GitHub e documentação técnica. |
| **Análise de negócio** | Drivers de custo, qualidade assistencial e priorização de ações. |

---

## Estrutura do repositório

```text
vida-mais-saude/
├── Vida+Saude.pbip
├── Vida+Saude.SemanticModel/   modelo TMDL (4 tabelas, 3 relacionamentos, 15 medidas)
├── Vida+Saude.Report/          relatório PBIR (3 páginas, tema, logo, fundos)
├── Data/                       CSVs sintéticos
├── brand/                      logo, marca e fundos vetoriais
├── Screenshots/                prints das três páginas
├── docs/
│   ├── modelo-semantico.md     tabelas, relações e decisões
│   ├── dicionario-dados.md     colunas, grãos, regras e qualidade
│   ├── medidas-dax.md          catálogo completo das 15 medidas
│   └── design-system.md        paleta, grid, componentes e acessibilidade
├── AGENTS.md                   regras de trabalho
└── README.md
```

---

## Como abrir o projeto

1. Clone o repositório:

   ```bash
   git clone https://github.com/jonata1200/vida-mais-saude.git
   ```

2. Abra `Vida+Saude.pbip` no **Power BI Desktop**.
3. Se o caminho dos dados não existir na sua máquina, ajuste o parâmetro `PastaDados` para a pasta `Data` deste projeto em **Transformar dados → Gerenciar parâmetros**.
4. Clique em **Atualizar agora**.
5. Feche os painéis **Filtros** e **Visualizações** para ver o dashboard em tela cheia.

> O parâmetro `PastaDados` fica em `Vida+Saude.SemanticModel/definition/expressions.tmdl` e centraliza o caminho dos CSVs.

---

## Documentação e validação

**Documentação técnica:**

- [Modelo semântico](docs/modelo-semantico.md) — tabelas, relacionamentos, Power Query e decisões de modelagem.
- [Dicionário de dados](docs/dicionario-dados.md) — colunas, grãos, regras de negócio, qualidade e totais da base.
- [Medidas DAX](docs/medidas-dax.md) — catálogo completo das 15 medidas, fórmulas, formatos e finalidade.
- [Design system](docs/design-system.md) — paleta, tipografia, grid, componentes, acessibilidade e manutenção do tema.

**Outros recursos:**

- [AGENTS.md](AGENTS.md) — regras de trabalho e padrão do projeto.
- [brand/README.md](brand/README.md) — marca, logo, cores e fundos vetoriais.
- `Vida+Saude.SemanticModel/definition` — definição TMDL do modelo.
- `Screenshots/` — prints das três páginas do painel.

Validação do relatório:

```bash
powerbi-report-author validate "Vida+Saude.pbip"
```

Resultado no ambiente de desenvolvimento: **0 erros** e **1 aviso** de indisponibilidade temporária do schema remoto. O modelo TMDL importa com **4 tabelas**, **3 relacionamentos** e **15 medidas**.

---

## Aprendizados

- **Custo e volume contam histórias diferentes.** O custo cresceu 12,2% com volume de apenas +2,1%; analisar custo médio e custo por beneficiário revelou a verdadeira pressão do período.
- **O maior custo nem sempre está no maior volume.** A internação representa 8,3% dos atendimentos, mas 74,3% do custo. Priorizar por impacto é diferente de priorizar por quantidade.
- **Qualidade e custo precisam ser lidos juntos.** Savassi lidera custo com boa satisfação; Itaigara tem a menor satisfação. A decisão certa depende das duas dimensões, não de uma isolada.

---

## Limitações e próximos passos

**Limitações atuais:**

- Layout otimizado para desktop (1600 × 900), sem versão mobile dedicada.
- Os dados são sintéticos e cobrem 2025–2026; o custo é assistencial, não a despesa operacional completa, e não há desfechos clínicos.
- RLS e deploy no Power BI Service não fazem parte do escopo atual.

**Próximos passos:**

- Publicar no Power BI Service com atualização agendada e RLS por unidade/regional.
- Adicionar custo por beneficiário/mês (PMPM), análises de coorte e segmentação de beneficiários de alto custo.
- Criar layout mobile para leitura rápida.
- Automatizar a validação do PBIR em um pipeline de CI.

---

## Sobre mim

Sou **Jonata Jesus**, analista de dados. Este projeto pessoal faz parte do meu portfólio e foi construído para demonstrar, na prática, como conecto **negócio, modelagem, DAX e design** para transformar dados assistenciais em uma leitura executiva clara.

- GitHub: [github.com/jonata1200](https://github.com/jonata1200)
- Repositório: [jonata1200/vida-mais-saude](https://github.com/jonata1200/vida-mais-saude)

Se este projeto fizer sentido para uma conversa, fique à vontade para me chamar pelo GitHub.

---

<p align="center">
  <sub>Projeto pessoal · Portfólio · Dados sintéticos · Desenvolvido por Jonata Jesus</sub>
</p>
