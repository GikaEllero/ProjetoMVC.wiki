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

    1. O funcionário acessa a tela de cadastro de clientes.
    2. O funcionário preenche o formulário de cadastro.
    3. O funcionário clica no botão "Salvar"
    4. O sistema valida as informações inseridas
    5. O sistema salva as informações no banco de dados e exibe uma mensagem de sucesso

Fluxo Alternativo

    4b. As informações inseridas estão incorretas
    4b.1 O funcionário corrige as informações
    4b.2 Retorna ao passo 3

    4c. O cliente já está cadastrado
    4c.1 O sistema notifica que o cliente já está cadastrado