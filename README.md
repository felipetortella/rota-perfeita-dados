# Rota Perfeita — dados offline

Arquivos que o app Android offline do Rota Perfeita baixa pelo Wi-Fi para funcionar
sem internet. Não há código aqui: só dados públicos, recortados por região.

## Releases

Cada release traz os arquivos de uma região:

- `mapa-<regiao>-z14.pmtiles`: mapa de fundo em [PMTiles](https://docs.protomaps.com/pmtiles/),
  zoom 0 a 14, recortado do [Protomaps Basemap](https://docs.protomaps.com/basemaps/downloads).

As rotas usam os arquivos do [BRouter](https://brouter.de/brouter/segments4/), baixados
direto de lá.

## Licença e créditos

Mapa © [colaboradores do OpenStreetMap](https://www.openstreetmap.org/copyright),
disponível sob a [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/),
e Natural Earth (domínio público). Montado pelo Protomaps Basemap.
