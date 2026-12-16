# Tracker de Candidaturas — Power BI

Projeto de BI que acompanha uma campanha de candidaturas a vagas de dados/BI/planejamento
realizada entre **06 e 14/12/2026**: **202 candidaturas enviadas**, 9 processos que
avançaram de etapa e os encerramentos registrados no período.

O modelo é um projeto **PBIP** (texto, versionável no Git) alimentado por CSVs —
sem `.pbix` binário no repositório.

## Estrutura

```
.
├── data/
│   ├── candidaturas.csv          # 167 linhas nominais conhecidas
│   ├── resumo_diario.csv         # envios por dia (totais oficiais) e acumulado
│   ├── processos_avancados.csv   # 9 processos que avançaram
│   └── encerradas.csv            # 24 encerramentos registrados
└── powerbi/
    ├── TrackerCandidaturas.pbip
    ├── TrackerCandidaturas.SemanticModel/   # modelo (TMDL) + consultas Power Query (M)
    ├── TrackerCandidaturas.Report/          # relatório (páginas a montar — ver instruções)
    ├── medidas.dax                          # medidas DAX (referência)
    └── instrucoes-powerbi.md                # passo a passo no Power BI Desktop
```

## Como abrir

Veja [powerbi/instrucoes-powerbi.md](powerbi/instrucoes-powerbi.md). Resumo:
abra `powerbi/TrackerCandidaturas.pbip` no Power BI Desktop, ajuste o parâmetro
`CaminhoDados` para a pasta `data/` e clique em Atualizar.

## Fontes dos dados

Os CSVs foram consolidados a partir dos registros da campanha (logs diários das
rodadas de candidatura de 07 a 14/12, relatório de processos avançados de 08/12 e
o tracker consolidado de 13/12, atualizado até 14/12/2026). Nenhuma linha foi
fabricada: o que não consta nas fontes está marcado como desconhecido.

## Dicionário de dados

### `data/candidaturas.csv` (uma linha por candidatura conhecida)
| Coluna | Descrição |
|---|---|
| `data_envio` | Data do envio (AAAA-MM-DD) |
| `empresa` | Empresa da vaga |
| `cargo` | Título da vaga ("Desconhecido" quando não registrado) |
| `nivel` | Estágio / Júnior / Pleno / Especialista / Consultor / Outro — derivado do título do cargo |
| `canal` | LinkedIn / Gupy / Quickin / Outro (portal externo) |
| `modelo` | Presencial / Híbrido / Remoto / Desconhecido |
| `pretensao_informada` | Pretensão salarial (R$/mês) efetivamente informada no formulário, quando registrada; vazio = não perguntada ou não registrada |
| `status` | Enviada / Avançou / Encerrada (situação conhecida em 14/12/2026) |
| `observacao` | Nota curta (risco, republicação, etapa etc.) |

### `data/resumo_diario.csv`
`data`, `envios_no_dia` (total oficial do dia) e `acumulado`.

### `data/processos_avancados.csv`
`empresa`, `cargo`, `canal`, `etapa_atual`, `proxima_etapa`,
`ultima_movimentacao`, `observacao`.

### `data/encerradas.csv`
`empresa`, `cargo`, `data_encerramento` (vazia = desconhecida),
`motivo_ou_observacao`.

## Medidas DAX

`Total Candidaturas`, `Candidaturas Registradas`, `Avançadas`, `Encerradas`,
`Taxa de Avanço %`, `Envios no Dia`, `Acumulado` e `Pretensão Média` —
definições em [powerbi/medidas.dax](powerbi/medidas.dax) e já embutidas no modelo.

## Limitações (leia antes de interpretar)

- **Listas nominais parciais em 06 e 07/12:** foram 30 envios em 06/12 e 49 em
  07/12, mas as fontes só registram nominalmente 21 e 23 deles. Por isso
  `candidaturas.csv` tem **167 linhas**, enquanto o total oficial é **202**
  (diferença de 35, toda nas listas parciais). Use `resumo_diario.csv` /
  a medida **Total Candidaturas** para os totais; use `candidaturas.csv`
  para análises por empresa/nível/canal sabendo da parcialidade.
- **Divergência em 09/12:** o tracker consolidado registra 54 envios no dia
  (total 190 até 13/12; 202 até 14/12) e é esse o número usado aqui; a soma
  detalhada do log do dia fecha em 52. A diferença de 2 não foi resolvida nas fontes.
- **Encerradas:** o tracker exibia 22 encerradas; `encerradas.csv` lista 24
  registros das fontes (inclui encerramentos de novembro, anteriores à campanha,
  e a Stefanini conta como 1 linha para 2 vagas canceladas). Contagens por status
  em `candidaturas.csv` (13 encerradas) cobrem só as linhas nominais da campanha.
- **Pretensões:** só preenchidas quando o formulário perguntou e o valor foi
  registrado. Pretensões de referência do candidato: até 13/12, Júnior R$ 3.300 /
  Pleno e Especialista R$ 4.700 / Estágio R$ 1.500; a partir de 14/12,
  Júnior R$ 3.000 / Pleno R$ 4.000 / Estágio R$ 1.500.
- **Modelo de trabalho e canal** têm muitos "Desconhecido"/padrão LinkedIn nas
  rodadas antigas, pois os logs nem sempre registravam esses campos.
- **Nível** é derivado do título do cargo por regra simples (ex.: "PL"/"Pleno" →
  Pleno; sem marcador → Outro), não é a senioridade oficial da vaga.

## Privacidade

Estes dados descrevem a busca de emprego de uma pessoa real (empresas, cargos,
datas, pretensões). **Não há documentos pessoais** (CPF, RG, telefone, e-mail,
data de nascimento) em nenhum arquivo. Mesmo assim, recomenda-se publicar em
**repositório privado** — ou, se for público para portfólio, anonimizar empresas
e remover pretensões antes.

## Atualização

Adicione linhas aos CSVs em `data/` e clique em **Atualizar** no Power BI Desktop.
Mantenha `resumo_diario.csv` coerente: `acumulado` = soma de `envios_no_dia` até a data.
