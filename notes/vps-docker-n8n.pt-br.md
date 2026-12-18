# Migrar n8n 3.4.2, PostgreSQL e Docker Compose para uma VPS Linux na Europa

Ao mover uma instância de n8n ou uma pilha Docker Compose com PostgreSQL para outro servidor, as falhas costumam vir do nome do projeto no Compose que altera o nome do volume, da ausência da chave `N8N_ENCRYPTION_KEY` na restauração ou de uma tentativa de voltar do n8n 3.x apenas trocando a tag da imagem.

Este guia reúne as verificações técnicas antes da virada e as condições atuais das VPS Linux KVM autogerenciadas da MOTSELL na Alemanha e na Finlândia.

## O que conferir antes de mover o ambiente

### 1. Desvio de prefixo de volumes no Docker Compose

Quando você copia o mesmo `compose.yaml` para uma pasta com outro nome sem definir `name:` ou `--project-name`, o Docker Compose gera outro prefixo para os volumes nomeados. Em nosso [teste reproduzível de nomes de projeto](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md), normalizar o mesmo arquivo em `original-workspace` e `new-workspace` alterou o volume `pgdata` de `original-workspace_pgdata` para `new-workspace_pgdata`. No novo servidor, o PostgreSQL inicializa um banco vazio.

No cenário oposto, declarar `name:` explícito ou `external: true` no mesmo host Docker remove o prefixo por projeto, fazendo com que dois ambientes apontem para o mesmo volume.

Antes de subir os contêineres na nova VPS, gere localmente os JSONs normalizados de origem e destino (mantenha esses arquivos privados fora de repositórios e logs de CI, pois `docker compose config` expande variáveis de ambiente):

```sh
docker compose config --format json > source.json
```

Compare os dois arquivos sem enviar dados pela rede usando a [ferramenta offline no navegador](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=pt_br_docker_n8n) ou a CLI `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

A comparação verifica mudanças de nomes físicos de volumes e redes, bind mounts, imagens e portas publicadas. Nomes idênticos não transferem dados: para praticar o cenário de volume vazio e restauração em uma VM descartável, consulte o [laboratório de restauração PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Chave de criptografia e estado completo do n8n 3.4.2

Exportar fluxos em JSON não salva toda a instância do n8n. A migração precisa preservar quatro itens juntos:

1. O arquivo `.env` privado com o valor original de `N8N_ENCRYPTION_KEY`, necessário para descriptografar credenciais salvas no PostgreSQL.
2. Um dump lógico do PostgreSQL em formato customizado (`pg_dump -Fc`), mantendo a versão principal compatível (o [starter de n8n da MOTSELL](https://github.com/motsell/n8n-compose-starter) utiliza `postgres:17-alpine`).
3. O volume de aplicação `n8n_data` montado em `/home/node/.n8n`.
4. A configuração do Caddy e seus volumes de certificados quando o domínio permanece igual.

No ensaio público de 2 de dezembro de 2026 com n8n 3.4.2, PostgreSQL 17.12 e Caddy 2.11.9 ([registro do ensaio](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)), a criação inicial de um contêiner levou o Docker a preencher um volume vazio com arquivos da imagem, interrompendo a extração do backup sobre esse volume. Ao restaurar volumes em um projeto novo, evite o preenchimento automático antes da extração e nunca apague um volume em uso para contornar a checagem.

Na atualização do n8n 2.x para 3.4.2, o esquema do banco é alterado. Voltar para 2.x exige restaurar o backup anterior em volumes separados; trocar apenas a tag da imagem não desfaz as mudanças no banco. Veja o passo a passo completo no [guia em português de atualização para n8n 3.4.2 e teste de restauração](https://github.com/motsell/n8n-compose-starter/blob/main/guides/n8n-3-upgrade-restore.pt-BR.md). Instalações via `npm` ou `npx` devem migrar para Docker antes da versão 3.x, e o suporte ao n8n 1.x termina em 31 de dezembro de 2026.

### 3. Dimensionar o disco para a migração

Durante a restauração, sistema operacional, imagens Docker, arquivos de dump, banco PostgreSQL restaurado (com índices) e espaço temporário de descompactação e WAL ocupam o mesmo disco ao mesmo tempo. Consulte o [guia de VPS para n8n (EN)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=pt_br_docker_n8n) e some os volumes na [calculadora de espaço em disco para Docker (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=pt_br_docker_n8n#migration-disk-fit).

## Planos de VPS Linux KVM na Alemanha e na Finlândia

A MOTSELL oferece servidores Linux KVM autogerenciados com SSD NVMe local em [Nuremberg (`nbg1`) e Falkenstein (`fsn1`), na Alemanha](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=pt_br_docker_n8n), e em [Helsinque (`hel1`), na Finlândia](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=pt_br_docker_n8n). Após a entrega, você recebe um endereço IPv4 (IPv6 se atribuído pelo data center) e acesso SSH `root`. As vCPUs são compartilhadas no host, e a conexão redundante de 10 Gbit/s é compartilhada sem banda garantida por VPS.

| Plano | Recursos | 1 mês | 3 meses | 6 meses | 12 meses |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Os preços do catálogo estão em dólares americanos (USD). O plano de 4 GB de RAM serve como base para fluxos menores; se houver builds paralelos, navegador headless ou cargas JSON grandes junto com o PostgreSQL, compare os planos de 8 GB ou 16 GB. Todos os planos oferecem apenas CPU, sem GPU.

[Contratar VPS para n8n (EN)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=pt_br_docker_n8n#order) · [Página em português sobre a opção Pix](https://motsell.com/pt-br/vps-pix?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=pt_br_docker_n8n) · [Todos os planos VPS Linux (EN)](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=pt_br_docker_n8n#order)

## Pagamento com Pix, fila de entrega e operação

Para o primeiro pedido, você não precisa criar conta prévia na MOTSELL nem adicionar saldo antecipadamente. Depois da confirmação do pagamento, o acesso ao painel chega por e-mail para escolher a cidade disponível e a imagem Linux (incluindo Ubuntu 24.04 com Docker Engine e plugin Compose na seção Applications, quando disponível).

O pagamento passa pelo Digiseller. Na consulta em tempo real do produto (`id_d=2988381`, `v=2`), os métodos listados incluem `PIX`, cartão (`Card`), `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `WebMoney`, `PAYMER`, vale-presente e `Digiseller`. A disponibilidade para o seu país ou conta, a moeda aplicada e o valor final são confirmados na tela de pagamento do Digiseller antes da cobrança; nenhum método ou moeda local específico é garantido. Veja mais detalhes na [página em português sobre Pix](https://motsell.com/pt-br/vps-pix?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=pt_br_docker_n8n).

Antes de concluir o pedido, considere quatro pontos práticos:

- Se houver falta temporária de capacidade na localização escolhida, o pedido pode entrar em fila de espera. O prazo contratado começa quando o servidor é entregue.
- O serviço é autogerenciado: atualizações de sistema, upgrades do n8n e backups externos ficam sob responsabilidade do contratante.
- Os servidores ficam na Alemanha e na Finlândia ([locais disponíveis](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=pt_br_docker_n8n)). Se seus usuários ou webhooks dependem de baixa latência no Brasil, meça o tempo de resposta a partir das redes de origem antes da compra.
- Para confirmar pagamento, fatura ou necessidade de tráfego antes de pagar, escreva para `support@motsell.com`.
