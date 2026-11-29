[🇺🇸 English](README.md) | [🇧🇷 Português](README-pt.md)

# Shapefile-das-Regiões-de-Saúde-do-Estado-do-Rio-de-Janeiro
### Base vetorial das 9 Regiões de Saúde segundo a divisão oficial da SES-RJ
![capa](capa.png)
---

## 1. Contextualização
* Diante da dificuldade em localizar arquivos vetoriais prontos e topologicamente atualizados com as **9 Regiões de Saúde do Estado do Rio de Janeiro**, este repositório disponibiliza a malha consolidada a partir da base municipal oficial do **IBGE (2024)** e da regionalização definida pela **Secretaria de Estado de Saúde (SES-RJ)**
* Para construir a camada, realizou-se o levantamento nominal dos 92 municípios fluminenses por região administrativa de saúde, seguido da classificação via expressão condicional (`CASE WHEN`) na **Calculadora de Campo** do **QGIS** e da agregação geométrica por meio da ferramenta **Dissolver**.

Este repositório reúne:
- **Arquivos vetoriais prontos para download:** a malha agregada com os 9 polígonos das Regiões de Saúde e a malha municipal contendo o campo categórico correspondente;
- **Reprodutibilidade:** a expressão SQL utilizada na classificação e o passo a passo visual do geoprocessamento no QGIS.
---

## 2. Metodologia (QGIS)
### Passo 1: Classificação na Calculadora de Campo
* Na Tabela de Atributos da malha municipal do IBGE (`NM_MUN`), criou-se um novo campo de texto (`REG_SAUDE`) utilizando a expressão condicional disponibilizada no final do repositório.
### Passo 2: Agregação Espacial (Dissolver)
* Com a edição salva na tabela de atributos, os limites municipais internos foram fundidos acessando Vetor > Ferramentas de Geoprocessamento > Dissolver > e selecionando o campo REG_SAUDE como parâmetro de agregação é gerado um novo arquivo vetorial com os polígonos das regiões de saúde.
---

## 3. Shapefiles
* Shapefile zipado das divisões municipais do IBGE com a coluna das Regiões de Saúde do estado, antes de usar o dissolver: [RJ_MUN_IBGE.7z](RJ_MUN_IBGE.7z).
* Shapefile zipado dos polígonos gerados após a função dissolver: [REG_SAUDE_EstRJ.7z](REG_SAUDE_EstRJ.7z).
---

## 4. Fontes de Dados
* Malha Municipal: Instituto Brasileiro de Geografia e Estatística (IBGE) — Malha Territorial 2024 (SIRGAS 2000).
* Divisão Regional de Saúde: Secretaria de Estado de Saúde do Rio de Janeiro (SES-RJ, 2020).
---

### Expressão SQL utilizada para segregação das regiões de saúde:
```sql
CASE 
  WHEN "NM_MUN" IN ('Araruama', 'Armação dos Búzios', 'Arraial do Cabo', 'Cabo Frio', 'Casimiro de Abreu', 'Iguaba Grande', 'Rio das Ostras', 'São Pedro da Aldeia', 'Saquarema') THEN 'Baixadas Litoraneas'
  WHEN "NM_MUN" IN ('Angra dos Reis', 'Mangaratiba', 'Paraty') THEN 'Ilha Grande'
  WHEN "NM_MUN" IN ('Areal', 'Comendador Levy Gasparian', 'Engenheiro Paulo de Frontin', 'Mendes', 'Miguel Pereira', 'Paracambi', 'Paraíba do Sul', 'Paty do Alferes', 'Sapucaia', 'Três Rios', 'Vassouras') THEN 'Centro-Sul'
  WHEN "NM_MUN" IN ('Barra do Piraí', 'Barra Mansa', 'Itatiaia', 'Pinheiral', 'Piraí', 'Porto Real', 'Quatis', 'Resende', 'Rio Claro', 'Rio das Flores', 'Valença', 'Volta Redonda') THEN 'Medio Paraiba'
  WHEN "NM_MUN" IN ('Belford Roxo', 'Duque de Caxias', 'Itaguaí', 'Japeri', 'Magé', 'Mesquita', 'Nilópolis', 'Nova Iguaçu', 'Queimados', 'Rio de Janeiro', 'São João de Meriti', 'Seropédica') THEN 'Metropolitana I'
  WHEN "NM_MUN" IN ('Itaboraí', 'Maricá', 'Niterói', 'Rio Bonito', 'São Gonçalo', 'Silva Jardim', 'Tanguá') THEN 'Metropolitana II'
  WHEN "NM_MUN" IN ('Aperibé', 'Bom Jesus do Itabapoana', 'Cambuci', 'Cardoso Moreira', 'Italva', 'Itaocara', 'Itaperuna', 'Laje do Muriaé', 'Miracema', 'Natividade', 'Porciúncula', 'Santo Antônio de Pádua', 'São José de Ubá', 'Varre-Sai') THEN 'Noroeste'
  WHEN "NM_MUN" IN ('Campos dos Goytacazes', 'Carapebus', 'Conceição de Macabu', 'Macaé', 'Quissamã', 'São Fidélis', 'São Francisco de Itabapoana', 'São João da Barra') THEN 'Norte'
  WHEN "NM_MUN" IN ('Bom Jardim', 'Cachoeiras de Macacu', 'Cantagalo', 'Carmo', 'Cordeiro', 'Duas Barras', 'Guapimirim', 'Macuco', 'Nova Friburgo', 'Petrópolis', 'Santa Maria Madalena', 'São José do Vale do Rio Preto', 'São Sebastião do Alto', 'Sumidouro', 'Teresópolis', 'Trajano de Moraes') THEN 'Serrana'
  ELSE 'Verificar' 
END
