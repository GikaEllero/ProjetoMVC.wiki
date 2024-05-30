Tipo | Descrição
--- | ---
Identificador | UC002
Ator | Operador
Sumário | Processo pelo qual um operador realiza uma venda de produto para um cliente no sistema
Complexidade | Alta
Pré-Condição | O operador deve estar autenticado e o cliente e o produto devem estar cadastrado no sistema
Pós-Condição | O sistema deve armazenar os dados da venda e atualizar o estoque do produto no banco de dados 
Ponto de Inclusão | UC005 Autenticação
Ponto de Extensão | ---

***

Fluxo Principal

     1. O operador acessa a tela de venda.
     2. O operador seleciona o cliente da venda.
     3. O operador seleciona o produto e a quantidade a ser vendido.
     4. O sistema valida se as informações de cliente e produto estão válidas.
     5. O sistema calcula o valor da venda e o exibi para o operador.
     6. O operador informa se a algum desconto no produto.
     7. O operador informa o quanto foi pago pelo cliente.
     8. O sistema calcula e mostra o valor do troco a ser entregue.
     9. O operador confirma a venda.
    10. O sistema registra a venda e atualiza a quantidade do produto no banco de dados.

Fluxo Alternativo

    4b. A quantidade em estoque é insuficiente
    4b.1 O sistema verifica que a quantidade informada é maior do que o estoque disponível e notifica o operador
    4b.2 Retorna ao passo 3

    9b. Venda cancelada
    9b.1 O operador cancela a venda que estava sendo criada