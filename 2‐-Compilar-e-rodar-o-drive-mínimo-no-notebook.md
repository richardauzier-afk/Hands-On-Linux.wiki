Nesta etapa, conectamos o dispositivo ESP32 na porta USB do notebook, abrimos o terminal e executamos o comando **lsusb** para mostrar as informações do dispositivo conectado, a fim de verificarmos o **Vendor ID** e o **Product ID**. Em seguida, modificamos o arquivo **probe.c** antes de iniciarmos a instalação do driver customizado para o ESP32. Conforme a figura a seguir:


![Indetificando-device](https://github.com/user-attachments/assets/d00645e3-138b-4ade-a267-727d99e1fab7)


Agora, nesta parte, vamos usar o comando "nano probe.c" para abrir o arquivo no editor de texto do Linux e inserir os dois endereços do Vendor ID e do Product ID dentro do arquivo, conforme mostrado na imagem abaixo.


![motificando-o-arquivo-probe](https://github.com/user-attachments/assets/2fcdaf6b-43ff-4545-bf84-82bb8d09d66f)


Para continuarmos, precisamos modificar o arquivo "Makefile". Então, novamente vamos abrir o arquivo usando o comando nano Makefile, para indicarmos o nosso "probe.c". Porém, no Makefile, como o kernel não compila diretamente arquivos ".c", vamos indicar como ".o", pois o kernel trabalha com objetos. A seguir, vamos ilustrar na imagem as mudanças dentro do arquivo da mesma maneira que executamos no Lab-9.

![makefile](https://github.com/user-attachments/assets/97e786f7-a457-4a49-8d73-48a5bec3efcc)


Após executarmos todos os passos anteriores, seguindo corretamente o roteiro e a prática do Lab-9, vamos executar o comando make para buildar nosso driver. Caso tudo esteja correto, teremos uma saída igual à que está na figura abaixo:

![comando-make](https://github.com/user-attachments/assets/ea4e919d-2a13-41c1-8114-12a43676f265)

Nesta etapa, para verificarmos que tudo ocorreu certo, podemos executar o comando "ls" dentro da pasta e verificar que foi criado o arquivo chamado "probe.ko", que é o nosso módulo de instalação do nosso driver USB.
Antes de continuarmos a instalação do nosso driver, vamos executar o comando "lsmod | grep cp210x". Com isso, vamos buscar no sistema de módulos se o módulo padrão do fabricante está instalado. Caso esteja (No nosso caso ele esta instalado conforme mostra na figura anexa), vamos precisar removê-lo usando o comando "sudo rmmod cp210x".
Para verificar se ele foi removido corretamente, vamos repetir o comando "lsmod | grep cp210x". Se a resposta no terminal retornar vazia, significa que foi removido com sucesso. Assim, como vamos demonstrar na figura a seguir:


![instalando-o-novo-drive](https://github.com/user-attachments/assets/7be64272-96ce-4966-b5a7-faefb54f8245)


Agora para finalizar e finalmente instalar nosso driver USB, vamos executar o comando "sudo insmod probe.ko", se não apresentar nenhum erro no terminal significa que esta tudo correto, para verificarmos vamos executar o comando "lsmod | grep probe", então vamos ter uma respo