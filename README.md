# Plataformas de dados - primeira geração

Nessa geração, o sistema que registra as operações do dia a dia também fornece os dados para os relatórios de gestão. Quando uma loja vende uma bicicleta, registra o pedido para cobrar o cliente e entregar o produto. No fechamento do mês, a gerência usa esses mesmos registros para descobrir quais produtos sustentaram o faturamento e onde as vendas caíram. O que caracteriza essa arquitetura é o **acesso direto ao banco operacional**. O sistema de vendas normalmente consulta ou grava um pedido por vez. Já o relatório percorre muitos pedidos, associa cada um aos seus itens e soma, por loja e por mês, os valores após os descontos. A aplicação e o relatório fazem trabalhos diferentes sobre as mesmas tabelas.

## Vantagens e limitações da consulta direta

| Característica | Vantagem | Limitação |
| --- | --- | --- |
| Operação e análise usam o mesmo banco | A equipe consegue entregar os primeiros relatórios sem manter um segundo banco nem uma rotina de transferência. | Uma consulta que agrega anos de vendas pode disputar processamento e leituras de disco com o registro dos pedidos do dia. |
| As consultas usam a estrutura do sistema de origem | Uma consulta salva ou uma view permite reutilizar o cálculo de faturamento em vários relatórios. | Uma mudança na forma de registrar preços ou descontos exige rever os relatórios que dependem desses campos. |
| Cada atualização lê o estado disponível na origem | Uma correção no pedido aparece na próxima atualização do relatório. | Um ajuste retroativo pode mudar o total de um mês já encerrado. Reproduzir o fechamento exige preservar os dados ou o resultado daquele momento. |
| Uma planilha pode guardar o resultado da consulta | Quem recebe o relatório consegue filtrar e comparar os dados localmente. | Cópias atualizadas em dias diferentes podem apresentar totais diferentes para o mesmo período. |

À medida que mais pessoas passaram a pedir comparações históricas, ganharam importância duas necessidades distintas. A operação precisava registrar o pedido seguinte com rapidez. A gestão precisava consultar muitos pedidos de uma vez e reproduzir números de fechamentos anteriores. Em 1988, Barry Devlin e Paul Murphy descreveram uma arquitetura que reunia os dados para análise em um repositório próprio, um *data warehouse*. Essa separação permitia proteger o desempenho da operação e oferecer aos analistas uma base estável de consulta. [Devlin e Murphy — arquitetura para informação empresarial](https://www.9sight.com/1988/02/art-ibmsj-ebis/)

## Demonstração prática com o AdventureWorks

Qual foi o faturamento mensal da AdventureWorks com a venda de bicicletas? A demonstração usa ferramentas atuais para reproduzir a arquitetura de consulta direta. Um backup restaurado no SQL Server representa o banco de vendas da empresa. O Excel consulta esse banco para montar o painel.

![Arquitetura local com Excel e Power Query no Windows 11 consultando o AdventureWorks em uma VM Ubuntu 24.04 com SQL Server 2025 Developer](docs/assets/architecture.png)

No diagrama, as setas tracejadas mostram a preparação do ambiente. A seta verde representa a consulta que o Excel envia ao SQL Server quando os dados são atualizados.

1. **Preparação do banco.** O Vagrant inicia a máquina virtual no VirtualBox. Dentro dela, o Ansible instala o SQL Server 2025 Developer, restaura o AdventureWorks e cria as views no esquema `analytics`. [Configuração do Vagrant](infra/Vagrantfile) · [Provisionamento com Ansible](infra/ansible/playbook.yml)
2. **Da venda ao faturamento.** No AdventureWorks, o cabeçalho do pedido registra a data da venda e cada item registra o produto, a quantidade e o valor após o desconto (`LineTotal`). A view `analytics.operation` reúne esses registros, associa produto, vendedor e território e usa `analytics.calendar` para agrupar as vendas por período. As tabelas operacionais e as duas views estão no mesmo banco. [Consulta da operação](database/scripts/view_operation.sql) · [Calendário](database/scripts/view_calendar.sql)
3. **Do SQL ao painel.** No Excel, selecione `BIKES` no filtro de categoria e leia o gráfico **Evolução do Faturamento**. Esse filtro atua sobre os dados já carregados na planilha. Ao acionar **Atualizar Tudo**, o Power Query volta à origem e executa a consulta no mesmo banco que contém os pedidos. [Relatório operacional em Excel](report/Relatório_Operacional.xlsx) · [Prévia do painel em PDF](docs/assets/dashboard_sheet.pdf)

## Guias do projeto

- [Como executar o projeto localmente](docs/pages/instrucoes_execucao.md) — prepare a máquina virtual, verifique o banco e atualize a conexão do Excel.
- [Dashboard da operação AdventureWorks](docs/pages/dashboard.md) — consulte as regras dos indicadores e explore os filtros e as cinco visualizações de vendas.
