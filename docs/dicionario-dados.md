# Dicionário de dados

Base sintética da Vida+Saúde, usada pelo modelo `Vida+Saude.SemanticModel`. Os arquivos ficam em `Data/`, com separador `;` e codificação UTF-8.

---

## 1. Visão geral

| Arquivo | Linhas | Grão | Período |
|---|---:|---|---|
| `atendimentos.csv` | 2.600 | 1 linha por atendimento | 01/01/2025 a 30/11/2026 |
| `beneficiarios.csv` | 1.400 | 1 linha por beneficiário | cadastro |
| `unidades.csv` | 8 | 1 linha por unidade | cadastro |
| `calendario.csv` | 730 | 1 linha por dia | 01/01/2025 a 31/12/2026 |

**Totais da base:**

- Atendimentos: **2.600**
- Beneficiários atendidos: **1.187**
- Custo assistencial: **R$ 2.376.177,37**
- Custo médio: **R$ 913,91**
- Satisfação média: **4,14**
- % satisfeitos: **80,15%**
- % insatisfeitos: **7,00%**
- Espera média: **19,56 dias**
- % espera > 15 dias: **60,50%**
- Unidades: **8**
- Calendário: **730 dias**

---

## 2. `atendimentos.csv`

Fato no grão de um atendimento. O custo é armazenado em centavos.

| Coluna | Tipo | Descrição | Exemplo |
|---|---|---|---|
| `ID` | texto | Identificador único do atendimento. | `A00001` |
| `Data` | data | Data do atendimento. | `2025-08-17` |
| `BeneficiarioID` | texto | Chave do beneficiário; relaciona com `Beneficiarios[BeneficiarioID]`. | `B00857` |
| `Unidade` | texto | Chave da unidade; relaciona com `Unidades[Unidade]`. | `Vida+ Setor Bueno` |
| `Especialidade` | texto | Especialidade do atendimento. | `Neurologia` |
| `Tipo` | texto | `Consulta`, `Exame`, `Terapia` ou `Internação`. | `Consulta` |
| `Custo` | inteiro | Custo em **centavos**. | `23754` |
| `Satisfacao` | inteiro | Nota de 1 a 5. | `5` |
| `EsperaDias` | inteiro | Espera em dias corridos. | `5` |

### Regras de negócio

- **Custo em centavos:** `Custo` é inteiro em centavos; `Custo Assistencial` divide por `100`.
- **Satisfação:** escala de 1 a 5; nota ≥ 4 é “satisfeito” e nota ≤ 2 é “insatisfeito”.
- **Espera:** tempo entre a solicitação e o atendimento, em dias corridos.
- **Internação:** o tipo `Internação` é isolado nas medidas de custo para mostrar a concentração do gasto.
- **Sem histórico:** cada linha é um atendimento; não há procedimentos, itens ou sinistros detalhados.

---

## 3. `beneficiarios.csv`

Dimensão de beneficiários.

| Coluna | Tipo | Descrição | Exemplo |
|---|---|---|---|
| `BeneficiarioID` | texto | Identificador único do beneficiário. | `B00001` |
| `Plano` | texto | `Essencial`, `Plus` ou `Premium`. | `Essencial` |
| `FaixaEtaria` | texto | `18-29`, `30-44`, `45-59` ou `60+`. | `60+` |
| `Cidade` | texto | Cidade do beneficiário. | `Belo Horizonte` |
| `UF` | texto | Unidade federativa. | `MG` |

**Distribuição por plano:**

| Plano | Beneficiários |
|---|---:|
| Essencial | 619 |
| Plus | 496 |
| Premium | 285 |

**Distribuição por faixa etária:**

| Faixa | Beneficiários |
|---|---:|
| 18-29 | 367 |
| 30-44 | 337 |
| 45-59 | 326 |
| 60+ | 370 |

**Distribuição por UF:**

| UF | Beneficiários |
|---|---:|
| DF | 316 |
| GO | 298 |
| MG | 272 |
| BA | 257 |
| SP | 257 |

---

## 4. `unidades.csv`

Dimensão das unidades próprias da rede.

| Coluna | Tipo | Descrição | Exemplo |
|---|---|---|---|
| `Unidade` | texto | Nome da unidade, no padrão `Vida+ <praça>`. | `Vida+ Savassi` |
| `Cidade` | texto | Cidade da unidade. | `Belo Horizonte` |
| `Porte` | texto | `Grande`, `Médio` ou `Pequeno`. | `Grande` |
| `Codigo` | texto | Código da unidade. | `VP-003` |
| `Regional` | texto | Regional comercial. | `Sudeste` |

**Rede:**

