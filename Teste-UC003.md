### Fluxo Principal

Tipo | Descrição
--- | ---
Identificador | 001
Criticidade | Alta
Objeto de Teste | Operações referentes ao cadastro de novos produtos
Caso de Teste | Testar o cadastro de um novo produto no sistema
Pré-Condição | O operador deve estar autenticado no sistema e ter as informações do produto para entrada no sistema
Procedimento | 1. Acessar a tela de cadastro de produtos <br> 2. Preencher as informações necessárias <br> 3. Clicar no botão "Salvar"
Resultado Esperado | Sistema deve ter registrado o produto com informações corretas

### Fluxo de Exceção 1

Tipo | Descrição
--- | ---
Identificador | 002
Criticidade | Alta
Objeto de Teste | Operações referentes ao cadastro de produtos
Caso de Teste | Testar cadastro incorreto de um produto
Pré-Condição | O operador deve estar autenticado no sistema e ter as informações do produto para entrada no sistema
Procedimento | 1. Acessar tela de cadastro de produto <br> 2. Preencher as informações necessárias incorretamente <br> 3. Clicar no botão "Salvar"
Resultado Esperado | Sistema deve notificar que as informações estão incorretas e devem ser corrigidas

### Fluxo de Exceção 2

Tipo | Descrição
--- | ---
Identificador | 003
Criticidade | Média
Objeto de Teste | Operações referentes ao cadastro de produtos
Caso de Teste | Testar cadastro de um produto repetido
Pré-Condição | O operador deve estar autenticado no sistema e ter as informações do cliente para entrada no sistema
Procedimento | 1. Acessar tela de cadastro de produto <br> 2. Preencher as informações de um produto que já existe <br> 3. Clicar no botão "Salvar"
Resultado Esperado | Sistema deve notificar que o produto já está cadastrado

***

### Tabela de Cenários
Cenário | - | -
--- | --- | ---
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção 1
Cenário 3 | Fluxo Principal | Fluxo de Exceção 2

### Tabela de Decisão
ID Cenário | 1 | 2 | 3
--- | --- | --- | ---
Descrição | válido | válido | válido
Valor | válido | inválido | válido
Pós-condição | salvo | erro: informação incorreta | erro: produto já existe