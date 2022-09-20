# Sprint 2
# Quais eram os objetivos
  - Investigar o syntax checker como estava implementada a gramatica do MutRoSe.
  - Introduzir testes automatizados.

# O que foi descoberto
  - Atualmente a implementação utiliza o Jison para fazer o parser dos arquivos atraves de regras bnf.
  - Existe alguns erros na gramatica que fazem com que todos os models testados (maioria do robomax) apontem erros de sintaxe.

# O que foi feito
  - Foi feito uma analise menos aprofundada do codigo.
  - Foram feitas algumas alteracoes para melhorar a testabilidade do codigo.
  - Foi introduzido testes automatizados utilizando o Jest.