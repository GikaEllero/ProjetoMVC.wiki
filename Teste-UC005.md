### Fluxo Principal

Tipo | Descrição
--- | ---
Identificador | 001
Criticidade | Alta
Objeto de Teste | Operações referentes à autenticação de operadores no sistema
Caso de Teste | Testar a autenticação de um operador no sistema
Pré-Condição | O operador deve ter uma conta no sistema
Procedimento | 1. Acessar a tela de login <br> 2. Preencher o usuário e a senha <br> 3. Clicar no botão "Entrar"
Resultado Esperado | O operador deve ser autenticado com sucesso e ter acesso às funcionalidades do sistema

### Fluxo de Exceção 1

Tipo | Descrição
--- | ---
Identificador | 002
Criticidade | Alta
Objeto de Teste | Operações referentes à autenticação de operadores no sistema
Caso de Teste | Testar a autenticação de um operador no sistema com usuário inválido
Pré-Condição | O operador deve ter uma conta no sistema
Procedimento | 1. Acessar a tela de login <br> 2. Preencher o usuário e a senha incorretamente <br> 3. Clicar no botão "Entrar"
Resultado Esperado | O sistema deve notificar o operador que as informações estão incorretas

***

### Tabela de Cenários
Cenário | - | -
--- | --- | ---
Cenário 1 | Fluxo Principal |
Cenário 2 | Fluxo Principal | Fluxo de Exceção 1

### Tabela de Decisão
ID Cenário | 1 | 2
--- | --- | ---
Login | válido | válido
Senha | válido | inválido
Privilégio | válido | válido
Pós-condição | acesso ao sistema | erro: login incorreto