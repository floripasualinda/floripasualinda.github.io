# Balneabilidade de Florianópolis, em dados abertos

Todos os pontos em que o IMA-SC (Instituto do Meio Ambiente de Santa Catarina) analisa a água em Florianópolis, com as coordenadas e o resultado de cada relatório. Compilado pelo [Floripa Sua Linda](https://floripasualinda.com.br/), o guia local de Florianópolis em português, espanhol e inglês.

Página: [floripasualinda.github.io](https://floripasualinda.github.io/) · Mapa: [português](https://floripasualinda.com.br/balneabilidade/mapa/), [español](https://floripasualinda.com.br/es/balneabilidad/mapa/), [English](https://floripasualinda.com.br/en/water-quality/map/)

| Fonte | O que tem |
|---|---|
| [JSON ao vivo](https://floripasualinda.com.br/wp-json/fsl/v1/water-map) | o status atual de cada ponto; um resultado velho demais é retirado |
| [dados/pontos.csv](dados/pontos.csv) | cada ponto de coleta: número, praia, local, latitude, longitude, página |
| [dados/relatorios/](dados/relatorios) | um CSV por relatório do IMA-SC, com a data no nome: o que o relatório encontrou (própria, imprópria), a data da coleta e o último dia em que o resultado valeu |
| [dados/locais.csv](dados/locais.csv) | cada praia, trilha, cachoeira, bairro e evento do guia, por idioma |

Um arquivo em `dados/relatorios/` é um registro com data, não a água de hoje: para isso, use o JSON ao vivo ou o mapa.

Vai usar os dados? Cite o IMA-SC pelos resultados e coloque um link para [floripasualinda.com.br](https://floripasualinda.com.br/) pela compilação. Fonte oficial: [balneabilidade.ima.sc.gov.br](https://balneabilidade.ima.sc.gov.br/).
