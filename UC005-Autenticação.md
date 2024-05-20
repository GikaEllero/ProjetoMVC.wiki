Tipo | Descrição
--- | ---
Identificador | UC005
Ator | Operador
Sumário | Processo pelo qual um operador se autentica no sistema para acessar as funcionalidades dele.
Complexidade | Baixa
Pré-Condição | O operador deve ter uma conta no sistema
Pós-Condição | O operador tem acesso às funcionalidades do sistema
Ponto de Inclusão | ---
Ponto de Extensão | ---

***

Fluxo Principal

    1. O operador acessa a tela de login.
    2. O operador preenche o usuário e a senha.
    3. O operador clica no botão "Entrar".
    4. O sistema valida o acesso.

Fluxo Alternativo

    4b. Login inválido
    4b.1 O sistema notifica que o login está inválido
    4b.2 Retorna ao passo 2