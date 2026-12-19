# MVP — Análise de Dados e Boas Práticas

**Perfil do brasileiro quanto à cobertura de plano de saúde (PNS 2019)**

Autor: Isaías Silva Cordeiro (matrícula 4052026000288)
Pós-graduação em Ciência de Dados e Analytics, PUC-Rio

## Objetivo

Descrever quantos brasileiros não têm plano de saúde médico e como esse grupo se distribui por renda domiciliar per capita, tipo de área, idade e sexo, usando os microdados da Pesquisa Nacional de Saúde (PNS) 2019, do IBGE. O trabalho cobre exploração e preparação dos dados; não há modelo preditivo.

## Perguntas

- **H1 (principal):** mais de 50% da população brasileira não tem plano de saúde médico.
- **H2 (pergunta descritiva):** na mesma faixa de renda domiciliar per capita, a proporção sem plano é menor na Capital do que no Resto da UF, e de quanto?
- Perguntas descritivas de apoio sobre a distribuição por renda, idade e sexo e sobre o número de pessoas em cada recorte.

## Arquivos

| Arquivo | O que é |
|---|---|
| `MVP_V8_Perfil_cobertura_plano_saude_PNS2019.ipynb` | Notebook principal: problema, dados, preparação, figuras, decisões D1 a D3, conclusões e checklist |
| `preparar_subconjunto_pns2019.ipynb` | Gera o subconjunto de colunas a partir dos microdados originais do IBGE |
| `dados/pns2019_subconjunto.csv.gz` | Subconjunto usado pelo notebook (15 colunas, 293.726 linhas) |

## Como executar

1. Abra o notebook principal no Google Colab (ou em Jupyter com Python 3).
2. Execute as células em ordem (Ambiente de execução > Executar tudo).
3. Os dados são lidos diretamente do endereço "Raw" deste repositório; não é preciso baixar nada nem usar arquivos locais.

Bibliotecas: pandas, NumPy e Matplotlib. As versões usadas aparecem na seção 3 do notebook.

## Fonte dos dados

IBGE. Pesquisa Nacional de Saúde 2019, microdados: <https://ftp.ibge.gov.br/PNS/2019/Microdados/>.

## Observações

- Os percentuais usam o peso amostral do morador (`V00281`); a amostra sem peso é mostrada como comparação.
- O subconjunto não inclui a variável de estrato do plano amostral, portanto não há margem de erro: os percentuais ponderados são estimativas pontuais.
- Os resultados descrevem a população brasileira em 2019, não clientes de nenhuma empresa, e mostram associação, não causa.
