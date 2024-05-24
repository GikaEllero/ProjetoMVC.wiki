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