### Fluxo Principal

Tipo | Descrição
--- | ---
Identificador | 001
Criticidade | Alta
Objeto de Teste | Operações referentes à realização de venda de produtos
Caso de Teste | Testar a realização da venda de um produto para um cliente
Pré-Condição | O operador deve estar autenticado e o cliente e o produto devem estar cadastrados no sistema
Procedimento | 1. Acessar a tela de venda <br> 2. Selecionar o cliente da venda <br> 3. Selecionar o produto e a quantidade a ser vendida <br> 4. Informar se há algum desconto no produto <br> 5. Informar a quantidade paga pelo cliente <br> 6. Entregar o troco conforme quantidade que aparece no sistema <br> 7. Confirmar a venda
Resultado Esperado | Sistema deve ter registrado a venda e atualizado corretamente o estoque do produto

### Fluxo de Exceção 1

Tipo | Descrição
--- | ---
Identificador | 002
Criticidade | Alta
Objeto de Teste | Operações referentes à realização de venda de produtos
Caso de Teste | Testar a realização da venda de um produto com quantidade maior que a disponível
Pré-Condição | O operador deve estar autenticado e o cliente e o produto devem estar cadastrados no sistema
Procedimento | 1. Acessar a tela de venda <br> 2. Selecionar o cliente da venda <br> 3. Selecionar o produto e a quantidade a ser vendida <br> 4. Informar se há algum desconto no produto <br> 5. Informar a quantidade paga pelo cliente <br> 6. Entregar o troco conforme quantidade que aparece no sistema <br> 7. Confirmar a venda
Resultado Esperado | Sistema deve notificar o operador que a quantidade inserida excede o estoque

### Fluxo de Exceção 2

Não foi testado, pois ao cancelar a venda o operador não irá finalizar o processo.

***

### Tabela de Cenários
Cenário | - | -
--- | --- | ---
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção 1

### Tabela de Decisão
ID Cenário | 1 | 2
--- | --- | ---
Cliente | válido | válido
Produto | válido | válido
Quantidade | válido | inválido
Desconto | válido | válido
Valor Pago | válido | válido
Pós-condição | venda efetuada | erro: informação incorreta