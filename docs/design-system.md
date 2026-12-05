# Design system

Sistema visual do painel Vida+Saúde. O objetivo é uma leitura assistencial clara, com hierarquia executiva, superfícies claras e consistência entre as três páginas.

---

## 1. Princípios

1. **Decisão antes de decoração.** Cada visual responde a uma pergunta de negócio.
2. **Hierarquia em três níveis.** Título da página, leitura do período e detalhe analítico.
3. **Números legíveis.** KPIs grandes, valores com unidade e rótulos compactos.
4. **Uma paleta, significados fixos.** Azul para a rede, âmbar para meta/atenção e coral para exceção.
5. **Consistência geométrica.** Mesmo grid, mesmos cards e mesmos componentes nas três páginas.

---

## 2. Paleta

| Token | Hex | Uso |
|---|---|---|
| `page` | `#FFFFFF` | Fundo das superfícies principais. |
| `backgroundLight` | `#EAF2F9` | Fundo claro do canvas. |
| `backgroundNeutral` | `#C9D9EA` | Bordas, divisores e referência neutra. |
| `navy` | `#0B2545` | Texto principal, títulos e séries escuras. |
| `blue` | `#1F5C9E` | Azul corporativo; receita, custo e destaque. |
| `blueMedium` | `#2E86C1` | Série auxiliar e comparativos. |
| `blueLight` | `#7FB3E3` | Série clara e preenchimentos. |
| `blueSteel` | `#5D8AA8` | Série secundária. |
| `blueSoft` | `#A9C8E8` / `#9BB7D4` | Apoio e séries de baixa ênfase. |
| `textSecondary` | `#4A6580` | Texto secundário e eixos. |
| `label` | `#5B738C` | Rótulos e legendas. |
| `support` | `#71869C` | Metadados e rodapé. |
| `amber` | `#D99A2B` | Meta, alerta e atenção. |
| `coral` | `#D97757` | Exceção e negativo. |
| `white` | `#FFFFFF` | Superfície e texto sobre azul. |

As cores de dados seguem a ordem: azul-marinho, azul corporativo, azul médio, azul claro, azul aço, azul suave e areia.

> A cor **não é o único canal**: os valores têm sinal, unidade e rótulo; as metas aparecem como linhas de referência e os status são textuais.

---

## 3. Tipografia

| Nível | Fonte | Tamanho | Cor |
|---|---|---|---|
| KPI / callout | Segoe UI Semibold | 24–26 pt | `navy` |
| Título de página | Segoe UI Semibold | 21 pt | `navy` |
| Título de visual | Segoe UI Semibold | 10–12 pt | `navy` |
| Cabeçalho de tabela | Segoe UI Semibold | 10 pt | `textSecondary` |
| Rótulo de eixo / legenda | Segoe UI | 9 pt | `label` |
| Corpo de tabela | Segoe UI | 8–9 pt | `navy` |
| Metadados / rodapé | Segoe UI | 7–8 pt | `support` |

Regras:

- no máximo dois pesos por bloco;
- evitar texto abaixo de 8 pt em conteúdo analítico;
- títulos de visual descritivos, não genéricos;
- caixa alta apenas em rótulos curtos e eyebrows.

---

## 4. Grid e layout

- Canvas **1600 × 900 px** em todas as páginas.
- **3 páginas**: Visão Geral, Custos & Operação e Qualidade & Experiência.
- **4 KPIs** no topo e **5 indicadores de contexto** na faixa inferior.
- **6 visuais analíticos** por página em grade **3 × 2**.
- Banner superior com marca, título, filtros de Plano e Unidade e navegação por abas.
- Fundos vetoriais próprios (SVG) com moldura, cartões, ícones e tipografia; os visuais nativos ficam sobrepostos.

### Zonas da página

| Zona | Conteúdo |
|---|---|
| Banner | Logo, título da página, subtítulo, filtros e abas de navegação. |
| KPIs | Quatro cartões com indicador, valor e referência. |
| Análise | Seis visuais em 3 × 2: tendências, rankings, donuts, tabelas e matrizes. |
| Faixa inferior | Cinco indicadores de contexto: custo médio, espera, beneficiários, período e data do último atendimento. |
| Rodapé | Fonte, atualização, versão e nota de uso interno. |

---

## 5. Componentes

### 5.1 Banner

- Fundo azul-marinho `#0B2545`.
- Logo `vida-logo-light.svg` à esquerda.
- Título da página em Segoe UI Semibold.
- Subtítulo com a pergunta de negócio.
- Filtros de Plano e Unidade à direita.
- Abas de navegação: Visão Geral, Custos & Operação, Qualidade & Experiência.

