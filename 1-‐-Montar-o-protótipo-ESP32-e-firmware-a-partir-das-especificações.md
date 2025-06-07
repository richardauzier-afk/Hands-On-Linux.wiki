# Introdução

Esta wiki descreve dois processos principais: a montagem do protótipo e a codificação do firmware.

O protótipo é uma montagem simples de um circuito para o acionamneto de um led e um resistor ldr. Para montagem do protótipo utilizamos os seguintes componentes: uma protoboard, um led, um ldr e um resistor. O firmware é um software desenvolvido para controlar o acionamneto do led e do resistor ldr, ouseja, aspectos básicos do hardware. No nosso contexto escrevemos um firmware para a placa esp32 com o objetivo de controlar um led e um ldr. Isso é feito através via comunicação serial, utilizando um conjunto de comandos que possibilita ter o controle e obter a intensidade do led assim como do ldr.

# Lista de Materiais

- Esp32
- Protoboard
- Jumpers
- 1 ldr
- 1 led
- 1 resistores


# Metodologia

## Processo de montagem do protótipo

A seguir as portas do Esp32 utilizadas:

- GPIO 26: para o led
- GPIO 34 para o ldr

Para o led utilizamos a porta 26 e um resistor de 10k. A porta GPIO 26 alimenta diretamente o led com uma tensão 3.3v.
Para o ldr utilizamos a porta 34 e um resistor de 10k. A porta GPIO 34 alimenta diretamente o led com uma tensão 3.3v.

A seguir a foto do protótipo implementado.

![montagem_prototipo](https://github.com/user-attachments/assets/90c0b1e1-c741-4351-ac1e-0a71e229a88e)


### Codificação do firmware

O firmware foi desenvolvido, no Arduino IDE, a partir do arquivo _smartlamp.ino_. 
Nele encontramos as funções padrão setup(), loop() e as nossas funções:

* **processComand()**: responsável por lidar com os comandos inseridos pela(o) usuária(o)
* **ledUpdate()**: responsável por atualizar o valor do led
* **ldrGetValue()**: responsável por buscar o valor do ldr

A usuária irá controlar o led e ldr via comunicação serial usando os seguintes comandos:

- **SET_LED x**: responsável por modificar a intensidade do led (o valor de x precisa estar entre 0 e 100)
- **GET_LED**: responsável por obter o valor da intensidade atual do led
- **GET_LDR**: responsável por obter o valor da luminosidade do ambiente

Para sabermos se o comando foi executado com sucesso ou se houve algum erro, utilizamos saídas padronizadas.

- **RES SET_LED 1**: o valor inserido é válido 
- **RES SET_LED -1**: o valor inserido é inválido 
- **ERR Unkown command**: o comando é inválido
- **RES GET_LED _valor_atual_**: a usuária recebe o valor atual do led
- **RES GET_LDR _valor_atual_**: a usuária recebe o valor atual do ldr


# Passo a passo para testes de funcionamento do protótipo implementado

Com o protótipo implementado e conectado no seu computador.

1 - Abra o arquivo _smartlamp.ino_ no arduino IDE.

2 - Carregar o firmware desenvolvido para a Esp32.

3 - Na serial monitor da IDE Arduino, experimente brincar enviando comandos no monitor serial da IDE.

Quer modificar a intensidade do led?

```
SET_LED 50
```

Quer saber o valor atual do led?

```
GET_LED
```

Quer saber a luminosidade do ambiente?

```
GET_LDR
```



### Atribuição das tarefas


*  **Montagem do protótipo**: Marcelo Peter, Rivanildo e Richard Auzier
*  **Firmware**: Richard Auzier
*  **Escrita dessa Wiki**: Richard Auzier
*  **Revisão da Wiki**: Rivanildo








