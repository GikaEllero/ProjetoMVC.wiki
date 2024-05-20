Tipo | Descrição
--- | ---
Identificador | UC002
Ator | Funcionário
Sumário | Processo pelo qual um funcionário realiza uma venda de produto para um cliente no sistema
Complexidade | Alta
Pré-Condição | O funcionário deve estar autenticado e o cliente e o produto devem estar cadastrado no sistema
Pós-Condição | O sistema deve armazenar os dados da venda e atualizar o estoque do produto no banco de dados 
Ponto de Inclusão | UC005 Autenticação
Ponto de Extensão | ---

***

Fluxo Principal

    1. O funcionário acessa a tela de venda.
    2. O funcionário seleciona o cliente da venda.
    3. O funcionário seleciona o produto e a quantidade a ser vendido.
    4. O sistema valida se as informações de cliente e produto estão válidas.
    5. O funcionário informa se a algum desconto no produto
    6. O sistema calcula o valor da venda e o exibi para o funcionário.
    7. O funcionário confirma a venda.
    8. O sistema registra a venda e atualiza a quantidade do produto no banco de dados.

Fluxo Alternativo

    2b. O cliente não está cadastrado no sistema
    2b.1 O sistema não encontra o cliente e notifica o funcionário
    2b.2 O funcionário pode optar por cadastrar o cliente

    3b. O produto não está cadastrado no sistema
    3b.1 O sistema não encontra o produto e notifica o funcionário
    3b.2 O funcionário pode optar por cadastrar o produto

    4b. A quantidade em estoque é insuficiente
    4b.1 O sistema verifica que a quantidade informada é maior do que o estoque disponível e notifica o funcionário
    4b.2 Retorna ao passo 3

    7b. Venda cancelada
    7b.1 O funcionário cancela a venda que estava sendo criada