### 5.2 KPIs

- Quatro cartões por página.
- Rótulo em caixa alta curta, valor grande e linha de contexto.
- Azul para volume/custo; âmbar para meta/atenção; coral para exceção.
- Sempre exibir unidade e período.

### 5.3 Gráficos

| Pergunta | Visual | Regra |
|---|---|---|
| Evolução mensal | Colunas agrupadas/linha | Série principal em azul; comparação em azul claro; meta em âmbar. |
| Composição | Donut | Até 4 categorias; percentual com contraste; centro com total. |
| Ranking | Barra horizontal | Ordenado pela medida; eixo de valor oculto; rótulo compacto. |
| Comparação | Colunas verticais | Até 6 categorias; rótulos no topo. |
| Detalhe | Tabela/matriz | Cabeçalho claro, linhas alternadas, total destacado e valores à direita. |

### 5.4 Filtros

- Dropdowns compactos com fundo branco, borda `#C9D9EA` e raio suave.
- Valor padrão “Todos”.
- Filtros de Plano e Unidade no banner; filtros específicos por página quando necessário.

### 5.5 Fundos vetoriais

- `vida-bg-visao-geral.svg`, `vida-bg-custos-operacao.svg` e `vida-bg-qualidade-experiencia.svg`.
- Aplicados como imagem de fundo de cada página, com cartões e ícones desenhados no SVG.
- Os visuais nativos são posicionados sobre a grade do fundo.
- Não usar fundos claros ou imagens externas sem revisar a grade.

---

## 6. Semântica de cores

- **Azul-marinho:** texto, títulos e séries principais escuras.
- **Azul corporativo:** custo, receita e indicador principal.
- **Azul médio/claro:** comparação, série secundária e preenchimentos.
- **Âmbar:** meta, atenção e referência.
- **Coral:** exceção, negativo e insatisfação.
- **Cinza-azulado:** metadados, eixos e apoio.

Evitar:

- usar âmbar como decoração sem significado;
- usar coral para categorias que não sejam exceção;
- combinar muitas cores na mesma página;
- depender apenas da cor para indicar status.

---

## 7. Acessibilidade

- **Tab order:** definido nos **72 visuais** do relatório.
- **Alt text:** presente em **66 dos 72 visuais**; os seis restantes são, em sua maioria, elementos decorativos ou de apoio.
- **Contraste:** texto azul-marinho sobre branco e azul-claro; rótulos secundários em `#4A6580`/`#5B738C`.
- **Hierarquia:** títulos descritivos, subtítulos com a pergunta de negócio e rótulos com unidade.
- **Leitura sem cor:** status, sinais (+/-) e valores numéricos acompanham as cores.
- **Fontes:** evitar abaixo de 8 pt em conteúdo analítico.

### Próximos passos de acessibilidade

1. Revisar os seis visuais sem alt text.
2. Conferir a ordem de tabulação após qualquer novo visual.
3. Testar a navegação por teclado nas três páginas.
4. Validar contraste dos rótulos sobre o azul-marinho.

---

## 8. O que não usar

- Fundos escuros no meio do tema claro sem hierarquia.
- Cards com sombra pesada; o sistema usa superfícies claras e bordas suaves.
- Gráficos 3D, brilho ou gradientes fora do padrão.
- Rótulos com valores completos em milhões; preferir `R$ 2,38 mi`.
- KPIs sem unidade, período ou referência.
- Texto justificado ou caixa alta em blocos longos.
- Cores diferentes para a mesma medida entre páginas.

---

## 9. Manutenção do tema

- Tema customizado: `Vida+Saude.Report/StaticResources/RegisteredResources/VidaSaudeClaro.json`.
- Tema base: `Fluent2-CY26SU10` em `SharedResources/BaseThemes/`.
- Logo usada no banner: `vida-logo-light.svg`.
- Fundos vetoriais: `vida-bg-visao-geral.svg`, `vida-bg-custos-operacao.svg` e `vida-bg-qualidade-experiencia.svg`.
- Ativos de marca completos em `brand/` (SVG e PNG, versões clara e escura).
- Fontes: Segoe UI / Segoe UI Semibold.

### Checklist antes de publicar

1. Rodar `powerbi-report-author validate "Vida+Saude.pbip"`.
2. Conferir os quatro KPIs de cada página com a base.
3. Verificar se nenhum rótulo foi cortado.
4. Revisar tab order e alt text.
5. Conferir contraste e tamanho mínimo de fonte.
6. Confirmar que os fundos vetoriais estão alinhados à grade.
7. Conferir se os seis visuais analíticos continuam legíveis no tamanho final.
