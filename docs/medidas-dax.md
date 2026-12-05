# Medidas DAX

O modelo `Vida+Saude.SemanticModel` possui **15 medidas** organizadas em quatro pastas de exibição. Todas usam a cultura `pt-BR` e formatos brasileiros.

---

## 1. Convenções

- **Custo em centavos:** o CSV armazena o custo em centavos; as medidas convertem para reais dividindo por `100`.
- **Divisões seguras:** todas as divisões usam `DIVIDE`, evitando erro quando o denominador é zero ou vazio.
- **Satisfação:** escala de 1 a 5; “satisfeito” é nota maior ou igual a 4; “insatisfeito” é nota menor ou igual a 2.
- **Espera:** medida em dias corridos; o corte de atenção é 15 dias.
- **Sem YTD:** o modelo não tem medidas acumuladas no ano; o recorte é feito pelos filtros de página.
- **Contexto:** as medidas de período e data do último atendimento são textuais e alimentam o rodapé do painel.

---

## 2. Resumo

| # | Medida | Pasta | Formato | Uso |
|---:|---|---|---|---|
| 1 | `Atendimentos` | 1. Volume | `#,##0` | Volume de atendimentos. |
| 2 | `Beneficiários Atendidos` | 1. Volume | `#,##0` | Beneficiários distintos no período. |
| 3 | `Atendimentos por Beneficiário` | 1. Volume | `0.00` | Intensidade de uso por beneficiário. |
| 4 | `Custo Assistencial` | 2. Custo | `R$ #,##0` | Custo total no período. |
| 5 | `Custo Médio` | 2. Custo | `R$ #,##0` | Custo por atendimento. |
| 6 | `Custo por Beneficiário` | 2. Custo | `R$ #,##0` | Custo por beneficiário atendido. |
| 7 | `Custo de Internação` | 2. Custo | `R$ #,##0` | Custo das internações. |
| 8 | `% Custo de Internação` | 2. Custo | `0.0%` | Participação da internação no custo. |
| 9 | `Satisfação Média` | 3. Qualidade | `0.00` | Nota média de satisfação. |
| 10 | `% Satisfeitos` | 3. Qualidade | `0.0%` | Atendimentos com nota 4 ou 5. |
| 11 | `% Insatisfeitos` | 3. Qualidade | `0.0%` | Atendimentos com nota 1 ou 2. |
| 12 | `Espera Média` | 3. Qualidade | `0.0` | Espera média em dias. |
| 13 | `% Espera > 15 dias` | 3. Qualidade | `0.0%` | Atendimentos com espera acima de 15 dias. |
| 14 | `Período dos Dados` | 4. Contexto | texto | Primeiro e último mês da base. |
| 15 | `Dados até` | 4. Contexto | texto | Data do último atendimento. |

---

## 3. Pasta `1. Volume`

### `Atendimentos`

```dax
COUNTROWS ( Atendimentos )
```

Conta as linhas da fato no contexto de filtro atual. É a base de volume do painel.

### `Beneficiários Atendidos`

```dax
DISTINCTCOUNT ( Atendimentos[BeneficiarioID] )
```

Conta beneficiários distintos que tiveram pelo menos um atendimento. Não é o total de beneficiários cadastrados.

### `Atendimentos por Beneficiário`

```dax
DIVIDE ( [Atendimentos], [Beneficiários Atendidos] )
```

Média de atendimentos por beneficiário atendido. Ajuda a comparar intensidade de uso entre planos, unidades e especialidades.

---

## 4. Pasta `2. Custo`

### `Custo Assistencial`

```dax
SUM ( Atendimentos[Custo] ) / 100
```

Soma o custo de todos os atendimentos e converte de centavos para reais.

### `Custo Médio`

```dax
DIVIDE ( [Custo Assistencial], [Atendimentos] )
```

Custo assistencial médio por atendimento. É o principal indicador de eficiência unitária.

### `Custo por Beneficiário`

```dax
DIVIDE ( [Custo Assistencial], [Beneficiários Atendidos] )
```

Custo médio por beneficiário atendido. Complementa o custo médio por atendimento.

### `Custo de Internação`

```dax
CALCULATE (
    [Custo Assistencial],
    Atendimentos[Tipo] = "Internação"
)
```

Isola o custo dos atendimentos do tipo `Internação`. A internação é o principal vetor de custo do projeto.

### `% Custo de Internação`

```dax
DIVIDE ( [Custo de Internação], [Custo Assistencial] )
```

Participação da internação no custo assistencial total. Responde “quanto do custo está concentrado em internações”.

---

## 5. Pasta `3. Qualidade`

### `Satisfação Média`

```dax
AVERAGE ( Atendimentos[Satisfacao] )
```

Média simples das notas de 1 a 5. Não pondera por custo nem por volume de beneficiários.

### `% Satisfeitos`

```dax
DIVIDE (
    CALCULATE (
        COUNTROWS ( Atendimentos ),
        Atendimentos[Satisfacao] >= 4
    ),
    COUNTROWS ( Atendimentos )
)
```

Percentual de atendimentos com nota 4 ou 5.

### `% Insatisfeitos`

```dax
DIVIDE (
    CALCULATE (
        COUNTROWS ( Atendimentos ),
        Atendimentos[Satisfacao] <= 2
    ),
    COUNTROWS ( Atendimentos )
)
```

Percentual de atendimentos com nota 1 ou 2.

### `Espera Média`

```dax
AVERAGE ( Atendimentos[EsperaDias] )
```

Tempo médio de espera em dias corridos.

### `% Espera > 15 dias`

```dax
DIVIDE (
    CALCULATE (
        COUNTROWS ( Atendimentos ),
        Atendimentos[EsperaDias] > 15
    ),
    COUNTROWS ( Atendimentos )
)
```

Percentual de atendimentos com espera superior a 15 dias. É o indicador de criticidade da jornada.

---

## 6. Pasta `4. Contexto`

### `Período dos Dados`

```dax
FORMAT ( MIN ( Atendimentos[Data] ), "mmm/yy" )
    & " a "
    & FORMAT ( MAX ( Atendimentos[Data] ), "mmm/yy" )
```

Texto com o primeiro e o último mês da base. Reage aos filtros de página.

### `Dados até`

```dax
FORMAT ( MAX ( Atendimentos[Data] ), "dd/mm/yyyy" )
```

Data do último atendimento disponível. Alimenta o rodapé e a leitura de atualização.

---

## 7. Como validar

```dax
EVALUATE
ROW (
    "Atendimentos", [Atendimentos],
    "Beneficiários", [Beneficiários Atendidos],
    "Custo", [Custo Assistencial],
    "Satisfação", [Satisfação Média],
    "Espera", [Espera Média]
)
```

Valores de referência da base completa:

| Indicador | Valor |
|---|---:|
| Atendimentos | 2.600 |
| Beneficiários atendidos | 1.187 |
| Custo assistencial | R$ 2.376.177,37 |
| Custo médio | R$ 913,91 |
| Satisfação média | 4,14 |
| % satisfeitos | 80,15% |
| Espera média | 19,56 dias |

---

## 8. Manutenção

- Use `DIVIDE` em vez de `/` para evitar erros.
- Mantenha o custo em centavos no CSV e a conversão na medida.
- Se a escala de satisfação mudar, revise `% Satisfeitos`, `% Insatisfeitos` e `Satisfação Média`.
- Se o limite de espera mudar, atualize `% Espera > 15 dias` e os textos de leitura.
- Valide os totais de atendimentos e custo após qualquer atualização da base.
