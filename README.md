# Olist Intelligent Marketplace — Tech Challenge FIAP (Agentic AI)

Projeto de consultoria estratégica de IA para a Olist, construído a partir do **Brazilian E-Commerce Public Dataset by Olist**. Este repositório reúne a base analítica e a proposta conceitual de agentes desenvolvida na Fase 1, revisada para servir de ponto de partida à Fase 2.

## Objetivo do projeto

Conectar evidências do negócio a oportunidades de IA agêntica, com foco em experiência do cliente, logística, gestão de vendedores e atendimento. O projeto está em estágio conceitual: não representa uma solução implantada nem resultados operacionais comprovados.

## Estrutura do repositório

```text
.
├── mapa_agentes_ia.qmd                 # relatório executivo (fonte editável)
├── mapa_agentes_ia.html                # saída renderizada (gerar localmente)
├── notebooks/
│   └── analise_exploratoria.ipynb      # análises, gráficos e evidências intermediárias
├── docs/
│   ├── roteiro_pitch_executivo.md      # roteiro-base para vídeo de até 5 minutos
│   └── revisao_fase1.md                # registro das correções e pendências
├── styles/
│   ├── report.css                      # estilos do HTML
│   └── preamble.tex                    # ajustes do PDF
├── dados/                              # CSVs locais; não versionar
└── .gitignore
```

## Base de dados

Dataset: **Brazilian E-Commerce Public Dataset by Olist**, com aproximadamente 100 mil pedidos de 2016 a 2018.

1. Baixe os arquivos CSV no Kaggle.
2. Extraia os nove arquivos originais para `dados/`.
3. Mantenha os nomes originais, por exemplo `olist_orders_dataset.csv`.

Os dados brutos não são incluídos neste repositório. O notebook documenta o período, a unidade de análise e as principais limitações. Os indicadores são históricos e observacionais; não devem ser interpretados como retrato da operação atual nem como prova de causalidade.

## Como reproduzir

Requisitos: Python 3, Jupyter, `pandas`, `numpy`, `matplotlib`, `scipy`, Quarto CLI e, para PDF, uma distribuição LaTeX compatível (por exemplo, TinyTeX).

```bash
# Instalar dependências Python
python -m pip install pandas numpy matplotlib scipy jupyter nbformat

# Executar o notebook
jupyter nbconvert --to notebook --execute --inplace notebooks/analise_exploratoria.ipynb

# Renderizar o relatório
quarto render mapa_agentes_ia.qmd --to html
quarto render mapa_agentes_ia.qmd --to pdf
```

O HTML é um artefato gerado a partir do `.qmd`. Após qualquer alteração no relatório, regenere-o antes de fazer commit. Não mantenha uma versão HTML antiga junto de uma fonte atualizada.

## Agentes propostos

1. **Inteligência de Reviews** — classifica avaliações e identifica temas recorrentes.
2. **Risco de Entrega** — interpreta sinais de risco e apoia ações preventivas.
3. **Performance de Vendedores** — contextualiza indicadores e recomenda investigação/melhoria.
4. **Atendimento ao Cliente** — responde dúvidas com dados e políticas autorizadas e escala exceções.

As decisões comerciais e os casos de maior impacto permanecem sujeitos à validação humana.

## Entregáveis e status da Fase 1

- [x] Relatório executivo com diagnóstico, oportunidades, agentes e limitações.
- [x] Mapa de agentes com objetivo, problema, usuários e benefício esperado.
- [x] Arquitetura conceitual com fontes, pipeline, entradas, saídas, consumidores e controles.
- [x] Prompts estruturados com persona, objetivo, atividades, restrições e formato de saída.
- [ ] Vídeo executivo de até 5 minutos — roteiro-base disponível em `docs/roteiro_pitch_executivo.md`; gravação e inclusão do link ainda pendentes.

## Evolução para a Fase 2

A próxima etapa deverá aprofundar o diagnóstico de processos (SIPOC/Process Mining), priorizar oportunidades (A.G.E.N.T.), modelar objetivos e intenções (BDI/iStar), justificar a topologia multiagente e demonstrar o valor da solução. A escolha de ferramentas deverá ocorrer depois da validação do processo e do contrato de valor com o negócio.

## Cuidados e limites

- Não há integração em tempo real no projeto atual.
- O dataset não contém dados de custos de atendimento, volume de chamados ou conversão.
- Indicadores de vendedores devem considerar período e tamanho da amostra.
- Correlações não comprovam causalidade.
- Previsões e classificações precisam ser validadas em dados não utilizados no desenvolvimento.
- Ações que afetem clientes, vendedores, reembolsos ou políticas exigem governança e, quando aplicável, aprovação humana.
