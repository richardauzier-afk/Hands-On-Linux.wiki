Nesta etapa, conectamos o dispositivo ESP32 na porta USB do notebook, abrimos o terminal e executamos o comando **lsusb** para mostrar as informações do dispositivo conectado, a fim de verificarmos o **Vendor ID** e o **Product ID**. Em seguida, modificamos o arquivo **probe.c** antes de iniciarmos a instalação do driver customizado para o ESP32. Conforme a figura a seguir:


![Indetificando-device](https://github.com/user-attachments/assets/d00645e3-138b-4ade-a267-727d99e1fab7)


Agora, nesta parte, vamos usar o comando "nano probe.c" para abrir o arquivo no editor de texto do Linux e inserir os dois endereços do Vendor ID e do Product ID dentro do arquivo, conforme mostrado na imagem abaixo.


![motificando-o-arquivo-probe](https://github.com/user-attachments/assets/0fe907f8-a962-4559-a49a-335469981608)


Para continuarmos, precisamos modificar o arquivo "Makefile",então novamente vamos abrir o arquivo usando o "nano Makefile" 
