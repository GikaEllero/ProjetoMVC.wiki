### Fluxo Principal

Tipo | Descrição
--- | ---
Identificador | 001
Criticidade | Alta
Objeto de Teste | Operações referentes ao cadastro de clientes
Caso de Teste | Testar cadastro de um cliente
Pré-Condição | Informações do cliente para entrada no sistema
Procedimento | 1. Acessar tela de cadastro de cliente <br> 2. Preencher todas as informações necessárias corretamente <br> 3. Clicar no botão "Salvar"
Resultado Esperado | Sistema deve ter registrado o cliente com informações corretas

### Fluxo de Exceção 1

Tipo | Descrição
--- | ---
Identificador | 002
Criticidade | Alta
Objeto de Teste | Operações referentes ao cadastro de clientes
Caso de Teste | Testar cadastro incorreto de um cliente
Pré-Condição | Informações do cliente para entrada no sistema
Procedimento | 1. Acessar tela de cadastro de cliente <br> 2. Preencher todas as informações necessárias incorretamente <br> 3. Clicar no botão "Salvar"
Resultado Esperado | Sistema deve notificar que as informações estão incorretas e devem ser corrigidas

### Fluxo de Exceção 2

Tipo | Descrição
--- | ---
Identificador | 003
Criticidade | Média
Objeto de Teste | Operações referentes ao cadastro de clientes
Caso de Teste | Testar cadastro de um cliente repetido
Pré-Condição | Informações do cliente para entrada no sistema
Procedimento | 1. Acessar tela de cadastro de cliente <br> 2. Preencher as informações de um cliente que não existe <br> 3. Clicar no botão "Salvar"
Resultado Esperado | Sistema deve notificar que o cliente já está cadastrado