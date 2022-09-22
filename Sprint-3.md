# Sprint 3
# Quais eram os objetivos
  - [x] Criar uma biblioteca para fazer o parser das strings dos erros.
  - [x] Criar Goal Models específicos para cada falha.
  - [x] Melhorar os descritores dos erros.
  - [ ] Validar gramática do Jison com a gramática do MutRoSe.
  - [x] Separar os testes de caracterização dos testes de integração.
# O que foi descoberto
Atualmente a implementação gera diferentes estruturas de erro de acordo com cada situação. Isso atrapalha consideravelmente fazer o parse dos erros para um objeto do Javascript.
  
Para lidar com esse contratempo, o parser está utilizando como base o número de argumentos que o erro gera (idealmente isso será substituido por um regex), e utilizando um estrutura mais genérica onde os atributos não existentes nos erros são atribuídos como null.
  
O principal problema da abordagem atual é que caso o número de argumentos que o erro gera não tenha sido mapeado, terá que ser feito uma adaptação no código para que seja possível testá-lo, isso faz com que também seja problemática a existência de múltiplos erros que compartilhem o mesmo número de argumentos com estruturas diferentes.

Entretando, separar as suítes de testes em arquivos diferentes ajuda na organização do projeto, facilitando aos próximos desenvolvedores o processo de identificação dos erros.
