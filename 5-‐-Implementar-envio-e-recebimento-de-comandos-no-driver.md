# Introdução 

Nesta tarefa implementamos um driver completo que lê da porta serial e escreve na porta serial, atráves de pseudo arquivo criado no /sys/.

# Breve fundamento teórico

A função usb_bulk_msg foi peça fundamental nas tarefas 3, 4 e 5. Ela é uma chamada da API do kernel Linux utilizada para realizar transferências síncronas de dados entre o host e um dispositivo USB atráves de endpoints do tipo bulk (massa). A seguir os seus parâmetros.

```
int usb_bulk_msg(struct usb_device * usb_dev,
                  unsigned int pipe,
                  void * data,
                  int len, 
                  int * actual_length, 
                  int timeout)

```

- usb_dev: ponteiro para o dispostivo usb 
- pipe: endereço do endpoint
- data: buffer de dados para a trasnferência
- len: tamanho do buffer
length in bytes of the data to send
actual_length: ponteiro para variável que receberá o número real de bytes transferidos
timeout: tempo de espera, em ms, para a mensagem ser lido por completo

# Demonstração do driver funcionando

https://github.com/user-attachments/assets/7e49c271-aed4-4f0a-ac2e-c1f7e87a3229


# Atribuição de tarefas

Código: Marcelo Peter, Richard Auzier e Rivanildo Duarte

Relatório: Marcelo Peter e Richard Auzier
