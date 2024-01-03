# 1. Introdução
## 1.1 Finalidade
Este projeto tem como finalidade suprir a necessidade de controle e gerenciamento da entrega e posse das chaves dos setores em escola.
## 1.2 Escopo

# 2. Visão dos Casos de Uso
![image](https://github.com/mcslre/Controle_chaves/assets/146750051/1337839f-ac4a-4f5b-a6af-b8f6d60ef01a) 

## 2.1 Atores de Casos de Uso

| Ator | Descrição |
| ------------- | ------------- |
| Vigilante  | Autoriza a chave. |
| Professor | Irá realizar o pedido da chave e poderá ceder uma autorização para os alunos poderem pegar a chave sob sua responsabilidade. |
| Aluno | Entra no sistema e solicita a chave através de uma permissão. |
| Coordenador | O coordenador cede a autorização da chave juntamente com o cadastro de novas chaves.|

## 2.2 Descrições de Casos de Uso
| Ator | Descrição |
| ------------- | ------------- |
| Vigilante  | Notifica entregas atrasadas e cadastra posse das chaves. |
| Professor | Solicita a chave e autoriza os alunos. |
| Aluno | Requisita autorização. |
| Coordenador | Autoriza a chave para todos. |


# Diagrama

![image](https://github.com/mcslre/Controle_chaves/assets/146750051/afd1902d-aa5b-4e3a-8627-8b6a5a0de359)


# 3. Visão Lógica
## 3.1 Classe
![image](https://github.com/mcslre/Controle_chaves/assets/146750051/b3a5267d-6fb3-41b3-97a8-bc22cac4ed46)

# 3.2 Colaboração entre as aulas.
Executar as suas funções no sistema.

## 3.2.1 Cartão CRC
https://docs.google.com/document/d/1LdgVbwPneZXXht2JGAOjDtys6CHttf-38FFDkZLoiRI/edit?usp=drives

## 3.2.2 Lógica das Responsabilidades
Classe : Posse
Responsabilidade : cadastrar() - Cadastrar a posse de uma chave para um usuário.
(O resto está no link acima)
