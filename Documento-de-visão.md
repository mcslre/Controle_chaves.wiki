# 1. Indrodução
## 1.1 Propósito
Este documento possui como propósito suprir a necessidade sobre o controle de chaves do Instituto Federal Campus Angical, com o apoio do professor Mike Araújo.
## 1.2 Escopo 
Este projeto tem como finalidade mostrar como é feito o controle de chaves da escola e qual é a função de cada responsável, gerenciando a entrega e posse das chaves dos setores da escola.

A direção busca uma solução em software para substituir a forma manual de identificação da entrega e posse das chaves aos seus servidores e alunos.

Software, a ser implementado, deve permitir identificar o servidor e/ou aluno de posse da chave, a sim como quando (data e hora) esta for entregue e devolvida. A solução não implementa a reserva de espaços da escola.
# 1.3 Visão Geral
Este documento descreve os detalhes sobre as características do software do controle de chaves, especificando os problemas que estimularam a criação dessa solução em software. O documento é dividido da seguinte maneira: inicialmente é especificado qual problema motivou o desenvolvimento da solução, em seguida as partes interessadas são descritas, e por fim todos os recursos, restrições e requisitos do produto são apresentados.

# 2. Posição
## 2.1 Oportunidade de Negócios
A forma como se dá o controle das chaves não se adequa às necessidades das coordenações. Isso ocorre devido a um controle rudimentar e, em alguns casos, ineficiente em manter a vigilância e informar os responsáveis.

Nosso projeto visa solucionar este problema por meio da informatização do sistema de identificação dos alunos e notificar quem está com a posse das chaves.

## 2.2 Instrução do Problema
| Problema | Dificuldade |
| ------------- | ------------- |
| O problema seria | dificuldade de monitorar/controlar entregas das chaves de setores. |
| Quem afeta | servidores e alunos. |
| Cujo impacto é | atrasar a aula, não ter limpeza dos ambientes, não saber com quem está a chave, trocas de fechadura. |
| Uma boa solução seria | uma aplicação web/mobile   para cadastro das chaves e dos responsáveis. |

# 3 Descrição da parte interessada e do usuário.
## 3.1 Resumo da parte interessada.
| Nome | Descrição | Responsabilidade |
| ------------- | ------------- | ------------- |
| Equipe de Desenvolvimento | Aluno do Instituto Federal do Piauí campus Angical (INFO2B) | Desenvolver e Implementar o software.|
| Equipe de Gestão de Projeto | Aluno do Instituto Federal do Piauí campus Angical (INFO2B) | Gerir o desenvolvimento do produto identificando o problema e apontando caminhos e soluções.|
| Clientes | Servidores e alunos do IFPI campus Angical. | Disponibilizar informações de como funciona o sistema atual das chaves dos laboratórios. |

## 3.2 Principais necessidades da parte interessada.
| Necessidade | Prioridade | Interesse  | Solução Atual | Solução Proposta |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Gerenciar as chaves dos laboratórios de informática | Alta | Manter o controle diário de entrada e saída das chaves na guarita | Os vigilantes possuem um ficha com o horário, data e nome do responsável pelo controle das chaves | Controlar as chaves dos laboratórios, saber com quem elas estão e lembrar o responsável de devolver ela à guarita com o auxílio de um software bem mais eficiente que uma fixa manual, como era o sistema anterior. |
| Notificar os vigilantes o paradeiro das chaves | Alta | Não perder nenhuma chave | Precisa de autorização de um professor do curso de informática por escrito ou verbal, mas é aberto uma exceção para o aluno que foi lá na guarita a mando de algum professor do curso. |

# 4 Visão geral do produto
## 4.1 Perspectiva do Produto
O sistema oferecerá uma maneira informatizada e eficiente de controlar a disposição das chaves referente aos laboratório de Informática.