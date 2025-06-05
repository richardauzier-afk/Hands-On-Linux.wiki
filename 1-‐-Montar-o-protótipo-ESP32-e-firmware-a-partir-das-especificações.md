# Introdução




O firmware é um software desenvolvido para controlar aspectos básicos do hardware. No nosso contexto escrevemos um firmware para o esp32 para controlar um led e um ldr. Isso é feito via comunicação serial


O firmware foi desenvolvido a partir do arquivo _smartlamp.ino_. Nele encontramos as funções padrão setup(), loop() e as nossas funções:
* processComand(): responsável por lidar com os comandos inseridos pela(o) usuária(o)
* ledUpdate(): responsável por atualizar o valor do led
* ldrGetValue(): responsável por buscar o valor do ldr

### Atribuição das tarefas
*  **Firmware**: Richard Auzier
*  **Montagem do protótipo**: Marcelo Peter e Rivanildo
*  **Escrita dessa Wiki**: Richard Auzier








