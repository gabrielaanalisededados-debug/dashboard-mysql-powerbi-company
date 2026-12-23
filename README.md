# Dashboard Corporativo — Integração MySQL + Power BI

Relatório interativo construído no Power BI Desktop a partir da base Company, como desafio da Formação Power BI Analyst (DIO). Os dados foram criados e populados em um banco MySQL, conectados ao Power BI, tratados no Power Query e transformados em um relatório corporativo de quatro páginas.

## Sobre a integração

A integração foi realizada com MySQL local (servidor `localhost`, banco `azure_company`), reproduzindo o mesmo fluxo do desafio original na Azure: criação do schema e das tabelas por script SQL, população dos dados, conexão do Power BI ao banco MySQL e tratamento das tabelas no Power Query. Na Azure, os passos equivalentes seriam criar a instância MySQL, liberar o acesso no firewall e conectar o Power BI ao servidor da nuvem, mantendo as mesmas transformações e o mesmo relatório.

## Páginas do relatório

### 1. Visão Geral
Cartões com 8 funcionários, 3 departamentos, 6 projetos e 275 horas registradas em projetos, funcionários por departamento, colaboradores por gerente e a hierarquia de quem responde para quem.

![Página 1 — Visão Geral](pagina-1-visao-geral.png)

### 2. Funcionários
Tabela completa com nome, departamento, gerente, salário e cidade de cada funcionário, e a folha salarial por departamento.

![Página 2 — Funcionários](pagina-2-funcionarios.png)

### 3. Projetos e Locais
Horas por projeto e por funcionário e os locais de atuação de cada departamento.

![Página 3 — Projetos e Locais](pagina-3-projetos-e-locais.png)

### 4. Qualidade dos Dados
Verificação das informações e anomalias da base: tipos conferidos, valores nulos explicados e endereços tratados.

![Página 4 — Qualidade dos Dados](pagina-4-qualidade-dos-dados.png)

## Transformações no Power Query
- Conferência de cabeçalhos e tipos de todas as tabelas, com o salário como número decimal.
- Endereço separado em número, rua, cidade e estado.
- Nome e sobrenome mesclados em nome completo.
- Funcionários mesclados com departamentos e com o nome do gerente.
- Departamento e localização mesclados em uma coluna única.
- Agrupamento de colaboradores por gerente.
- Remoção das colunas de navegação e das colunas não utilizadas no relatório.

## Principais insights
- O departamento Research concentra 4 dos 8 funcionários, metade da equipe, e também a maior folha salarial.
- Franklin Wong lidera a maior equipe, com 3 colaboradores; James Borg e Jennifer Wallace têm 2 cada.
- O único funcionário sem gerente é James Borg, o topo da hierarquia, com o maior salário da base (55 mil).
- Todos os departamentos têm gerente definido.
- As 275 horas de projeto estão concentradas nos projetos do Research (ProductX, ProductY e ProductZ).
- Research atua em três cidades (Bellaire, Houston e Sugarland); Headquarters e Administration ficam em Houston e Stafford.
- Anomalia encontrada: James Borg está alocado no projeto Reorganization com 0 horas registradas.

## Ferramentas
MySQL · MySQL Workbench · Power BI Desktop · Power Query

## Arquivos
- `dashboard-mysql-powerbi-company.pbix` — arquivo do relatório
- `01-criar-banco-company.sql` e `02-popular-banco-company.sql` — scripts de criação e população do banco
- `pagina-1-visao-geral.png`, `pagina-2-funcionarios.png`, `pagina-3-projetos-e-locais.png`, `pagina-4-qualidade-dos-dados.png` — prints das páginas
