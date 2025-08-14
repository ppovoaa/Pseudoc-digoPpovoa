ALGORITMO "Troco_de_compra"

VAR
 valor_da_compra : real
  valor_pago : real
   troco : real 
   
INICIO

 escreva "digite o valor da compra"
 leia : valor_da_compra
 escreva "digite o valor pago"
 leia : valor_pago
troco <- valor_pago - valor_da_compra
escreva "valor do troco é", troco 
FIMALGORITMO

PROBLEMA:
O problema é crie um pseudocodigo, para um algoritmo que leia três notas de um aluno, e calcule sua média final. 

ALGORITMO "Média_de_nota"

VAR
 nota1, nota2, nota3 : numero
 media: numero

 INICIO

 ESCREVA "Digite sua primeira nota"
 LEIA : nota1
 ESCREVA "Digite sua segunda nota"
 LEIA: nota2
ESCREVA "Digite sua terceira nota"
LEIA: nota3
media <- (nota1 + nota2 + nota3) / 3 
ESCREVA
"Sua media é:", media 
FIMALGORITMO
