Tipo | Descrição
--- | ---
Identificador | UC004
Ator | Funcionário
Sumário | Processo pelo qual um funcionário gera relatórios de vendas, clientes e produtos no sistema
Complexidade | Média
Pré-Condição | O funcionário deve estar autenticado no sistema
Pós-Condição | O relatório estar disponível para acesso
Ponto de Inclusão | UC005 Autenticação
Ponto de Extensão | ---

***

Fluxo Principal

    1. O funcionário acessa a tela de emissão de relatórios.
    2. O funcionário seleciona o tipo de relatório que deseja gerar.
    3. O funcionário define os filtros a serem usados.
    4. O funcionário clica no botão "Gerar Relatório".
    5. O sistema gera o relatório e o exibe para o funcionário.

Fluxo Alternativo

    5b. Sem dados disponíveis para emissão
    5b.1 O sistema notifica que não tem dados para os filtros selecionados
    5b.2 Retorna ao passo 3

    5c. Ocorre um erro ao gerar o relatório
    5c.1 O sistema notifica que ocorreu um erro ao gerar o relatório