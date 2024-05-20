Tipo | Descrição
--- | ---
Identificador | UC003
Ator | Funcionário
Sumário | Processo pelo qual um funcionário cadastra um novo produto no sistema
Complexidade | Baixa
Pré-Condição | O funcionário deve estar autenticado no sistema
Pós-Condição | O sistema deve armazenar os dados do produto no banco de dados
Ponto de Inclusão | UC005 Autenticação
Ponto de Extensão | UC002 Efetuar Venda

***

Fluxo Principal

    1. O funcionário acessa a tela de cadastro de produtos.
    2. O funcionário preenche o formulário de cadastro.
    3. O funcionário clica no botão "Salvar".
    4. O sistema valida as informações inseridas.
    5. O sistema salva as informações no banco de dados e exibe uma mensagem de sucesso.

Fluxo Alternativo

    4b. As informações inseridas estão incorretas
    4b.1 O funcionário corrige as informações
    4b.2 Retorna ao passo 3

    4c. O produto já está cadastrado
    4c.1 O sistema notifica que o produto já está cadastrado