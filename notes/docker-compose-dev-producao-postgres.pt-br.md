# Dev e produção na mesma VPS? O que o Docker Compose não isola — e como testar a recuperação do PostgreSQL

Você já tem o frontend e a API em contêineres, cada um em seu repositório. Precisa colocar o MVP no ar sem montar uma infraestrutura de nuvem complexa. Antes de escolher uma VPS com Docker Compose, vale decidir o que pode acontecer com a produção quando você estiver testando uma versão nova.

## Você realmente precisa de dois ambientes na nuvem?

Para um MVP, uma opção é manter o desenvolvimento local, com dados fictícios, e usar uma VPS para produção, se a equipe puder cuidar do sistema, das atualizações e dos backups. Dois repositórios não exigem dois servidores. Se houver necessidade de testar o deploy remotamente, vale acrescentar um ambiente de homologação (*staging*).

Produção e homologação podem rodar na mesma VPS, em projetos Compose separados. Nesse caso, ambos compartilham CPU, memória, disco, o serviço Docker e o sistema operacional. Um build pesado em homologação pode disputar recursos com a produção. Reiniciar a VPS interrompe os dois ambientes.

Uma VM separada reduz esse risco, embora não elimine eventuais falhas compartilhadas do provedor. Se os clientes estão no Brasil, teste o tempo de resposta da aplicação a partir das redes que eles usam antes de escolher uma região de hospedagem.

## Projetos diferentes, dados diferentes

O Compose agrupa os recursos pelo nome do projeto. Em uma configuração com um volume chamado `pgdata`, sem nome explícito e sem volume externo, dois projetos poderiam gerar nomes como estes:

| Projeto | Volume resultante |
| --- | --- |
| `app-dev` | `app-dev_pgdata` |
| `app-prod` | `app-prod_pgdata` |

Por padrão, o nome do projeto vem da pasta do arquivo Compose, mas pode ser [definido explicitamente](https://docs.docker.com/compose/how-tos/project-name/).

O nome do projeto não é uma barreira de segurança. Se um volume tiver o mesmo `name` explícito nas duas configurações, ou ambos usarem o mesmo volume externo, eles podem apontar para o mesmo armazenamento. O mesmo vale para um *bind mount* que aponta para a mesma pasta do host. Confira os [atributos dos volumes](https://docs.docker.com/reference/compose-file/volumes/) antes de iniciar a aplicação.

Separe as credenciais, as conexões com os bancos e os destinos dos serviços externos. O pipeline de homologação não deve ter credenciais de produção. A aplicação em teste não deve enviar e-mails para clientes nem processar pagamentos reais. Para desenvolver na sua máquina, use um banco local com dados fictícios em vez de expor o PostgreSQL de produção à internet.

## O que verificamos em um teste de recuperação

Em 28 de novembro de 2026, a equipe MOTSELL Engineering testou dois projetos Compose com o mesmo arquivo de configuração, em uma VM descartável Ubuntu 24.04 ARM64, com Docker 29.1.3, Compose 2.40.3 e PostgreSQL 17.12.

O banco de origem continha três registros sintéticos. O destino foi inicializado com um volume diferente e não continha a tabela de teste. Geramos um arquivo de backup no formato customizado do PostgreSQL e restauramos os dados no destino. Os dois contêineres usavam `network_mode: none`, sem portas publicadas.

Logo após a restauração e novamente após reiniciar o contêiner de destino, a contagem de três registros e o SHA-256 dos valores selecionados coincidiram com os da origem. O horário de início do contêiner de origem permaneceu igual. As quatro verificações passaram; os 14 casos que deveriam falhar falharam como esperado.

O [laboratório, nessa revisão exata](https://github.com/motsell/compose-migration-lab/blob/2f3e97b5e1684c0e208893f24f2570750da4af8d/README.md), está em inglês e tem licença MIT. Use apenas uma VM Linux vazia, descartável e isolada; não o execute no Docker compartilhado da sua equipe nem num servidor de produção. Verificamos a recuperação de três registros, não uma migração completa nem capacidade sob tráfego real.

## Antes de aceitar o primeiro usuário

Defina o que você espera conseguir verificar no deploy e em um teste de recuperação:

- O frontend de homologação se comunica com a API de homologação, e esta usa somente seu próprio banco.
- Um fluxo real do produto funciona com dados fictícios, por exemplo, gravar e consultar um registro. Inclua os fluxos que dependem de arquivos ou tarefas em segundo plano.
- Um backup de teste pode ser restaurado em um volume independente; depois de reiniciar o destino, os dados esperados continuam lá.
- O backup fica fora da VPS. Segundo a [documentação do PostgreSQL](https://www.postgresql.org/docs/17/app-pgdump.html), `pg_dump` exporta um banco por vez. As roles globais do cluster e os arquivos da aplicação também precisam de um plano de recuperação.

Se um teste de homologação precisa reiniciar a máquina ou ocupar recursos que a produção não pode perder, é hora de separar as VMs.

A MOTSELL oferece servidores Linux autogerenciados na Alemanha e na Finlândia. Na [página de VPS para Docker e PostgreSQL](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=brazil_docker_20261128&utm_content=docker_plans#order), você encontra os planos e um guia de implantação em inglês. O kit inclui o `README.en.md`.

Se você vai comprar do Brasil, consulte a [página em português sobre a opção Pix](https://motsell.com/pt-br/vps-pix?utm_source=github&utm_medium=referral&utm_campaign=brazil_docker_20261128&utm_content=pix). O Digiseller lista o Pix para este produto; confirme a disponibilidade e o valor total antes de pagar. Você não precisa contratar uma VPS da MOTSELL para usar o laboratório.
