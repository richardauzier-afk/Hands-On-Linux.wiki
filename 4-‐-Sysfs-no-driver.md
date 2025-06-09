
Descreva brevemente o que é o sysfs.
Descreva os atributos da struct kobj_attribute
Liste os seus 4 atributos e explique as suas funções
Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)

# Introdução

Esta tarefa consiste em implementarmos um driver que lê o valor do led e ldr a partir de um pseudo arquivo criado em /sys/kernel/smartlamp.


# Breve fundamento teórico

O sysfs é um sistema de arquivos virtual criado pelo kernel Linux para exportar informações sobre subsistemas do kernel, dispositivos de hardware e drivers. Ele permite que programas e usuárias acessem dados do kernel de forma estruturada e organizada.

A struct kobj_attribute é utilizada no kernel Linux para criar atributos (arquivos) em sysfs associados ao um objeto to tipo kobject. Ela possui os seguintes atributos

- _struct attribute attr_: Representa o próprio atributo, ou seja, o arquivo que será criado no sysfs
- _ssize_t(*show)(struct kobject *kobj, struct kobj_attribute *attr, char *buf)_: Ponteiro para a função chamada quando o atributo é lido (por exemplo, cat). Preenche o buffer buf com a informação a ser exibida e retornar o número de bytes escritos.
- _ssize_t(* store)(struct kobject *kobj, struct kobj_attribute *attr, const char *buf, size_t count)_: Ponteiro para a função chamada quando o atributo é lido (por exemplo, echo)

# Atribuição das tarefas

Código: Richard Auzier, Marcelo Peter e Rivanildo

Relatório: Richard Auzier