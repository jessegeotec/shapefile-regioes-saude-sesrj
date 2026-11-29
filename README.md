[🇺🇸 English](README.md) | [🇧🇷 Português](README-pt.md)

# Shapefile-das-Regiões-de-Saúde-do-Estado-do-Rio-de-Janeiro
### Base vetorial das 9 Regiões de Saúde segundo a divisão oficial da SES-RJ
![capa](capa.png)
---

## 1. Contextualização
* Visto que não consegui encontrar facilmente os dados vetoriais georreferenciados das 9 divisões de saúde do estado do Rio de Janeiro, precisei manualmente consultar as informações no SES-RJ para checar a quais municípios cada uma das regiões faziam parte, e com isso, através da calculadora de campo do QGIS e de um código em SQL usando as funções WHEN, THEN e ELSE, além da função dissolver, consegui compilar por área os polígonos de cada uma das áreas, contendo cada um dos seus municipios através da malha municipal disponibilizada pelo IBGE (2024).
* Disponibilizo abaixo o código SQL que utilizei para tal segregação, além de prints de como vcoê pode fazer.
* Também disponibilizo para download os shapes com as regiões já divididas, assim como o arquivo dos municipios com a coluna apresentando cada uma das suas categorias.
