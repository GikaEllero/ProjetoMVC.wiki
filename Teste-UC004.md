### Fluxo Principal

Tipo | Descrição
--- | ---
Identificador | 001
Criticidade | Baixa
Objeto de Teste | Operações referentes à geração de relatórios de vendas, clientes e produtos
Caso de Teste | Testar a geração de relatórios de vendas, clientes e produtos no sistema
Pré-Condição | O operador deve estar autenticado no sistema
Procedimento | 1. Acessar a tela de emissão de relatórios <br> 2. Selecionar o tipo de relatório desejado <br> 3. Definir os filtros a serem usados <br> 4. Clicar no botão "Gerar Relatório"
Resultado Esperado | O relatório deve ser gerado e estar disponível para acesso pelo operador

### Fluxo de Exceção 1

Tipo | Descrição
--- | ---
Identificador | 002
Criticidade | Baixa
Objeto de Teste | Operações referentes ao cadastro de produtos
Caso de Teste | Testar a geração de relatórios de vendas, clientes e produtos no sistema quando não há dados
Pré-Condição | O operador deve estar autenticado no sistema
Procedimento | 1. Acessar a tela de emissão de relatórios <br> 2. Selecionar o tipo de relatório desejado <br> 3. Definir os filtros a serem usados <br> 4. Clicar no botão "Gerar Relatório"
Resultado Esperado | Sistema deve notificar que não há informações com os filtros selecionados

### Fluxo de Exceção 2

Tipo | Descrição
--- | ---
Identificador | 003
Criticidade | Baixa
Objeto de Teste | Operações referentes ao cadastro de produtos
Caso de Teste | Testar a geração de relatórios de vendas, clientes e produtos no sistema quando acontece um erro
Pré-Condição | O operador deve estar autenticado no sistema
Procedimento | 1. Acessar a tela de emissão de relatórios <br> 2. Selecionar o tipo de relatório desejado <br> 3. Definir os filtros a serem usados <br> 4. Clicar no botão "Gerar Relatório"
Resultado Esperado | Sistema deve notificar que ocorreu um erro na geração do relatório