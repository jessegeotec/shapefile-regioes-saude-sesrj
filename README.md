[🇺🇸 English](README.md) | [🇧🇷 Português](README-pt.md)

# Rio-de-Janeiro-State-Health-Regions-Shapefile
### Vector dataset of the 9 Health Regions according to the official SES-RJ division
![capa](capa.png)
---

## 1. Background
- Given the difficulty in finding ready-to-use and topologically updated vector files for the **9 Health Regions of the State of Rio de Janeiro**, this repository provides a consolidated layer built from the official **IBGE (2024)** municipal mesh and the regionalization defined by the **State Secretariat of Health (SES-RJ)**.
- To construct the layer, all 92 municipalities in Rio de Janeiro were mapped to their respective administrative health regions, followed by classification via a conditional expression (`CASE WHEN`) in the **QGIS Field Calculator** and geometric aggregation using the **Dissolve** tool.

This repository includes:
- **Ready-to-download vector files:** the aggregated layer with the 9 Health Region polygons and the municipal layer containing the corresponding categorical field;
- **Reproducibility:** the SQL expression used for classification and a visual step-by-step guide of the geoprocessing workflow in QGIS.
---

## 2. Methodology (QGIS)
### Step 1: Classification in the Field Calculator
- In the Attribute Table of the IBGE municipal layer (`NM_MUN`), a new text field (`REG_SAUDE`) was created using the conditional expression provided at the end of this repository.
### Step 2: Spatial Aggregation (Dissolve)
- With the edits saved in the attribute table, internal municipal boundaries were merged by navigating to **Vector > Geoprocessing Tools > Dissolve** and selecting the `REG_SAUDE` field as the dissolve parameter, generating a new vector file with the health region polygons.
---

## 3. Shapefiles
- Zipped shapefile of the IBGE municipal boundaries containing the state's Health Regions column, prior to applying the dissolve tool: [RJ_MUN_IBGE.7z](RJ_MUN_IBGE.7z).
- Zipped shapefile of the polygons generated after applying the dissolve tool: [REG_SAUDE_EstRJ.7z](REG_SAUDE_EstRJ.7z).
---

## 4. Data Sources
- Municipal Mesh: Brazilian Institute of Geography and Statistics (IBGE) — 2024 Territorial Mesh (`SIRGAS 2000`).
- Regional Health Division: Rio de Janeiro State Secretariat of Health (SES-RJ, 2020).
---

### SQL expression used to classify the health regions:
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
