# Introdução

O firmware é um software desenvolvido para controlar aspectos básicos do hardware. No nosso contexto escrevemos um firmware para a placa esp32 com o objetivo de controlar um led e um ldr via. Isso é feito através via comunicação serial, utilizando um conjunto de comandos que possibilita ter o controle e obter a intensidade do led assim como do ldr.

# Materiais

- esp32
- Protoboard
- Jumpers
- 1 ldr
- 1 led


# Metodologia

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
- **RES GET_LED Y**: a usuária recebe o valor atual do led
- **RES GET_LDR Z**: a usuária recebe o valor atual do ldr


# Exemplos

Com o protótipo montado e conectado no seu computador, abra o arquivo _smartlamp.ino_ no arduino IDE.

Experimente brincar com os comandos no monitor serial da IDE.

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
*  **Firmware**: Richard Auzier
*  **Montagem do protótipo**: Marcelo Peter e Rivanildo
*  **Escrita dessa Wiki**: Richard Auzier








