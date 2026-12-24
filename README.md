# SafeDoor

**Português** · [English](README.en.md)

Controle de porta com Arduino que abre e fecha conforme a luminosidade, avisa quando há visitantes e pode ser comandado por um aplicativo feito no MIT App Inventor, via Bluetooth.

![Arduino UNO](https://img.shields.io/badge/Arduino-UNO-00878F?logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white)

> **Status:** os comandos de voz enviam `PF`, `PA` e `VL`, mas o código do Arduino só reconhece os comandos de `A` a `G`. Por isso, trancar, destrancar e ativar o modo visitante por voz ainda não funcionam na placa.

## Funcionalidades

- Abertura e fechamento automáticos pelo sensor de luz (LDR)
- Controle manual da porta pelo aplicativo
- Campainha que avisa "visitante detectado" no celular
- Modo visitante de 10 segundos, que depois restaura o estado do alarme
- Alarme acionado ao agitar o celular
- LEDs que indicam o estado da porta e do alarme

## Tecnologias

| Camada | Escolha |
|---|---|
| Placa | Arduino UNO, programado em C++ com a biblioteca `Servo` |
| Aplicativo | MIT App Inventor, com reconhecimento e síntese de voz |
| Comunicação | Bluetooth, pela porta serial a 9600 baud |

## Montagem

| Componente | Pino |
|---|---|
| Botão da campainha | 2 |
| Buzzer | 8 |
| Servo motor | 9 |
| LED vermelho do alarme | 10 |
| LED verde do alarme | 11 |
| LED vermelho da porta | 12 |
| LED verde da porta | 13 |
| Sensor LDR | A2 |

- [Imagem da montagem no Tinkercad](https://ibb.co/sJ1s44V4)
- [Blocos do App Inventor](https://ibb.co/G4RyhND1)

## Como executar

1. Monte o circuito conforme a tabela acima.
2. Abra `safeDoor.cpp` na Arduino IDE e envie o código para a placa.
3. Importe `SafeDoor.aia` no [MIT App Inventor](https://appinventor.mit.edu/) e instale o aplicativo no celular.
4. Pareie o celular com o módulo Bluetooth e conecte pelo aplicativo.

## Comandos

A placa recebe os comandos pela porta serial ou por Bluetooth:

| Comando | Ação |
|---|---|
| `A` | Fecha a porta |
| `B` | Abre a porta |
| `C` | Liga o alarme |
| `D` | Desliga o alarme |
| `E` | Ativa o modo visitante |
| `F <valor>` | Ajusta o buzzer |
| `G 0` ou `G 1` | Desliga ou liga o controle automático |

Quando a campainha toca, a placa envia `VD` ao aplicativo. No modo automático, a porta reage ao limiar 500 do sensor de luz.

---

Desenvolvido por [Maria Brito](https://dudabrito.netlify.app/)
