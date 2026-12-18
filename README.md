[README.md](https://github.com/user-attachments/files/36571114/README.md)
# Mapa de Qualidade de Sinal (RSSI)

Projeto que lê um arquivo CSV com medições de sinal e gera um mapa interativo em HTML. Basta abrir o arquivo no navegador, no computador ou no celular, sem instalar nada.

**Ver o mapa:** https://paulo-benicio.github.io/TesteMapa_POC/

## O que o mapa mostra

- Pontos coloridos conforme a qualidade do sinal: verde (bom), laranja (regular), vermelho (ruim) e cinza (sem leitura).
- Uma camada para cada tipo de rede (3G, 4G, SAT), que dá para ligar e desligar.
- Um mapa de calor baseado na intensidade do sinal, que começa desligado.
- Os detalhes de cada ponto (status, rede, RSSI e coordenadas) ao passar o mouse ou tocar nele.
- Três fundos de mapa à escolha: Ruas, Satélite e Topográfico.

## Como os dados são tratados

Antes de montar o mapa, o script faz uma limpeza básica:

- Remove espaços extras e linhas duplicadas.
- Troca o `-` no campo de status por "Desconhecido".
- Considera `rssi = 0` como leitura inválida, já que o sinal real em dBm é sempre negativo.
- Descarta linhas sem coordenadas ou com coordenadas fora do intervalo válido.

## Classificação do sinal

| Faixa | RSSI | Cor |
|---|---|---|
| Bom | -70 dBm ou mais | Verde |
| Regular | de -71 a -90 dBm | Laranja |
| Ruim | abaixo de -90 dBm | Vermelho |

Esses limites são um ponto de partida e podem ser ajustados em `LIMIARES_RSSI`, no começo do `mapa_sinal.py`.
