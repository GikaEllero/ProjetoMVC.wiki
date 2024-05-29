### Fluxo Principal

Tipo | Descrição
--- | ---
Identificador | 001
Criticidade | Alta
Objeto de Teste | Operações referentes ao cadastro de clientes
Caso de Teste | Testar cadastro de um cliente
Pré-Condição | O operador deve estar autenticado e ter as informações do cliente para entrada no sistema
Procedimento | 1. Acessar tela de cadastro de cliente <br> 2. Preencher todas as informações necessárias corretamente <br> 3. Clicar no botão "Salvar"
Resultado Esperado | Sistema deve ter registrado o cliente com informações corretas

### Fluxo de Exceção 1

Tipo | Descrição
--- | ---
Identificador | 002
Criticidade | Alta
Objeto de Teste | Operações referentes ao cadastro de clientes
Caso de Teste | Testar cadastro incorreto de um cliente
Pré-Condição | O operador deve estar autenticado e ter as informações do cliente para entrada no sistema
Procedimento | 1. Acessar tela de cadastro de cliente <br> 2. Preencher as informações necessárias incorretamente <br> 3. Clicar no botão "Salvar"
Resultado Esperado | Sistema deve notificar que as informações estão incorretas e devem ser corrigidas

### Fluxo de Exceção 2

Tipo | Descrição
--- | ---
Identificador | 003
Criticidade | Média
Objeto de Teste | Operações referentes ao cadastro de clientes
Caso de Teste | Testar cadastro de um cliente repetido
Pré-Condição | O operador deve estar autenticado e ter as informações do cliente para entrada no sistema
Procedimento | 1. Acessar tela de cadastro de cliente <br> 2. Preencher as informações de um cliente que já existe <br> 3. Clicar no botão "Salvar"
Resultado Esperado | Sistema deve notificar que o cliente já está cadastrado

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
Nome | válido | válido | válido
Data | válido | inválido | válido
Pós-condição | salvo | erro: informação incorreta | erro: cliente já existe