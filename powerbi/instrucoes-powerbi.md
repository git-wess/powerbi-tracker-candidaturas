# Instruções — abrir e montar no Power BI Desktop (~15 min)

O projeto está em formato **PBIP** (Power BI Project, arquivos de texto versionáveis).
Não há um `.pbix` gerado — o PBIP é o formato recomendado para Git/GitHub.

## Pré-requisitos

- Power BI Desktop atualizado (Windows), com o recurso de pré-visualização
  **"Power BI Project (.pbip) save option"** ativado em
  Arquivo > Opções e configurações > Opções > Recursos de visualização.

## Abrir o projeto

1. Clone/baixe este repositório e abra `powerbi/TrackerCandidaturas.pbip`
   no Power BI Desktop (duplo clique ou Arquivo > Abrir relatório).
2. Se aparecer erro de fonte de dados, ajuste o parâmetro **CaminhoDados**:
   Transformar dados > Gerenciar parâmetros > `CaminhoDados` = caminho da pasta
   `data/` do repositório, com barra no final.
   Exemplo: `C:\Users\seu-usuario\powerbi-tracker-candidaturas\data\`
   (o valor padrão `..\data\` é relativo e pode não resolver em todas as máquinas).
3. Clique em **Atualizar**. As 4 tabelas (`candidaturas`, `resumo_diario`,
   `processos_avancados`, `encerradas`) devem carregar dos CSVs.
4. Confira o relacionamento `candidaturas[data_envio]` → `resumo_diario[data]`
   na exibição de modelo (já vem definido em `relationships.tmdl`).
5. As medidas DAX já estão no modelo (ver `medidas.dax` para a lista).

> Se o Power BI Desktop recusar abrir o PBIP (versão antiga ou preview desligado),
> monte manualmente: Obter dados > Texto/CSV para cada arquivo de `data/`,
> crie o relacionamento acima e cole as medidas de `medidas.dax` uma a uma
> (Modelagem > Nova medida). Leva os mesmos ~15 minutos.

## Páginas sugeridas

### 1. Visão Geral
- Cartões: **Total Candidaturas**, **Avançadas**, **Encerradas**, **Taxa de Avanço %**,
  **Pretensão Média**.
- Gráfico de colunas: `resumo_diario[data]` (eixo) × **Envios no Dia**.
- Gráfico de linhas: `resumo_diario[data]` × **Acumulado**.
- Segmentação de dados: `candidaturas[status]`.

### 2. Por Nível e Canal
- Barras: `candidaturas[nivel]` × **Candidaturas Registradas**.
- Barras: `candidaturas[canal]` × **Candidaturas Registradas**.
- Rosca: `candidaturas[modelo]` (atenção: muitos "Desconhecido" nas fontes).
- Tabela: empresa, cargo, nível, pretensão informada (ordenar por data).

### 3. Processos Avançados
- Tabela de `processos_avancados`: empresa, cargo, etapa atual, próxima etapa,
  última movimentação.
- Tabela de `encerradas`: empresa, cargo, data de encerramento, motivo.

## Atualizar os dados

Edite os CSVs em `data/` (novas linhas em `candidaturas.csv`, nova linha por dia em
`resumo_diario.csv` com o acumulado recalculado) e clique em **Atualizar** no Desktop.
Depois, commit + push para o GitHub.
