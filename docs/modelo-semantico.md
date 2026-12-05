# Modelo semântico

Modelo em modo **Import**, cultura `pt-BR`, nível de compatibilidade **1606**, com **4 tabelas**, **3 relacionamentos** e **15 medidas**. O modelo é versionado em TMDL em `Vida+Saude.SemanticModel/definition/`.

---

## 1. Diagrama

```text
                    Calendario
                        │
                        │ Data
                        │
       Beneficiarios ─ Atendimentos ─ Unidades
           1:N              Fato           1:N
```

- `Atendimentos` é a tabela fato.
- `Beneficiarios`, `Unidades` e `Calendario` são dimensões.
- Todos os relacionamentos são muitos-para-um, com filtro simples a partir da fato.

---

## 2. Tabelas

| Tabela | Tipo | Grão | Linhas | Papel |
|---|---|---|---:|---|
| `Atendimentos` | Fato | 1 linha por atendimento | 2.600 | Volume, custo, satisfação, espera, plano, unidade e especialidade. |
| `Beneficiarios` | Dimensão | 1 linha por beneficiário | 1.400 | Plano, faixa etária, cidade e UF. |
| `Unidades` | Dimensão | 1 linha por unidade | 8 | Cidade, porte, código e regional. |
| `Calendario` | Dimensão de tempo | 1 linha por dia | 730 | Datas de 01/01/2025 a 31/12/2026, marcada como tabela de datas. |

### 2.1 `Atendimentos`

Fato no grão de um atendimento. O custo é armazenado em **centavos** (`int64`) e convertido para reais nas medidas.

| Coluna | Tipo | Visível | Observação |
|---|---|:---:|---|
| `ID` | texto | Não | Chave única do atendimento (`A00001`). |
| `Data` | data | Sim | Data do atendimento. |
| `BeneficiarioID` | texto | Sim | FK para `Beneficiarios`. |
| `Unidade` | texto | Sim | FK para `Unidades`. |
| `Especialidade` | texto | Sim | Especialidade do atendimento. |
| `Tipo` | texto | Sim | `Consulta`, `Exame`, `Terapia` ou `Internação`. |
| `Custo` | int64 | Sim | Custo em centavos. |
| `Satisfacao` | int64 | Sim | Nota de 1 a 5. |
| `EsperaDias` | int64 | Sim | Espera em dias corridos. |

### 2.2 `Beneficiarios`

Dimensão de beneficiários.

| Coluna | Tipo | Visível | Observação |
|---|---|:---:|---|
| `BeneficiarioID` | texto | Não | Chave única (`B00001`). |
| `Plano` | texto | Sim | `Essencial`, `Plus` ou `Premium`. |
| `Faixa Etária` | texto | Sim | `18-29`, `30-44`, `45-59`, `60+`. |
| `Cidade` | texto | Sim | Cidade do beneficiário. |
| `UF` | texto | Sim | Unidade federativa. |

### 2.3 `Unidades`

Dimensão das unidades próprias da rede.

| Coluna | Tipo | Visível | Observação |
|---|---|:---:|---|
| `Unidade` | texto | Sim | Nome da unidade, no padrão `Vida+ <praça>`. |
| `Cidade` | texto | Sim | Cidade da unidade. |
| `Porte` | texto | Sim | `Grande`, `Médio` ou `Pequeno`. |
| `Código` | texto | Sim | Código da unidade (`VP-001`). |
| `Regional` | texto | Sim | Regional comercial: Centro-Oeste, Sudeste ou Nordeste. |

### 2.4 `Calendario`

Tabela de datas marcada (`dataCategory: Time`), com `Data` como chave. Cobre **01/01/2025 a 31/12/2026**.

| Coluna | Tipo | Visível | Observação |
|---|---|:---:|---|
| `Data` | data | Sim | Chave da tabela. |
| `Ano` | int64 | Sim | Ano. |
| `MesNumero` | int64 | Não | Ordenação de mês. |
| `Mês` | texto | Sim | Nome do mês; ordenado por `MesNumero`. |
| `Mês/Ano` | texto | Sim | Rótulo `jan/25`; ordenado por `AnoMes`. |
| `AnoMes` | int64 | Não | Chave AAAAMM. |
| `Trimestre` | texto | Sim | `T1` a `T4`. |
| `Dia da Semana` | texto | Sim | Dia abreviado. |
| `Mes` | data | Não | Primeiro dia do mês, usado como eixo. |

---

## 3. Relacionamentos

