# Painel Power BI: Saúde Mental de Adolescentes (PeNSE 2019)

Painel executivo em Power BI do projeto **Observatório Estatístico de Saúde Mental e Vulnerabilidades Psicossociais**, apresentado no FMU Tech Inovação 2026.2 (ODS 3: Saúde e Bem-Estar).

O painel é a camada visual do projeto: os números são calculados no código Python deste repositório (com o desenho amostral complexo do IBGE) e o Power BI organiza esses resultados para leitura rápida por gestores escolares e secretarias de educação.

<!-- Print: imagens/01_panorama.png (adicionar depois) -->

## Que pergunta o painel responde

> Não ter amigos próximos aumenta a chance de o adolescente avaliar a própria vida de forma negativa, mesmo levando em conta idade, família, tipo de escola e bullying?

E, de forma prática: **quais grupos de alunos e quais estados precisam de mais atenção** em ações de apoio psicossocial.

Principais leituras do painel:

- **17,7%** dos alunos de 13 a 17 anos relatam sofrimento frequente (quase 1 em cada 5).
- Entre quem **não tem amigos próximos**, a taxa é **31,5%**, contra 17,1% de quem tem.
- No modelo ajustado, não ter amigos próximos está associado a **1,77 vez a chance** de sofrimento frequente (IC 95%: 1,48 a 2,12).
- O sofrimento cresce com o **acúmulo de vulnerabilidades**: de 6% (nenhuma) a 60% (4 ou mais). 11% dos alunos acumulam 3 ou mais.
- Entre os 27 estados, com correção de Holm, só **Mato Grosso do Sul** fica acima da média do Brasil.

São associações, não causas, e falam sempre de grupos, nunca de um aluno.

## Fonte dos dados

- **PeNSE 2019**, Pesquisa Nacional de Saúde do Escolar (IBGE / Ministério da Saúde): 124.898 alunos de 13 a 17 anos, de escolas públicas e privadas.
- Todas as estimativas usam o desenho amostral complexo (peso, estrato, escola e pós-estratificação) e trazem intervalo de confiança de 95%.
- O código foi validado contra 2.760 estimativas oficiais do IBGE: 93% tiveram diferença menor que 0,1 ponto percentual.
- **Sofrimento frequente**: o aluno relatou pelo menos 4 de 5 sentimentos negativos (tristeza, preocupação, irritação, sentir que ninguém se importa e que a vida não vale a pena) na maioria das vezes ou sempre nos últimos 30 dias.

O painel lê as tabelas agregadas da pasta [`dados/`](dados/), geradas pelo código do repositório. Por isso os números do Power BI são os mesmos do app em Streamlit.

| Arquivo | Conteúdo |
|---|---|
| `pbi_panorama.csv` | Indicador geral e cada sentimento separado, com IC 95% |
| `pbi_acumulo.csv` | Sofrimento frequente por número de vulnerabilidades |
| `pbi_uf.csv` | Resultado por estado, diferença para o Brasil e p-valor com correção de Holm |
| `pbi_grupos.csv` | Sofrimento frequente por grupo (sexo, idade, escola, amigos, bullying, família) |
| `pbi_fatores_or.csv` | Razões de chance (OR) ajustadas da regressão logística |

## Páginas e visuais

### 1. Panorama

<!-- Print: imagens/01_panorama.png (adicionar depois) -->

- 4 cartões de destaque: 17,7% com sofrimento frequente; 31,5% x 17,1% (sem e com amigos próximos); 60% entre quem acumula 4 ou mais vulnerabilidades; 11% dos alunos com 3 ou mais.
- Gráfico de colunas **"Quanto mais vulnerabilidade, mais sofrimento"**, com barras de erro (IC 95%) e as faixas de maior risco destacadas em bordô.
- Gráfico de barras por **UF** comparado à média do Brasil, com barras de erro, cor por situação (acima, abaixo ou sem diferença) e dica de ferramenta personalizada.
- Segmentação por **Região**.

### 2. Quem está mais exposto

<!-- Print: imagens/02_quem_esta_mais_exposto.png (adicionar depois) -->

- **Sofrimento frequente por grupo**: pares de grupos (ex.: meninas 27% x meninos 8%), com o grupo mais exposto em destaque e IC 95%.
- **Associação ajustada (OR)**: efeito de cada fator controlando pelos demais, com linha de referência em OR = 1.
- Texto de leitura no topo, reforçando que é associação, não causa.

### 3. Sobre os dados

<!-- Print: imagens/03_sobre_os_dados.png (adicionar depois) -->

- Ficha técnica: definição do indicador, fonte, desenho amostral, correção de Holm e validação.
- Tabela com cada sentimento separado e seus intervalos de confiança.

## Ferramentas e técnicas

- **Power Query**: importação dos CSVs (separador `;`, decimal com vírgula), ajuste de tipos e renomeação de colunas.
- **DAX**: medidas para formatação condicional (cor por situação da UF, destaque das faixas de maior risco, cor por grupo e por fator) e texto da dica de ferramenta por estado. O arquivo [`medidas_dax.dax`](medidas_dax.dax) traz também medidas ponderadas pelo peso amostral para quem quiser montar o painel direto sobre a base completa (`data/processed/analitica_pense2019.csv.gz`).
- **Visualização**: barras de erro com IC 95%, formatação condicional, segmentação, dica de ferramenta personalizada e tema próprio ([`tema_observatorio.json`](tema_observatorio.json), paleta bordô e cinza).
- **Estatística (no Python, fora do Power BI)**: estimadores para amostragem complexa, regressão logística e correção de Holm para comparações múltiplas.

## Como abrir

1. Instale o **Power BI Desktop** (gratuito, Windows), pela Microsoft Store ou pelo site da Microsoft.
2. Baixe este repositório (botão **Code > Download ZIP**) ou só o arquivo [`Dashboard_Saude_Mental.pbix`](Dashboard_Saude_Mental.pbix).
3. Abra o `.pbix` no Power BI Desktop. Os dados já estão importados no arquivo, então o painel abre sem configurar nada.
4. Para atualizar a partir dos CSVs, use **Página Inicial > Transformar dados > Configurações da fonte de dados** e aponte cada tabela para os arquivos da pasta `dados/`.

## Limitações

- Estudo transversal e de autorrelato: mostra associação, não causa.
- A PeNSE entrevista só quem está matriculado na escola; adolescentes fora da escola ficam de fora.
- O índice de acúmulo de vulnerabilidades é exploratório (não estava no protocolo inicial).

## Créditos

Projeto em grupo do Bacharelado em Estatística da FMU, FMU Tech Inovação 2026.2.
Repositório mantido por Pablo Rikelme ([github.com/myrddinduw](https://github.com/myrddinduw)).

Se você precisa conversar, o CVV atende pelo telefone 188, 24 horas.