| Unidade | Cidade | Porte | Código | Regional |
|---|---|---|---|---|
| Vida+ Asa Sul | Brasília | Grande | VP-001 | Centro-Oeste |
| Vida+ Setor Bueno | Goiânia | Médio | VP-002 | Centro-Oeste |
| Vida+ Savassi | Belo Horizonte | Grande | VP-003 | Sudeste |
| Vida+ Paulista | São Paulo | Grande | VP-004 | Sudeste |
| Vida+ Itaigara | Salvador | Médio | VP-005 | Nordeste |
| Vida+ Águas Claras | Brasília | Médio | VP-006 | Centro-Oeste |
| Vida+ Setor Campinas | Goiânia | Pequeno | VP-007 | Centro-Oeste |
| Vida+ Vila Mariana | São Paulo | Grande | VP-008 | Sudeste |

- Portes: 4 grandes, 3 médios e 1 pequeno.
- Regionais: 4 unidades no Centro-Oeste, 3 no Sudeste e 1 no Nordeste.

---

## 5. `calendario.csv`

Dimensão de tempo com 730 dias, de 01/01/2025 a 31/12/2026.

| Coluna | Tipo | Descrição |
|---|---|---|
| `Data` | data | Data completa; chave da tabela. |
| `Ano` | inteiro | Ano. |
| `MesNumero` | inteiro | Mês (1–12); oculto. |
| `MesNome` | texto | Nome do mês; origem da coluna `Mês`. |
| `MesAno` | texto | Rótulo curto (`jan/25`); origem de `Mês/Ano`. |
| `AnoMes` | inteiro | Chave AAAAMM; oculta. |
| `Trimestre` | texto | Trimestre (`T1` a `T4`). |
| `DiaSemana` | texto | Dia abreviado. |
| `Mes` | data | Primeiro dia do mês; oculto e usado como eixo. |

A tabela é marcada como **tabela de datas** (`dataCategory: Time`) e `Data` é a chave.

---

## 6. Regras de negócio consolidadas

1. **Valores monetários:** custo em centavos nos CSVs; reais nas medidas.
2. **Satisfação:** escala de 1 a 5.
3. **Satisfeito:** nota ≥ 4.
4. **Insatisfeito:** nota ≤ 2.
5. **Espera crítica:** acima de 15 dias.
6. **Custo de internação:** custo dos atendimentos do tipo `Internação`.
7. **Planos:** Essencial, Plus e Premium.
8. **Tipos de atendimento:** Consulta, Exame, Terapia e Internação.
9. **Unidades:** nomes no padrão `Vida+ <praça>`; 8 unidades em 3 regionais.

---

## 7. Distribuição da base

**Por tipo de atendimento:**

| Tipo | Atendimentos |
|---|---:|
| Consulta | 1.203 |
| Exame | 869 |
| Terapia | 322 |
| Internação | 206 |

**Por especialidade:**

| Especialidade | Atendimentos |
|---|---:|
| Clínica Médica | 348 |
| Neurologia | 346 |
| Ginecologia | 339 |
| Pediatria | 335 |
| Fisioterapia | 333 |
| Cardiologia | 302 |
| Oftalmologia | 300 |
| Ortopedia | 297 |

**Por nota de satisfação:**

| Nota | Atendimentos |
|---:|---:|
| 5 | 1.136 |
| 4 | 948 |
| 3 | 334 |
| 2 | 114 |
| 1 | 68 |

**Custo por tipo de atendimento:**

| Tipo | Custo | Participação |
|---|---:|---:|
| Internação | R$ 1.737.609,54 | 73,13% |
| Exame | R$ 318.000,83 | 13,38% |
| Consulta | R$ 263.001,26 | 11,07% |
| Terapia | R$ 57.565,74 | 2,42% |

---

## 8. Controles de qualidade

| Verificação | Resultado |
|---|---|
| `ID` único em `atendimentos.csv` | 2.600 IDs, sem duplicidade. |
| Chaves de beneficiário | 100% presentes em `beneficiarios.csv`. |
| Chaves de unidade | 100% presentes em `unidades.csv`. |
| Datas de atendimento | 100% cobertas pelo calendário. |
| Satisfação | 100% entre 1 e 5. |
| Espera | 100% entre 0 e 39 dias. |
| Custo | 100% positivo. |
| Beneficiários únicos | 1.400 IDs, sem duplicidade. |
| Unidades únicas | 8 unidades, sem duplicidade. |
| Calendário | 730 dias, sem lacunas no período. |

---

## 9. Checklist de atualização

1. Substituir os CSVs mantendo nomes, cabeçalhos, separador `;` e UTF-8.
2. Garantir que o custo continue em centavos.
3. Conferir se todos os `BeneficiarioID` e `Unidade` existem nas dimensões.
4. Conferir se as datas de atendimento estão dentro do calendário.
5. Ajustar `PastaDados` se o projeto mudar de pasta.
6. Atualizar o modelo no Power BI Desktop.
7. Validar os totais de controle no README e no relatório.