| De | Para | Cardinalidade | Direção | Filtro |
|---|---|---|---|---|
| `Atendimentos[Data]` | `Calendario[Data]` | N:1 | Simples | Um para muitos |
| `Atendimentos[BeneficiarioID]` | `Beneficiarios[BeneficiarioID]` | N:1 | Simples | Um para muitos |
| `Atendimentos[Unidade]` | `Unidades[Unidade]` | N:1 | Simples | Um para muitos |

Não há relacionamentos bidirecionais. A filtragem das dimensões para a fato é suficiente e evita ambiguidade entre filtros de plano, unidade e data.

---

## 4. Power Query (M)

### 4.1 Parâmetro `PastaDados`

O caminho dos CSVs é centralizado no parâmetro `PastaDados`, do tipo texto, em `definition/expressions.tmdl`:

```m
"C:\Users\Jonata\Documents\GitHub\vida-mais-saude\Data"
```

Ao abrir o projeto em outra máquina, ajuste o parâmetro em **Transformar dados → Gerenciar parâmetros**.

### 4.2 Ingestão

As quatro consultas usam `Csv.Document` com:

- delimitador `;`;
- codificação UTF-8 (`Encoding=65001`);
- `QuoteStyle.Csv`;
- promoção de cabeçalho e tipagem explícita das colunas.

As consultas não criam colunas derivadas; a modelagem usa diretamente as colunas dos CSVs. A única transformação adicional é a tipagem e a marcação da tabela de datas.

---

## 5. Camada de medidas

As **15 medidas** ficam em `Atendimentos`, organizadas nas pastas:

| Pasta | Medidas |
|---|---|
| `1. Volume` | Atendimentos, Beneficiários Atendidos, Atendimentos por Beneficiário |
| `2. Custo` | Custo Assistencial, Custo Médio, Custo por Beneficiário, Custo de Internação, % Custo de Internação |
| `3. Qualidade` | Satisfação Média, % Satisfeitos, % Insatisfeitos, Espera Média, % Espera > 15 dias |
| `4. Contexto` | Período dos Dados, Dados até |

O catálogo completo, com fórmulas, formatos e finalidade de cada medida, está em [`medidas-dax.md`](medidas-dax.md).

### 5.1 Decisões de negócio

- **Custo por atendimento:** o custo é armazenado em centavos; a medida `Custo Assistencial` divide por `100`.
- **Custo de internação:** `Custo de Internação` filtra `Tipo = "Internação"`; `% Custo de Internação` mostra a concentração do custo.
- **Satisfação:** escala de 1 a 5; `% Satisfeitos` usa nota ≥ 4 e `% Insatisfeitos` usa nota ≤ 2.
- **Espera:** `Espera Média` é a média em dias; `% Espera > 15 dias` mede a cauda longa da jornada.
- **Contexto:** `Período dos Dados` e `Dados até` são medidas textuais que reagem aos filtros.
- **Sem YTD:** o modelo não tem medidas acumuladas no ano; o recorte é feito pelos filtros de página.
- **Relacionamentos simples:** sem bidirecionalidade, para manter previsibilidade dos filtros.

---

## 6. Performance e manutenção

- Modelo pequeno: **2.600 linhas** na fato, **1.400 beneficiários**, **8 unidades** e **730 dias** de calendário.
- Modo Import, sem necessidade de agregações ou partições.
- Chaves técnicas ocultas; as colunas de análise permanecem visíveis.
- Tabela de datas marcada e colunas de ordenação (`MesNumero`, `AnoMes`, `Mes`) configuradas.
- O parâmetro `PastaDados` centraliza o caminho dos CSVs.

### Checklist de atualização

1. Atualizar os CSVs em `Data/`, mantendo cabeçalhos, separador `;` e UTF-8.
2. Ajustar `PastaDados` se o projeto mudar de pasta.
3. Atualizar o modelo no Power BI Desktop.
4. Conferir os totais de controle:
   - atendimentos;
   - beneficiários atendidos;
   - custo assistencial;
   - custo médio;
   - satisfação média;
   - espera média.
5. Validar o relatório com `powerbi-report-author validate "Vida+Saude.pbip"`.

---

## 7. Limitações do modelo

- Não há histórico de sinistros, procedimentos ou custo por item.
- A satisfação é uma nota única por atendimento; não há NPS nem comentários.
- A espera é medida em dias corridos, não em horas.
- Não há metas por unidade, plano ou especialidade.
- Não há RLS configurada.
- O calendário cobre 2025–2026; para um ciclo plurianual, amplie a tabela e os filtros.
