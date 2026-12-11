---
url: https://gustavo210.github.io/automacli-releases/monitor.md
---

# Monitor

O monitor é um servidor local que reúne o estado de todas as tasks: git, pull request, containers, uso de CPU e memória. Ele expõe os dados por HTTP (para painéis e aplicativos) e por MCP (para agentes de IA).

O motor padrão é o daemon Rust `automacli-monitord` (binário no mesmo pacote do automacli, uns 10 MB de memória e CPU
zerada em regime). O servidor Node (`automacli monitor`) continua no pacote como **legado**, para o rollback, e será
removido depois de um tempo de uso do daemon.

```sh
automacli monitor setup           # troca para o daemon Rust, instala como serviço e inicia no login
automacli monitor setup --status  # qual motor está ativo
automacli monitor                 # (legado) servidor Node em primeiro plano, http://localhost:7777
```

::: warning Atenção
A API **não tem autenticação** e aceita requisições de qualquer origem (CORS aberto). Deixe-a acessível só em redes em que você confia, ou atrás de uma VPN como Tailscale ou WireGuard.
:::

## O que é coletado

| Dado | Fonte | Atualização |
|---|---|---|
| Arquivos não commitados, branch publicada e commits atrás do remoto | `git status`, `ls-remote` e `fetch` na task (o nome da branch vem do diretório) | 60 s |
| Containers em execução | `docker compose -p <projeto> ps` | 15 s |
| Pull request, revisões e checks | API do GitHub (precisa de `githubToken`) | 5 min |
| Tamanho aparente | `du` | 5 min |
| Uso real de disco (só btrfs) | `btrfs filesystem du` | 30 min, em segundo plano |
| CPU e memória por serviço | `docker stats`, agrupado pelos labels do Compose | 5 s, últimos 5 min |
| URLs dos serviços | [`urls`](perfil.md#urls) do perfil | a cada consulta |
| Mortes por falta de memória | journal do sistema (systemd-oomd e kernel), só nos cgroups do automacli; sem `journalctl`, o `OOMKilled` registrado pelo Docker | 30 s |
| Recursos da stack de cada task (dependências declaradas e conexões reais aos compartilhados) | compose da task (`depends_on` e variáveis de ambiente), um `docker inspect` em lote e `/proc/<pid>/net/tcp` de cada container das stacks | 10 s, só enquanto há stack de task no ar; sob demanda na rota |
| Atualização dos repos base | `git fetch`, `pull`, codegen e testes do perfil | `baseRepo.autoUpdate.every` de cada repositório |

As estatísticas cobrem qualquer projeto compose em execução na máquina, não só as tasks.

## Disco: aparente e real

Com reflink, as tasks compartilham blocos com o repo base. Ferramentas como `du` não sabem disso e contam cada arquivo inteiro, então dez tasks de 9 GB parecem ocupar 90 GB quando ocupam uma fração. O monitor informa os dois números:

| Campo | O que é |
|---|---|
| `apparentBytes` | Soma do tamanho dos arquivos, como `du` mostra. É quanto ocuparia **sem** o btrfs. |
| `exclusiveBytes` | Blocos que só aquela task usa. É o que volta para o disco ao apagá-la. |
| `total.realBytes` | Ocupação de verdade do diretório das tasks: o exclusivo de todas, mais o compartilhado contado uma vez. |
| `total.savedBytes` | Economia do reflink: aparente − real. |
| `total.sharedBytes` | Blocos compartilhados entre tasks, contados uma vez. |

Cada task traz `storage: {apparentBytes, exclusiveBytes}`, e a resposta de `/api/branches` traz `storage: {measuredAt, measuring, supported, total}` com o resumo. `/api/storage` devolve o relatório inteiro: `{durationMs, measuredAt, measuring, supported, tasks: {<diretório>: {apparentBytes, exclusiveBytes}}, total}`. O campo `sizeBytes` continua sendo o tamanho aparente.

A medição lê os extents de todos os arquivos e leva alguns minutos de CPU, por isso roda em segundo plano com prioridade mínima, no máximo a cada 30 minutos e só quando alguém consulta a API. Até a primeira terminar, `storage` vem `null`. Fora de btrfs não há dado de compartilhamento: `supported` vem `false` e vale só o `sizeBytes`.

## API HTTP

| Método | Rota | Resposta |
|---|---|---|
| `GET` | `/api/health` | `{status, uptimeMs, configLoadedAt}` |
| `GET` | `/api/self` | Custo do próprio monitor: memória, CPU, processos filhos e tráfego do GitHub. Veja [O custo do monitor](#o-custo-do-monitor). |
| `GET` | `/api/branches` | Todas as tasks, cada uma com `agents` (sessões de agente) e, na raiz, `agentd`. |
| `GET` | `/api/branches/:dirName` | Uma task, pelo nome do diretório. `404` se não existir. |
| `GET` | `/api/branches/:dirName/changes` | Commits, arquivos e não commitado da task em relação à principal, mais o `lifecycle`. |
| `GET` | `/api/tasks/:dirName/resources` | Recursos que a stack da task usa: por serviço da task e por serviço compartilhado. Veja [Recursos da stack](#recursos-da-stack). `404` se a task não existir. |
| `GET` | `/api/overview` | Resumo: repositórios, repo base, slots, compartilhados, tasks por ciclo de vida, disco. |
| `GET` | `/api/summary` | Resumo compacto para o telefone: containers no ar e com problema, stacks, tasks (slot, containers, CPU e memória da última amostra, disco real e aparente, URLs, PR com review e checks, arquivos não commitados, `canDelete`), compartilhados, OOM em 24 h, disco real total e espaço. Veja [Acesso do telefone](#acesso-do-telefone). |
| `GET` | `/api/devices` | Aparelhos pareados: escopo, desativado, último acesso, IP, pedidos e conexões abertas. |
| `GET` | `/api/events?since=` | Resumo e alertas em Server-Sent Events. `since` (ou o cabeçalho `Last-Event-ID`) reenvia o que o cliente perdeu; veja [Eventos](#eventos). |
| `GET` | `/api/agents` | Sessões de agente do `automacli-agent` e o estado do daemon: `{agentd: "up" | "down", sessions}`. Veja [Monitor, API e MCP](./agentes.md#monitor-api-e-mcp). |
| `GET` | `/api/agents/stream` | Eventos das sessões em Server-Sent Events (`snapshot`, `session`, `removed`, `state`). |
| `POST` | `/api/agents` | Inicia um agente: `{dirName | taskDir, prompt?, name?}`. Exige escopo de controle fora da máquina. |
| `POST` | `/api/agents/:id/stop` · `/kill` | Pede para encerrar / mata o agente. |
| `DELETE` | `/api/agents/:id` | Esquece a sessão (só as que já saíram). |
| `GET` | `/api/shared` | Serviços compartilhados de cada repositório e onde rodam. |
| `GET` | `/api/diagnose?task=` | Achados do diagnóstico, com severidade e correção; `task` filtra. |
| `GET` | `/api/queues?task=` | Filas SQS por task: nome, `visible` (aguardando consumidor), `inFlight` (em processamento), `delayed` e `state`, mais `endpoint` da API e `ui` (interface web do ElasticMQ); com ElasticMQ compartilhado, separadas por slot pelo sufixo. `task` filtra. |
| `GET` | `/api/stats` | Histórico de CPU/memória de cada projeto compose. |
| `GET` | `/api/stats/:project` | Histórico de um projeto. |
| `GET` | `/api/stats/:project/services` | Histórico por serviço de um projeto. |
| `GET` | `/api/stats/:project/stream` | O mesmo, em Server-Sent Events a cada 5 s. |
| `GET` | `/api/oom?since=24h` | Serviços e processos mortos por falta de memória no período. |
| `GET` | `/api/base` | Histórico das atualizações dos repos base (status, commits, passos e saída). |
| `GET` | `/api/storage` | Uso real de disco: total e por task. `null` até a primeira medição terminar. |
| `POST` | `/api/storage/refresh` | Dispara uma nova medição de disco (ignorado se já houver uma em andamento). |
| `POST` | `/api/cache/invalidate` | Descarta os caches de git, containers, PR, OOM e `du` (não a medição de disco real) e força nova coleta. |
| `GET` · `PUT` | `/api/config/repos/:owner/:repo/profile` | Lê e grava o perfil do usuário. Exige nível de ação, até para ler. Veja [Configuração pelo painel](#configuracao-pelo-painel). |
| `POST` | `/api/config/repos/:owner/:repo/profile/validate` | Valida um texto de perfil com o mesmo parser do monitor, sem gravar. |
| `GET` · `PUT` · `DELETE` | `/api/config/repos/:owner/:repo/templates[/caminho]` | Lista os templates, lê, grava, cria (`PUT` com `etag: "new"`, cria as pastas e recusa com `409` se já existir) e apaga (`DELETE` com `{etag}`; `409` se mudou, `404` se não existe). Sem o diretório de templates, a lista vem vazia e a criação cria o diretório. |
| `POST` | `/api/config/repos/:owner/:repo/templates/rename` | Renomeia ou move um template: `{from, to}` (`404` se `from` não existe, `409` se `to` existe, `400` para `..` ou caminho absoluto). |
| `GET` | `/api/config/repos/:owner/:repo/services` | Serviços do compose do repo base, com portas, volumes e se são compartilhados. |
| `POST` | `/api/config/repos/:owner/:repo/shared` | Marca ou desmarca um serviço em `shared.services`, editando só essas linhas do YAML. |
| `GET` | `/api/config/repos` | Repositórios conhecidos pelas tasks, com o caminho do perfil e a contagem de templates. |
| `POST` | `/api/config/repos/inspect` | `{url}`: roda `automacli repo inspect <url> --json` (tempo limite de 120 s) e devolve em `data` o resultado do CLI (serviços, portas, sugestão de compartilhados). `422` com a mensagem do CLI se o repositório não pôde ser lido. |
| `POST` | `/api/config/repos` | `{url, shared, composeFiles, defaultBranch, convert, sharedUp}`: inicia `automacli repo add --json --yes` em segundo plano e responde `202 {data: {jobId}}`. `409` se o perfil já existe (ou se já há uma adição em andamento para o mesmo repositório); `force: true` sobrescreve o perfil com backup. |
| `GET` | `/api/config/repos/jobs/:jobId` | `{data: {status: running\|ok\|error, steps: [{step, status, message}], baseDir, profilePath, warnings, error, log}}`, lido do log do job. `404` se o monitor reiniciou desde então. |

As rotas `GET /api/*` de dados respondem `{data, timestamp}`. `/api/health` responde `{status, uptimeMs, configLoadedAt}`, os `POST` respondem `{message}` e um caminho inexistente responde `{error}` com 404. O stream SSE envia o array de serviços direto, sem envelope.

### Formato de uma task

```json
{
  "dirName": "task-minha-feature-minha-org-minha-api",
  "directory": "/home/voce/tasks/task-minha-feature-minha-org-minha-api",
  "branch": "minha-feature",
  "owner": "minha-org",
  "repo": "minha-api",
  "uncommittedFiles": 2,
  "generatedFiles": 4,
  "pushedToRemote": true,
  "behindRemoteCount": 0,
  "sizeBytes": 734003200,
  "storage": {"apparentBytes": 734003200, "exclusiveBytes": 52428800},
  "slot": {"slot": 2, "composeProjectName": "minha-api-slot2", "createdAt": "2026-10-05T12:00:00.000Z"},
  "stackRunning": true,
  "runningContainers": ["api", "web"],
  "unhealthyContainers": [{"service": "worker", "state": "exited:137"}],
  "urls": {"api": "http://localhost:4200", "web": "http://localhost:3200"},
  "changes": {"baseBranch": "main", "aheadOfBase": 3, "behindBase": 0, "mergedIntoBase": false, "remoteBranchExists": true, "unpushedCommits": 0, "changedFilesCount": 7, "lastCommitAt": "2026-10-05T11:50:00.000Z"},
  "lifecycle": {"state": "in-review", "canDelete": false, "reasons": ["PR #128 aprovado, aguardando merge"], "blockers": ["2 arquivo(s) não commitado(s)"], "warnings": ["stack no ar: será parada ao apagar"], "wouldFree": {"slot": 2, "exclusiveBytes": 52428800}},
  "pr": {
    "number": 128,
    "title": "Minha feature",
    "url": "https://github.com/minha-org/minha-api/pull/128",
    "state": "approved",
    "reviewState": "approved",
    "reviewCount": 1,
    "mergeable": true,
    "mergeableState": "clean",
    "checks": [{"name": "ci", "state": "success"}]
  },
  "oomKills": [],
  "summary": {"text": "Deploy profissional: CI com testes; falta o publicador de estáticos.", "source": "agent", "updatedAt": "2026-10-05T12:30:00.000Z"},
  "lastScannedAt": "2026-10-05T12:34:56.000Z"
}
```

`oomKills` traz as mortes por falta de memória no slot da task nas últimas 24 horas, no formato abaixo. `changes` resume a diferença em relação à branch principal e `lifecycle` diz em que ponto a task está e se pode ser apagada; os dois estão explicados em [MCP para agentes de IA](mcp.md#ciclo-de-vida-de-uma-task). `unhealthyContainers` lista serviços em `restarting` ou parados com erro. `summary` é o [resumo da task](#resumo-da-task).

Arquivos gerados pelo automacli não contam como trabalho pendente: `uncommittedFiles` (e, portanto, o blocker "arquivo(s) não commitado(s)" do `lifecycle`) só soma o que a pessoa fez. Ficam de fora os templates injetados, as portas reescritas pelas regras `rewrite` do perfil e os arquivos que casam com [`ignoreUncommitted`](perfil.md#ignoreuncommitted) (padrão `PR-*.md`). O total deles aparece em `generatedFiles` e a lista em `changes.generated` (`GET /api/branches/:dirName/changes`). Um arquivo gerado que a pessoa edita, apaga ou renomeia volta a contar. Tasks criadas antes desse registro são adotadas pelo botão "Atualizar" (inclusive quando a task já está atualizada, caso em que só o manifesto é escrito) ou por `automacli override` dentro da task; sem isso só valem os padrões de `ignoreUncommitted`.

`sharedInUse` (em cada task de `/api/branches`) é o resumo barato desse uso, vindo do último resultado em cache: `null` quando o uso real não pôde ser lido ou ainda não foi coletado, ou a lista dos compartilhados com conexões, `[{"service": "database", "connections": 4}]` (vazia sem nenhum em uso). Nunca espera uma coleta.

### Recursos da stack

`GET /api/tasks/:dirName/resources` responde:

```json
{
  "data": {
    "collectedAt": "2026-11-28T14:30:00.000Z",
    "services": [
      {"service": "api", "running": true, "state": "running", "cpuPercent": 3.2, "memoryMb": 412, "dependsOnShared": ["database", "redis"]}
    ],
    "shared": [
      {"service": "database", "running": true, "declared": true, "connections": 4, "from": [{"service": "api", "connections": 3}, {"service": "worker", "connections": 1}]},
      {"service": "elasticmq", "running": true, "declared": false, "connections": 0, "from": []}
    ]
  },
  "timestamp": "2026-11-28T14:30:00.000Z"
}
```

| Campo | Significado |
|---|---|
| `collectedAt` | Quando a coleta foi feita. A rota reaproveita uma coleta de até 10 s. |
| `services[].service` | Serviço da stack da task: os do compose (sem os compartilhados) mais qualquer container do projeto que esteja no ar. |
| `services[].running`, `state` | Se o container está rodando e o estado do Docker (`running`, `exited`, `restarting`...); `state` é `null` sem container. |
| `services[].cpuPercent`, `memoryMb` | Última amostra do `docker stats`; `null` com o container parado ou sem amostra. |
| `services[].dependsOnShared` | Compartilhados que o serviço **declara** usar: `depends_on` dos arquivos de `compose.files` (o override remove os compartilhados do `depends_on`, por isso ele não conta) e variáveis de ambiente cujo valor aponta para um compartilhado. O ambiente é o **real do container** (`docker inspect`, já com o `env_file`), rodando ou parado; sem container, vale o do compose. Veja [como o ambiente é lido](#como-o-ambiente-e-lido). |
| `shared[]` | Todos os compartilhados do repositório (`shared.services` do perfil), do mais usado ao menos usado (depois os declarados, depois por nome). |
| `shared[].running` | O compartilhado está no ar (no projeto do repo base ou, se ele ainda roda num slot, nesse projeto). |
| `shared[].declared` | Algum serviço da task declara depender dele. |
| `shared[].connections` | Conexões TCP estabelecidas **agora** vindas da stack da task para esse compartilhado; `0` sem uso (ou com o compartilhado parado). `null` quando o `/proc` do container não pôde ser lido (rootless, sem permissão, sem PID): o uso real fica indisponível, sem erro, e `declared` continua valendo. |
| `shared[].from` | Serviços da task que mantêm essas conexões, do que mais usa ao que menos usa. |

O uso real vem do kernel, sem root, e é medido **do lado do cliente**: o monitor lê `/proc/<pid>/net/tcp` e `tcp6` de cada container em execução das tasks (e do repo base, compartilhados inclusos) e pega as conexões ESTABLISHED que o container abriu (porta local que não escuta; loopback fica de fora). O destino (IP e porta remotos) conta como um compartilhado quando:

* o IP é de um container compartilhado no ar (em qualquer rede dele) e a porta é uma em que ele escuta (`EXPOSE` ou porta mapeada); ou
* o IP é da própria máquina (interfaces, bridges do Docker, gateways das redes, loopback, `host.docker.internal` quando o container o define) e a porta é uma **publicada no host** por um compartilhado.

O serviço de origem e a task vêm do container do cliente (rótulos do compose). Uma conexão de outro compartilhado (ex.: `opensearch-dashboards` → `opensearch-node1`) conta para a task do repo base, com o serviço de origem.

Por que do lado do cliente: as stacks das tasks não estão na rede dos compartilhados (ficam em `<projeto>-slotN_default`) e falam com eles pelo IP da máquina e a porta publicada (`REDIS_HOST=192.168.0.188`). Esse tráfego passa pelo NAT do Docker, então dentro do compartilhado a origem aparece como o gateway da rede (`172.x.0.1`) e não dá para saber quem conectou; do lado da máquina não há socket do `docker-proxy` e o `conntrack` pede root. Já no `/proc` do cliente a conexão aparece com o destino real. Cada conexão tem um só dono (o cliente), então não há dupla contagem; por isso a contagem do lado do servidor foi removida, e um cliente fora de container (processo na própria máquina) não entra, pois não pertence a nenhuma task. Um container cujo `/proc` não pode ser lido não contribui; se nenhum cliente for legível, `connections` fica `null`. Continua uma rodada de `docker ps` e um `docker inspect` em lote por coleta (cerca de 150 ms com ~40 containers). Um instantâneo de conexões abertas mostra quem usa agora; um cliente que abre e fecha uma conexão por pedido pode não aparecer entre as coletas.

#### Como o ambiente é lido

O valor da variável vira dependência quando: (1) é o nome do serviço compartilhado ou do container (`DB_HOST=database`, `redis://redis:6379`); ou (2) é um endereço da máquina (IP, `localhost`, `host.docker.internal`, `host-gateway`) com uma porta publicada por um compartilhado, na mesma string (`192.168.0.188:3306`, `http://192.168.0.188:9324/...`) ou no par `<PREFIXO>_HOST` + `<PREFIXO>_PORT` (`REDIS_HOST` + `REDIS_PORT`, `DB_HOST` + `DB_PORT`). Não contam: IP da máquina com porta que nenhum compartilhado publica, `_PORT` sem `_HOST`, `_HOST` sem porta e `${VAR}` sem padrão. Só o nome do serviço sai na resposta; valores (que podem ter senha) nunca são registrados nem devolvidos.

A heurística de variáveis de ambiente é conservadora: o valor inteiro precisa ser o host de um compartilhado, `host:porta` ou uma URL (`redis://redis:6379`); `${VAR:-padrão}` vale pelo padrão; um nome solto (sem porta nem esquema) só conta em variável de endereço (`*_HOST`, `*_URL`, `*_ENDPOINT`, `*_ADDR`, `*_SERVER`, `*_DSN`...), para `CACHE_DRIVER=redis` não virar dependência. `env_file` e `${VAR}` sem padrão não são resolvidos.

A coleta periódica (a cada 15 s) só roda enquanto há stack de task, fora o repo base, no ar. Sem ela, a rota coleta sob demanda e `/api/branches` usa o que houver em cache, sem esperar.

::: info Composes com muitos aliases YAML
O compose de desenvolvimento do monorepo reaproveita âncoras (`&x`, `<<: *x`) em dezenas de serviços. O pacote `yaml`
do Node recusava arquivos com mais de 100 aliases (*Excessive alias count*), o coletor tratava isso como "arquivo
inválido" e **não listava nenhum serviço** desse compose: os cinco `necso-api-*` e a dependência `adm-api → elasticmq`
só apareciam no daemon Rust, que lê o arquivo inteiro e estava certo. O limite do coletor Node subiu para 10 000
aliases (com teste); com o motor Node em uma versão anterior, `resources` mostra só os serviços com container no ar.
:::

### Formato de uma morte por falta de memória

```json
{
  "at": "2026-10-05T20:57:26.998Z",
  "kind": "oomd",
  "slot": 4,
  "service": "web",
  "composeProject": "minha-api-slot4",
  "container": "minha-api-slot4-web-1",
  "containerId": "71e074b70d13...",
  "process": null,
  "unit": "docker-71e074b70d13....scope",
  "cgroup": "/automacli.slice/automacli-slot4.slice/docker-71e074b70d13....scope",
  "reason": "memory pressure for /automacli.slice/automacli-slot4.slice being 62.69% > 60.00% for > 10s"
}
```

`kind` é `oomd` (pressão de memória no slice) ou `kernel` (OOM do kernel: teto `MemoryMax` do slice ou memória do sistema esgotada; `process` traz o nome do processo quando lido do journal). `service`, `composeProject` e `container` são `null` para processos do host e para containers removidos antes de o monitor os ter visto.

`pr.state` é `draft`, `merged`, `closed`, `approved` (aberto e aprovado) ou `open`; `reviewState` é `approved`, `changes_requested`, `pending` ou `none`; `checks[].state` é `success`, `failure`, `error` ou `pending`.

`slot` e `urls` são `null` em tasks clonadas com `--no-slot` (nelas `stackRunning` é `false` e `runningContainers` é `[]`); `urls` também é `null` quando o perfil da task é inválido. `pr` é `null` sem token ou sem pull request.

### Formato das estatísticas

`/api/stats` devolve `[{composeProjectName, history}]`; `/api/stats/:project` devolve só o `history` do projeto; `/api/stats/:project/services` e o `/stream` devolvem um item por serviço, do mais pesado para o mais leve:

```json
[
  {
    "service": "api",
    "history": [{"cpuPercent": 3.2, "memoryMb": 412, "timestamp": "2026-10-05T12:34:50.000Z"}]
  }
]
```

`history` guarda até 60 amostras, uma a cada 5 segundos. O `docker stats` só roda enquanto alguém consome estatísticas (`/api/stats*`, o stream, `/api/summary` e `/api/events` abertos): cada pedido mantém a coleta ligada por 60 segundos, e sem consumidor ela para. A primeira requisição depois de um período parado dispara uma amostra e responde com ela.

## O custo do monitor

O monitor é um observador e não deve pesar mais do que aquilo que observa. O daemon Rust se contém por construção (sem varredura periódica, `MemoryMax=96M`, `CPUWeight=idle`); a lista abaixo descreve o motor Node (legado), que se contém assim:

* **Unidade systemd com limites.** `monitor setup` grava `Nice=10`, `CPUWeight=idle`, `IOSchedulingClass=idle`, `MemoryHigh=384M`, `MemoryMax=768M` e `TasksMax=96`. Para valer numa instalação antiga, rode `automacli monitor setup` de novo e `systemctl --user restart automacli-monitor`.
* **Ações pesadas fora do cgroup.** `clone`, `base update` (inclusive o agendado por `baseRepo.autoUpdate`, que roda `automacli base update` num scope e lê o resultado do histórico; sem `systemd-run` atualiza dentro do monitor como antes; se o processo termina sem gravar resultado, o monitor avisa uma vez e espera 5 min, 15 min, 1 h e no máximo 6 h entre as tentativas) e o `rm -rf` da lixeira rodam num scope próprio (`systemd-run --user --scope --slice=automacli.slice --nice=10`, com `ionice -c3` dentro) quando o `systemd-run` existe; assim não contam no `MemoryMax` do monitor. Sem `systemd-run`, são criados como antes. `AUTOMACLI_NO_SCOPE=1` desliga o scope.
* **Um scan por vez.** Chamadas simultâneas de `scanAll` (observador de 30 s, rotas HTTP, MCP) dividem o mesmo scan; ele examina no máximo 4 tasks ao mesmo tempo. `scanOne` reaproveita o scan de menos de 10 s.
* **Um `docker ps -a` para todas as stacks** por scan (cache de 25 s), no lugar de um `docker compose ps` por task. Os campos `stackRunning`, `runningContainers` e `unhealthyContainers` são os mesmos.
* **GitHub com memória.** Um endpoint que responde 403 (token sem permissão, como `check-runs`) fica desligado por 24 h e é registrado uma vez no log; o campo `checks` continua com o que os outros endpoints devolvem. Quando `x-ratelimit-remaining` zera, ou há `retry-after`, o coletor pausa até o reset e as tasks mantêm o último PR conhecido.
* **Ações invalidam só a task.** Parar, subir e remover uma task descartam o cache dela e o instantâneo do Docker; `/api/cache/invalidate`, mudança de config e as ações de compartilhados continuam zerando tudo.
* **Lixeira devagar.** O `rm -rf` roda com `nice -n 19 ionice -c3`, um por vez: uma remoção que chega no meio espera a anterior terminar.

`GET /api/self` mede o resultado:

```json
{
  "data": {
    "rssBytes": 142606336,
    "cpuSeconds": 12.4,
    "uptimeSeconds": 3600,
    "liveChildren": 2,
    "spawnsPerMinute": 18,
    "githubCallsPerHour": 40,
    "githubAvoidedPerHour": 310
  }
}
```

| Campo | O que é |
|---|---|
| `rssBytes` | Memória residente do processo do monitor (os filhos não entram). |
| `cpuSeconds` | CPU acumulada do processo (usuário + sistema). Compare duas leituras para obter o uso por intervalo. |
| `liveChildren` | Filhos diretos vivos agora, lidos de `/proc/<pid>/task/<pid>/children`; `null` se o kernel não expõe. |
| `spawnsPerMinute` | Processos criados no último minuto pelos pontos contados: git (coletores, `simple-git`, sync, mãe), `du`, `docker`, `clone`, `base update` e lixeira. |
| `githubCallsPerHour` | Requisições enviadas ao GitHub na última hora. |
| `githubAvoidedPerHour` | Requisições que o cache negativo ou a pausa por limite evitaram na última hora (os "403 evitados"). |

## Acesso do telefone

O monitor escuta em todas as interfaces, mas só a própria máquina usa a API sem autenticação (painel, CLI, `curl` local), seja por `localhost`, seja por um IP dela mesma, como o painel Quickshell faz. De fora, cada pedido precisa do token de um aparelho pareado. Sem nenhum aparelho pareado, pedidos de fora recebem `401`.

```sh
automacli monitor pair s24              # token com controle (parar e iniciar stacks) e QR code
automacli monitor pair tablet --read-only
automacli monitor pair --list           # último acesso, IP e conexões abertas de cada aparelho
automacli monitor pair --disable s24    # o token para de valer e as conexões caem; --enable reativa
automacli monitor pair --revoke s24
```

Cada aparelho tem um **escopo**: `control` (padrão ao parear) pode chamar as ações abaixo; `read` só lê (`POST` responde `403`). Aparelhos pareados antes de existir escopo contam como `read`: pareie de novo para ganhar controle. `--disable` mantém o aparelho no `config.json` mas recusa o token e fecha as conexões de eventos dele na hora; `--revoke` apaga. `GET /api/devices` lista os aparelhos com último acesso, IP, quantidade de pedidos e conexões abertas (o token nunca sai da máquina; só os últimos 6 caracteres).

| Método | Rota | Ação |
|---|---|---|
| `POST` | `/api/tasks/:dirName/stack/stop` | Para a stack da task (recusa se ela hospeda os compartilhados). |
| `POST` | `/api/tasks/:dirName/stack/start` | Sobe a stack: `commands.start` do perfil ou `docker compose -p <projeto> -f <arquivos> -f <override> up -d` dentro da task. |
| `POST` | `/api/tasks/:dirName/remove` | Apaga a task como `automacli branches --remove`: só quando o ciclo de vida diz que pode (`canDelete`); sem `force`. |
| `POST` | `/api/tasks/:dirName/parent` | Define a task-mãe: corpo `{"branch": "<branch-mãe>"}`; `{"branch": null}` limpa e volta à inferência. Responde `{data: <task>}`. Veja [Task-mãe](#task-mae-e-subtarefas). |
| `POST` | `/api/tasks/:dirName/summary` | Grava o resumo da task: corpo `{"text": "<resumo>"}` (`source`, se vier, só pode ser `"manual"`; o MCP é quem grava como `agent`). Responde `{data: <task>}` com o `summary` novo. `422` para texto vazio, só espaços, corpo inválido e repo base; `404` para task inexistente. Veja [Resumo da task](#resumo-da-task). |
| `DELETE` | `/api/tasks/:dirName/summary` | Apaga o resumo gravado; a task volta ao rascunho automático. |
| `POST` | `/api/tasks/:dirName/terminal` | Abre um terminal na máquina (`202 {ok: true}`), na pasta da task; com `{"container": "<serviço>"}`, um shell dentro do serviço compose (`docker compose -p <projeto> exec`). Da própria máquina ou de uma sessão com senha ([acesso de outros aparelhos](#acesso-de-outros-aparelhos)); aparelho pareado, mesmo de controle, recebe `403`. |
| `POST` | `/api/tasks/:dirName/sync` | O "Atualizar" do painel: traz a branch principal (`{"from": "base"}`, padrão) ou a da mãe (`"parent"`) para a task. Veja [Atualizar uma task](#atualizar-uma-task). |
| `POST` | `/api/shared/:owner/:repo/up` | Sobe (ou migra para o repo base) os compartilhados. |
| `POST` | `/api/shared/:owner/:repo/down` | Para os compartilhados; o monitor só os sobe de novo no próximo boot ou com `shared up`. |

As ações de stack, remoção e compartilhados respondem `{data: {ok, message, steps}}` com `200` quando fizeram e `409` quando se recusaram (motivo em `message`); task inexistente é `404`. As ações novas (`parent`, `summary`, `terminal`, `sync`) respondem erros como `{error}` em português. Da própria máquina não precisam de token. Depois de qualquer ação sobre uma task, o monitor descarta o cache dela e emite o evento `task-changed` (`data: {dirName, action}`) em `/api/events`, para o painel recarregar.

### Proteção contra CSRF

Como o painel roda num navegador, um site qualquer aberto nele poderia mandar um `POST` para `localhost:7777`. Nos métodos que mudam estado (tudo que não é `GET`, `HEAD` ou `OPTIONS`), um pedido com cabeçalho `Origin` só passa se a origem for a do próprio monitor: `http://localhost:<porta>`, `http://127.0.0.1:<porta>` ou `http://<IP da máquina>:<porta>`. Qualquer outra origem recebe `403`. Pedidos sem `Origin` (`curl`, app Android, CLI, scripts) continuam passando, porque navegadores sempre mandam `Origin` em `POST` entre origens. O CORS também só libera origens externas para leitura (`GET`): o preflight de uma escrita vinda de outro site não recebe `Access-Control-Allow-Origin`. Abrir o painel por um nome de máquina (em vez de `localhost` ou do IP) é bloqueado.

O QR code é um link `automacli://pair?url=…&token=…&name=…` que o app do automacli abre ao ser lido pela câmera. O token vai em `Authorization: Bearer <token>` ou, para um `EventSource` de navegador, em `?token=`. Os aparelhos ficam em `monitor.devices` do `config.json`; parear e revogar valem assim que o monitor relê o arquivo, sem reiniciar. Não há TLS: o acesso é pensado para a rede local (o app só conecta quando está no mesmo Wi‑Fi do PC).

## Acesso de outros aparelhos

Além do app (token de aparelho), o painel web abre em outro computador ou tablet da **rede local**, com dois níveis. Os segredos ficam em `monitor.panel` do `config.json`: `viewToken` (32 bytes em base64url) e `passwordHash` (`scrypt$N$r$p$sal$hash`, sal novo por senha; a senha nunca é gravada).

```sh
automacli ui share              # link de leitura por IP da rede: http://<ip>:7777/ui/?v=<token>
automacli ui share --rotate     # novo token: links e sessões de leitura antigos deixam de valer
automacli ui password           # define a senha das ações (pede duas vezes, sem eco, mínimo 8 caracteres)
automacli ui password --clear   # remove a senha: ações remotas desligadas
```

| Nível | Como entra | O que pode |
|---|---|---|
| Leitura | Abrir o link com `?v=<token>`: o painel chama `GET /api/panel/view?v=…`, ganha o cookie `automacli_view` e tira o token da URL. | Só `GET`/`HEAD`: ver tasks, recursos, eventos (SSE). |
| Admin | `POST /api/panel/login {"password": "…"}`: cookie `automacli_admin`, sessão de 12 h sem renovação. | Leitura e todas as ações (parar/subir stack, atualizar, remover, task-mãe, compartilhados) e **abrir o terminal**, que abre no desktop do monitor, não no navegador. |
| Aparelho pareado | `Authorization: Bearer <token>` (app Android), como antes. | Leitura; escrita só com escopo `control`. **Não abre terminal**, nem o de controle (`403`). |
| Local | Pedido da própria máquina. | Tudo, sem senha, como sempre. |

Rotas do painel, sempre acessíveis (só o necessário para o front se autenticar; todas com `Cache-Control: no-store`):

| Rota | Resposta |
|---|---|
| `GET /api/panel/view?v=<token>` | `204` com cookie de leitura; `401 {error}` se o token for inválido. |
| `GET /api/panel/session` | `{local, viewer, admin, passwordConfigured, adminExpiresAt}`. |
| `POST /api/panel/login` | `200 {adminExpiresAt}`; `400` corpo inválido; `401` senha errada; `409` sem senha configurada; `429` com `Retry-After` depois de 5 erros em 15 min (por IP; acerto zera). |
| `POST /api/panel/logout` | `204`; apaga a sessão e o cookie. |

Qualquer outra rota de fora da máquina sem permissão responde `401`/`403` com `{error, needs}`: `needs: "view"` (falta o link), `"password"` (falta a senha) ou `"password-not-set"` (`403`: nenhuma senha definida, então ações remotas estão desligadas). `/ui/*` (arquivos estáticos) não exige nada.

Detalhes de segurança:

* O cookie de leitura guarda um HMAC do token, não o token. O cookie de admin é um valor aleatório de 32 bytes cuja sessão só existe na memória do monitor: reiniciar o monitor encerra todas as sessões admin. Ambos são `HttpOnly` e `SameSite=Strict`.
* `ui share --rotate` invalida os cookies de leitura; `ui password` (trocar) e `ui password --clear` invalidam as sessões admin. O monitor relê o `config.json` sozinho, sem reiniciar.
* Escrita remota por cookie exige `Origin` igual à origem do monitor (a [proteção contra CSRF](#protecao-contra-csrf) sozinha deixaria passar um pedido sem `Origin`).
* Senha, token, cookie e hash nunca vão para o log. Respostas de `/api/` e `/ui/` saem com `Referrer-Policy: no-referrer` e `X-Content-Type-Options: nosniff`.
* **Não há TLS.** Senha, cookies e o link trafegam em HTTP puro na rede: use só em rede local confiável, nunca em Wi-Fi público, e não exponha a porta na internet nem faça redirecionamento de porta no roteador.
* Revogar: `ui share --rotate` (leitura), `ui password --clear` (ações) e `monitor pair --revoke` (aparelhos).

## Painel web

`automacli ui` abre `http://localhost:7777/ui/`, uma página servida pelo próprio monitor (arquivos de `dist/web`, gerados por `pnpm build`; sem eles, `/ui/` responde um 404 pedindo o build). Ela lista as tasks em árvore, mostra o estado de cada uma e dispara as ações da API acima (parar e subir stack, atualizar, abrir terminal, remover). `/ui/` não exige token: só entrega arquivos estáticos; os dados vêm de `/api/*`, com as mesmas regras de acesso (de outro aparelho, veja [Acesso de outros aparelhos](#acesso-de-outros-aparelhos)).

O terminal que `POST /api/tasks/:dirName/terminal` abre é o `terminal` do `config.json` (padrão `alacritty`; também `foot`, `kitty`, `konsole`, `gnome-terminal` e, genericamente, qualquer um que aceite `-e <comando>`). O monitor precisa de acesso à sessão gráfica (`DISPLAY` ou `WAYLAND_DISPLAY`); um serviço systemd de usuário herda isso quando você importa o ambiente (`systemctl --user import-environment DISPLAY WAYLAND_DISPLAY`).

### Endereços do painel

O painel usa o TanStack Router com caminhos reais sob `/ui/` (o monitor responde `index.html` para qualquer `/ui/*`), então o botão voltar/avançar do navegador funciona e cada tela, filtro e task aberta tem um link que se copia e se compartilha.

| Endereço | Tela |
|---|---|
| `/ui/` | Redireciona para `/ui/tasks` (com a última busca usada) |
| `/ui/tasks?view=&sort=&state=&uncommitted=&removable=&shared=&q=` | Lista, árvore ou grafo. A URL guarda a visão (`list`, `tree`, `graph`), a ordenação, os estados (`state` se repete: `state=merged&state=closed`), os três filtros (`1`) e o texto da busca. Valor inválido ou igual ao padrão sai da URL. |
| `/ui/tasks/<dirName>` | A mesma lista com os detalhes dessa task abertos e a página rolada até ela (no grafo, a task fica selecionada). "Fechar" volta para `/ui/tasks` com a mesma busca. Task que não existe: a lista normal com o aviso "Task não encontrada". |
| `/ui/queues` | Filas |
| `/ui/config` | Redireciona para `/ui/config/repos` |
| `/ui/config/repos` | Repositórios: um cartão por repositório conhecido, com atalhos para perfil, serviços compartilhados e templates |
| `/ui/config/repos/new?job=<id>` | Assistente "Adicionar repositório" (link, serviços, criação). Com `job`, retoma o acompanhamento de uma criação em andamento ou já terminada |
| `/ui/config/<owner>/<repo>/shared` | Serviços compartilhados |
| `/ui/config/<owner>/<repo>/templates`, `/templates/<caminho>` | Arquivos de template (lista, "Novo arquivo", renomear, apagar) e o editor de um arquivo (o caminho pode ter subpastas, como `templates/apps/users-front/.env.template`) |
| `/ui/config/<owner>/<repo>/profile` | Perfil (YAML), avançado |

Quem abre `/ui/config/...` sem ser acesso local ou administrador cai em `/ui/tasks`. O `?v=` do link de visualização é trocado pelo cookie e retirado do endereço antes de a rota ser lida, e a rota profunda do link continua. `#tasks`, `#queues` e `#config` de links antigos viram `/ui/tasks`, `/ui/queues` e `/ui/config` na abertura. Abrir `/ui/tasks` sem parâmetros restaura a última busca usada (guardada no `localStorage`, junto com os grupos recolhidos, que não vão para a URL). Mudar busca e filtros troca a URL no lugar (não enche o histórico); abrir uma task ou trocar de tela cria uma entrada. O título da aba segue a rota (`automacli · Tasks`, `automacli · <branch>`, `automacli · Configuração · <arquivo>`).

### Atalhos do teclado

O painel tem atalhos (TanStack Hotkeys); `?` abre o diálogo "Atalhos do teclado" (também o ícone de teclado no rodapé do menu lateral), que lista todos por tela e deixa trocar a tecla de cada um ("Alterar", "Restaurar padrão"). A troca fica no `localStorage` do navegador. Teclas soltas nunca disparam dentro de campos de texto, seletores, diálogos e do editor de Configuração.

| Tela | Atalho | O que faz |
|---|---|---|
| Qualquer | `/` | Foca a busca (vai para Tasks se estiver em outra tela) |
| Qualquer | `?` | Abre os atalhos |
| Qualquer | `g` e depois `t` / `f` / `c` | Tasks / Filas / Configuração (esta só no acesso local ou de administrador) |
| Qualquer | `Esc` | Fecha o diálogo aberto; com o foco na busca, limpa o texto |
| Tasks | `1` / `2` / `3` | Lista / Árvore / Grafo |
| Tasks | `e` / `w` | Expandir tudo / recolher tudo (Árvore e Grafo) |
| Configuração | `Ctrl+S` | Grava o arquivo aberto |

### Atualização ao vivo do painel

O painel escuta `GET /api/events` e recarrega as tasks e as filas quando chega um evento. Rajadas são agrupadas: dezenas de `task-changed` em menos de meio segundo (por exemplo `automacli override` em 27 tasks) viram uma só leitura de `/api/branches` e `/api/queues`, no fim de uma janela de 500 ms; os eventos `resources` de cada task são reunidos em 300 ms e cada task é relida uma vez. Sem o stream, o painel volta a consultar a cada 15 s.

### Resumo da task

Cada task em `GET /api/branches` e `GET /api/branches/:dirName` traz `summary`, sempre presente: `{text, source, updatedAt}`.

| `source` | De onde vem |
|---|---|
| `agent` | O agente de IA registrou com a ferramenta MCP `set_task_summary`. |
| `manual` | Uma pessoa gravou com `automacli task summary "..."` ou `POST /api/tasks/:dirName/summary`; `updatedAt` é a data da gravação. |
| `auto` | Ninguém escreveu: rascunho montado pelo monitor, com `updatedAt: null`. O repo base mostra sempre um texto fixo `auto`. |

O texto gravado fica no `.slot` (`summary`, `summarySource`, `summaryUpdatedAt`; tasks antigas sem os campos recebem o rascunho). A gravação lê o `.slot`, troca só esses campos e grava por arquivo temporário + rename, então os outros campos ficam como estavam e quem lê nunca vê o arquivo pela metade; duas gravações seguidas, a última vence. Antes de gravar, o texto é normalizado: sem HTML, espaços repetidos colapsados, quebras de linha mantidas, no máximo 600 caracteres (o excedente é cortado em palavra com "…", sem erro). O monitor relê o `.slot` ao gravar e quando o arquivo muda, inclusive quando é o CLI que grava.

O rascunho `auto` usa a branch (tira o prefixo `feat/`, `fix-`, `chore-`... e humaniza o resto; uma chave de ticket `ABC-123` no começo vira "ABC-123: ..."), até três assuntos dos commits próprios mais recentes (sem merges nem `wip`) e o título do PR. Não dispara git: o monitord usa os commits que já estão em memória da última leitura de `/api/branches/:dirName/changes` (sem ela, o rascunho tem só a branch e o PR); o monitor em Node usa os da coleta que já faz. Nunca passa de 600 caracteres.

No painel o resumo aparece como subtítulo da linha da task (lista e árvore, em uma linha com reticências; "rascunho:" em itálico quando é `auto`; some abaixo de 640 px) e do nó do grafo (60 caracteres), numa seção "Resumo" nos detalhes com a origem e um botão de lápis que abre a edição (Ctrl+Enter salva, Esc cancela, "Limpar" volta ao rascunho; exige o nível de ação como as outras ações) e entra na busca. O diff entre os dois motores trata `summary` como campo *soft*. A busca do painel é feita no próprio painel; não há filtro de texto no servidor.

### Task-mãe e subtarefas

Cada task em `GET /api/branches` traz `parent`: `null` ou `{branch, dirName, source}`. `dirName` é o diretório da task-mãe, ou `null` quando ela já foi removida (o painel mostra a filha como órfã). `source` diz de onde vem a relação:

| `source` | Origem |
|---|---|
| `recorded` | `automacli clone --from <mãe>` (ou `from` no `create_task`) gravou `parentBranch` no `.slot`, mesmo quando a branch da filha já existia no remoto. `--from` igual à principal não grava. |
| `manual` | Definida no painel (`POST .../parent`); vence a gravada pelo clone. |
| `inferred` | Tasks sem `parentBranch`: deduzida em memória do histórico git, pela regra abaixo. |

**Como a mãe é inferida.** Cada task tem o conjunto de commits que estão nela e não estão na principal (`ahead`). Para uma task T, uma outra task C é candidata a mãe quando divide ao menos um desses commits com T e não descende de T (quem tem todos os commits de T e mais é filha, ou mesclou T, nunca mãe). Vence a candidata que divide mais commits; assim a mãe que avançou depois do nascimento da filha (rebase, merge da principal, commits novos) continua sendo achada, mesmo com a ponta dela fora do conjunto da filha. No empate, vale a regra clássica (a ponta da candidata está nos commits de T), e precisa sobrar uma só. Sem nenhuma clássica, vale a candidata mais antiga (`createdAt`), se for única. Uma candidata cuja ponta não está nos commits de T só conta quando as duas datas de criação são conhecidas e ela é mais antiga, porque só pelos commits uma mãe que avançou e uma filha que avançou são iguais. Se a vencedora tem o mesmo HEAD da task, só vale quando é a única e foi criada antes. Empate que sobra ou data desconhecida deixam `parent` nulo, em vez de chutar. O `ahead` é limitado a 5000 commits; em branches maiores o cálculo da interseção é parcial.

**Por que tasks soltas existem e como resolver.** Duas tasks que nasceram da principal, sem commits em comum com a "mãe" (ou uma task com HEAD igual ao da principal), não têm relação nenhuma no git: nenhuma regra consegue ligá-las. Nesses casos a mãe só pode ser informada. Três caminhos: (1) botão "Definir mãe" nos detalhes da task, que grava a fonte `manual`; (2) a "Sugestão" que o painel mostra nos detalhes de uma task sem mãe (mesma chave de ticket, palavras em comum no nome da branch, criada antes), com o botão "Usar", que faz o mesmo que "Definir mãe"; (3) criar a task já com `--from <mãe>` (ou `from` no `create_task` do MCP), que grava a fonte `recorded`.

A inferência custa duas chamadas ao git por task (`rev-parse` e `rev-list` contra a principal), com cache de 60 s e no máximo 4 em paralelo; a mãe é achada em memória. `POST .../parent` recusa o repo base (`400`), a task como mãe dela mesma, mãe de outro `owner/repo` e qualquer ciclo.

### Atualizar uma task

`POST /api/tasks/:dirName/sync` com `{"from": "base"}` (padrão: `origin/<branch principal>`) ou `{"from": "parent"}` (`origin/<branch da mãe>`; `400` sem mãe; a branch da mãe precisa estar no remoto). É o botão "Atualizar" do painel Quickshell, sem caminhos fixos e sem shell:

1. Busca a branch no `origin`. Se a task já a contém, responde `200 {data: {updated: false, from, stash: null}}` sem mexer em nada.
2. Trabalho local (inclusive arquivos novos) vai para um stash `automacli-sync <data ISO>`.
3. `git merge --no-edit origin/<branch>`. Depois, o stash volta (`git stash pop`).
4. Remove `.artifact-cache` e recoloca os [templates](perfil.md) do usuário que sobrescrevem arquivos versionados da task (por exemplo scripts pessoais); os demais templates não são tocados.
5. Responde `200 {data: {updated: true, from, stash}}` (`stash` é a mensagem do stash que guardou e já devolveu o trabalho).

Um conflito, no merge ou na volta do stash, responde `409 {error, conflicts: [arquivos], stash}`. Nada é desfeito: o merge fica aberto para resolver à mão e o stash continua guardado (`git stash list`). Uma nova chamada com o merge aberto também responde `409`. Há uma atualização por task por vez (a segunda concorrente recebe `409`) e cada comando git tem tempo limite.

### Configuração pelo painel

O ícone de engrenagem (**Configuração**) do menu lateral abre uma tela inteira, com a lista de arquivos à esquerda e o editor ocupando o resto, para editar, sem sair do navegador, três coisas de cada repositório que tem task:

* **Perfil (YAML):** `~/.config/automacli/repos/<owner>-<repo>.yml`, em um editor com realce de sintaxe (CodeMirror, servido pelo próprio monitor, sem CDN). Os comentários e a ordem do arquivo ficam como você os escreveu. **Validar** roda o mesmo parser que o monitor usa; **Salvar** (ou Ctrl+S) grava.
* **Templates:** os arquivos de `~/.config/automacli/templates/<owner>-<repo>/`, em árvore de pastas. Dá para editar, criar (inclusive em pastas novas), renomear e apagar arquivos; arquivos novos nascem com permissão `0600`. Arquivos binários aparecem na lista, mas não abrem.
* **Serviços compartilhados:** uma tabela com os serviços do `compose` do repo base, as portas e os volumes de cada um e uma chave para marcar quais entram em `shared.services`. A chave altera só as linhas dessa lista no YAML. Formatos que o editor automático não sabe tratar com segurança (`shared` em linha, âncoras, `<<`, duas chaves `shared:`) são recusados com a orientação de editar o YAML à mão.

**Quem pode.** O perfil tem comandos de shell que o monitor executa e os templates têm segredos (`.env`), então ler também exige o nível de ação: a própria máquina, um aparelho pareado com controle (`automacli monitor pair <nome>`, sem `--read-only`) ou a sessão de administrador por senha. Um aparelho só de leitura recebe `403` em todas as rotas `/api/config/*`, e o painel nem mostra o ícone de Configuração no menu lateral. Essas rotas também não respondem a pedidos de outros sites (sem cabeçalho CORS) e a proteção contra CSRF vale para as gravações.

**Como a gravação funciona:**

* **etag e `409`:** cada leitura devolve um `etag` (tamanho e data de modificação do arquivo). A gravação manda o `etag` que o painel viu; se o arquivo mudou no disco desde então (outra aba, o CLI, um editor), a resposta é `409` e nada é gravado. O painel avisa e oferece **Recarregar do disco**.
* **Validação:** o texto do perfil passa pelo parser do monitor antes de ser gravado; YAML inválido volta `422` e o arquivo não é tocado, porque um perfil inválido faria o monitor tratar o repositório como sem perfil. A validação é a do monitor; o CLI não tem um comando que valide um arquivo avulso, então regras que só o `zod` do CLI aplica aparecem no próximo comando que carregar o perfil (confira com `automacli profile`).
* **Backup:** antes de substituir um perfil existente, o monitor copia o antigo para `<arquivo>.bak-AAAAMMDD-HHMMSS` ao lado dele, com as mesmas permissões. Templates não têm backup.
* **Escrita atômica:** o texto vai para um arquivo temporário no mesmo diretório e é renomeado por cima, então um leitor nunca vê o arquivo pela metade. A permissão do arquivo é preservada (um perfil `0600` continua `0600`).
* **Limites:** até 512 KiB por arquivo. Caminhos com `..`, absolutos ou links simbólicos que saiam do diretório de templates são recusados.

**Quando a mudança vale:**

* O monitor observa `repos/` e recarrega o perfil na hora que ele é gravado.
* Os **templates** não são observados e só são aplicados em tasks novas (`automacli clone`), no `sync` e no `base update`. Tasks que já existem não mudam.
* **Marcar ou desmarcar um serviço compartilhado** vale na próxima subida das stacks: as que já estão no ar continuam como estão até reiniciarem, e a mudança altera as portas e os volumes das tasks (um serviço compartilhado mantém a porta original; um por slot ganha `porta + slot × offset`). Reinicie as stacks que usam o serviço.

Um repositório que só tem o `.automacli.yml` versionado (sem perfil do usuário) aparece com "não existe": o painel não cria o arquivo, e a tela mostra o caminho e o comando `automacli init --global` para gerá-lo.

### Adicionar repositório pelo painel

Para registrar um repositório sem terminal, o painel cola a URL (https ou ssh do GitHub, ou um caminho local) e chama `POST /api/config/repos/inspect`. O monitor roda `automacli repo inspect <url> --json`, que faz um clone raso e esparso num diretório temporário (só os arquivos compose, `.automacli.yml`, `Makefile` e `package.json`) e devolve os serviços com a sugestão de quais são compartilhados. Depois que a pessoa marca os compartilhados, `POST /api/config/repos` inicia `automacli repo add --json --yes` como job em segundo plano: grava o perfil em `repos/<owner>-<repo>.yml`, cria o diretório de templates, clona o repo base em `task-base-<owner>-<repo>`, converte em subvolume btrfs (se o diretório das tasks está em btrfs) e sobe os compartilhados. O CLI escreve uma linha JSON por etapa (`validate`, `profile`, `templates`, `base`, `convert`, `shared`, `done`) no log do job, e o painel acompanha por `GET /api/config/repos/jobs/:jobId`. Conversão e subida dos compartilhados que falham só geram avisos; falha na validação, no perfil ou no clone do repo base encerra o job com `error` (e desfaz o perfil recém-criado, para a pessoa tentar de novo). O job roda no mesmo escopo de baixa prioridade da atualização do repo base e sobrevive a um reinício do monitor, mas o monitor só lembra dos 20 últimos. Ao terminar, e a cada gravação de perfil ou template pela API, o monitor emite o evento `config-changed` para o painel recarregar a configuração.

No painel isso é o botão **Adicionar repositório** da tela Configuração (`/ui/config/repos/new`): o passo 1 chama `inspect` (com aviso de espera de até 2 minutos e a caixa "forçar" quando já existe perfil ou repo base), o passo 2 mostra os serviços lidos com a sugestão de compartilhados pré-marcada e as opções de conversão e subida, e o passo 3 acompanha o job a cada 2 s. O `jobId` fica no endereço (`?job=`), então sair da tela e voltar retoma o acompanhamento; se o monitor reiniciou, a API responde `404` e o painel oferece começar de novo. Em Templates, "Novo arquivo" faz `PUT` com `etag: "new"`, e renomear e apagar usam `POST .../templates/rename` e `DELETE` com o `etag`.

## Eventos

`GET /api/events` mantém a conexão aberta e manda um evento por linha `data:`, com `id` igual ao número de sequência e `event` igual ao tipo. Ao conectar, o cliente recebe o último resumo; com `since=<id>` (ou `Last-Event-ID`) recebe também o que perdeu enquanto esteve fora. O monitor guarda os últimos 500 eventos; se o cliente perdeu mais do que isso, chega um `event: reset` e ele deve recarregar o estado por `/api/summary`. Um comentário `: ping` a cada 20 s mantém a conexão viva.

| Tipo | Nível | Quando |
|---|---|---|
| `summary` | info | O resumo mudou (container subiu ou caiu, stack parou, compartilhado voltou...) ou passaram 2 min desde o último, para CPU e memória seguirem atuais. `data` traz o resumo inteiro. |
| `container-unhealthy` / `container-recovered` | error / info | Um container entrou em `restarting` ou parou com erro, e quando voltou. |
| `shared-stopped` / `shared-recovered` | error / info | Um serviço compartilhado parou, e quando voltou. |
| `space-low` / `space-recovered` | warn ou error / info | Espaço não alocado do btrfs baixo ou crítico. |
| `oom` | error | Serviço morto por falta de memória (o mesmo que gera a notificação de desktop). |
| `base-update-failed` | warn | A atualização automática do repo base falhou. |
| `task-changed` | info | Uma ação (`start`, `stop`, `remove`, `parent`, `summary`, `sync`) mudou uma task; `data: {dirName, action}`. O painel recarrega só aquela task. Com `action: "resources"`, o que a stack da task usa mudou: um compartilhado passou a ser usado, deixou de ser, ou mudou quem o usa (`sharedInUse` e `/api/tasks/:dirName/resources`). Variar só o número de conexões não gera evento. |
| `config-changed` | info | Um perfil ou template foi gravado pela API, ou um job de "adicionar repositório" terminou; `data: {what: "profile" \| "template" \| "repo-add", owner, repo}`. O painel invalida as consultas de configuração. |
| `task-changed` | info | Uma ação (`start`, `stop`, `remove`, `parent`, `sync`) mudou uma task; `data: {dirName, action}`. O painel recarrega só aquela task. Com `action: "resources"`, o que a stack da task usa mudou: um compartilhado passou a ser usado, deixou de ser, ou mudou quem o usa (`sharedInUse` e `/api/tasks/:dirName/resources`). Variar só o número de conexões não gera evento. |

Cada evento tem `key`, que identifica a condição (ex.: `unhealthy:<task>:<serviço>`): o alerta e a recuperação compartilham a mesma `key`, para o cliente apagar a notificação quando o problema some. O observador roda a cada 30 s; o que já estava quebrado quando o monitor iniciou não gera alerta de novo, só aparece no resumo.

## Repos base atualizados sozinhos

Com `baseRepo.autoUpdate.enabled: true` no perfil, o monitor verifica no intervalo configurado se a branch principal avançou e, se avançou, atualiza o repo base, regenera os artefatos, roda os testes declarados e, por fim, o `warmup`. Um repo base com alterações locais não é tocado. Assim o próximo `clone` já parte de um base pronto, sem o prompt de atualização. Falhas no pull, no codegen ou nos testes geram notificação de desktop (`autoUpdate.notify`, ligado por padrão) e aparecem em `automacli base status`. Detalhes em [Perfil → baseRepo](perfil.md#baserepo).

## Serviços compartilhados sempre no ar

Com `shared.autostart: true` no perfil (padrão) e `shared.host: base`, o monitor mantém a stack compartilhada de cada repo base no ar:

* **No boot**: o serviço systemd inicia o monitor, que espera o Docker responder e então sobe os compartilhados que não voltaram sozinhos. Um `automacli shared down` anterior deixa de valer, como o `unless-stopped` do Docker.
* **A cada minuto**: sobe o que estiver parado (OOM, `make stop` no repo base, Docker reiniciado), a não ser que tenha sido parado de propósito com `automacli shared down`, que grava `.automacli-shared-stopped` no repo base. `automacli shared up` apaga o marcador.
* **Filas por slot**: as filas `*-slotN` vivem na memória do ElasticMQ e somem quando o container reinicia, e a task passa a receber `QueueDoesNotExist`. O monitor compara as filas esperadas de cada task com as que existem e recria as que faltam.

Para desligar num repositório, `shared.autostart: false` no perfil; vale assim que o arquivo é salvo. As ações aparecem no log com o prefixo `[shared owner/repo]`:

```sh
journalctl --user -u automacli-monitor -f | grep '\[shared'
```

## Notificações

Com o monitor em execução, cada serviço morto por falta de memória gera uma notificação de desktop (`notify-send`) em até 30 segundos (no daemon Rust, na hora em que o contador de OOM do cgroup muda), com o nome do serviço, o slot e o motivo. A mesma linha vai para o log do serviço:

```sh
journalctl --user -u automacli-monitor -f | grep '\[oom\]'     # motor Node; no daemon, o evento `oom` de /api/events
```

Só são notificadas as mortes que acontecem depois de o monitor iniciar. Para desligar, inicie com `--no-notify` ou defina `"notifications": false` no `config.json`, o que vale também para o serviço systemd, sem reiniciar (no daemon Rust, só na partida).

## MCP

No daemon Rust o MCP vive em `POST/GET /mcp` (HTTP, um para todas as sessões); `automacli monitor --mcp-only` (Node, legado) fala MCP por stdio, um processo por sessão. Os dois dão a um agente de IA o contexto do que o automacli gerencia:
tasks com ciclo de vida (pode apagar?), mudanças em relação ao repo base, disco real × aparente, serviços
compartilhados e um diagnóstico com correções. Ferramentas, estados e exemplos em [MCP para agentes de IA](mcp.md).

## Motor: daemon Rust (padrão) e servidor Node (legado)

O monitor tem dois motores com a **mesma API HTTP** (mesmas rotas, mesmos campos, mesmo painel em `/ui/`, mesmo MCP em
`/mcp` no daemon) e a mesma porta, `7777`. Só um roda por vez.

| | `automacli-monitord` (Rust, padrão) | `automacli monitor --http-only` (Node, legado) |
|---|---|---|
| Unit systemd | `automacli-monitord.service` | `automacli-monitor.service` |
| Memória parado | ~10 MB, `MemoryMax=96M` | dezenas de MB, `MemoryMax=768M` |
| Coleta | por evento (inotify, eventos do Docker, cgroup); nenhuma rota dispara coleta | varredura a cada 30 s |
| MCP | dentro do daemon (`/mcp`), um para todas as sessões | um processo `monitor --mcp-only` por sessão |

### Trocar para o daemon Rust

```sh
automacli monitor setup --engine rust --dry-run   # só mostra as units e os comandos
automacli monitor setup --engine rust             # troca (é o padrão quando o binário existe na instalação)
```

O comando, nesta ordem, e de forma idempotente (rodar de novo só atualiza os caminhos e reinicia):

1. grava `~/.config/systemd/user/automacli-monitord.service`, com os mesmos limites de CPU, IO e memória do
   exemplo `system/automacli-monitord.service` (`Nice=10`, `CPUWeight=idle`, `IOSchedulingClass=idle`,
   `MemoryHigh=48M`, `MemoryMax=96M`, `TasksMax=32`) e `ExecStart` com o caminho absoluto do binário da instalação,
   `--port 7777 --bind 0.0.0.0 --cli <launcher do automacli> --web-root <dist/web da instalação>`;
2. para e desabilita `automacli-monitor.service` (a unit Node fica no disco, para o rollback);
3. habilita e (re)inicia `automacli-monitord`, e espera `GET /api/health`;
4. roda `automacli mcp setup claude-code --port 7777`, que registra o MCP HTTP do daemon no Claude Code (reinicie a
   sessão do Claude Code depois);
5. liga o *linger* do usuário, para o serviço rodar sem sessão aberta.

Os pacotes (`.deb`, `.rpm`, AUR) trazem também `/usr/lib/systemd/user/automacli-monitord.service`, **sem habilitar**:
o `monitor setup` é que liga. Para trocar a porta use `--port`; para um binário de outro lugar, `--monitord-bin`.

### Voltar para o Node (rollback)

```sh
automacli monitor setup --engine node
```

Para e desabilita o daemon Rust, regrava `automacli-monitor.service` com os limites de sempre (`MemoryMax=768M`...),
sobe o servidor Node e registra o MCP com `--legacy` (`monitor --mcp-only`). Os dados não mudam de lugar: os dois
motores só leem o mesmo `config.json`, os mesmos perfis e as mesmas tasks.

`automacli monitor setup --status` mostra qual unit está ativa e habilitada e quem responde na porta;
`automacli monitor setup --remove` remove as duas units.

### O que muda com o daemon Rust

As rotas e o formato do JSON são iguais; `automacli-monitord diff --old <url do Node> --new <url do daemon>`
compara os dois campo a campo. As diferenças de semântica conhecidas:

**Git e GitHub**

* Sem `git fetch`: `pushedToRemote` vem de um `git ls-remote` por repositório a cada 5 minutos; `behindRemoteCount`
  usa a referência de tracking local (`remoteAheadUnfetched` avisa quando o remoto andou).
* `uncommittedFiles` atualiza quando o índice muda e a cada 5 ou 30 minutos (o Node refaz a cada 60 s).
* O GitHub é consultado por GraphQL, uma consulta por repositório; frescor de 3 min (PR aberto), 60 min (fechado) e
  10 min (sem PR), e logo depois de o `HEAD` mudar.
* `docker compose ps` sem `-a`, como no Node: containers `exited` não aparecem (`--include-exited` muda isso).

**Disco, memória e URLs**

* `sizeBytes` são os extents alocados do btrfs (coluna Total do `btrfs filesystem du`), não `du -sb`; o painel usa
  `storage`.
* Mortes por falta de memória: lidas do contador `oom_kill` do cgroup. As do `systemd-oomd` depois da partida só
  entram no histórico na partida seguinte (que lê o journal das últimas 24 h), e as por contador não trazem o nome do
  processo. `get_oom_kills` com `since` maior que 24 h só vê o que o daemon reteve.
* As `urls` vêm dos YAML do compose, sem `docker compose config` (não resolve `extends` nem `include`).
* `summary` é coalescido em 10 s e a recuperação de um container só é avisada 2 minutos depois de ele estabilizar.

**Painel, aparelhos e ações**

* O login por senha e o cookie do painel (`automacli ui password`, `ui share`: `/api/panel/login`, `/view`,
  `/logout`) **não foram portados**; o acesso por aparelho pareado com token funciona.
* O SSE de um aparelho desativado fecha no próximo *heartbeat* (no Node, na hora).
* Uma falha do CLI ao remover uma task volta como `409` com `ok: false` (no Node, `500`).
* As ações pesadas (`clone`, `base update`, lixeira, remover, sync) rodam o launcher do automacli (`--cli`) num scope
  próprio, como no Node.

**Notificações, repos base e compartilhados**

* A notificação de desktop (`notify-send`) das mortes por falta de memória, o agendador de `baseRepo.autoUpdate`, o
  autostart dos compartilhados e os alertas ficam ligados por padrão, como no Node. `--no-notify`,
  `--no-base-update` e `--no-shared-autostart` os desligam.
* O `notifications` do `config.json` é lido na partida; mudar o arquivo pede `systemctl --user restart
  automacli-monitord` (o Node recarrega sozinho).
* `resources`: as dependências declaradas leem o compose inteiro. O Node tinha um defeito que escondia serviços de
  composes com muitos aliases YAML (veja [Recursos da stack](#recursos-da-stack)), já corrigido.

**MCP**

* As chaves JSON das respostas saem em ordem alfabética (igualdade semântica).
* `update_base_repo` devolve `pid: null` (roda desacoplado, com o mesmo log do Node).
* Os formatos HTTP do Cursor, do Gemini CLI e do VS Code ainda não foram validados nos clientes reais.

### Logs e reinício

```sh
journalctl --user -u automacli-monitord -f
systemctl --user restart automacli-monitord     # depois de atualizar o automacli
```

`automacli update` e o `install.sh` ligam `~/.local/bin/automacli-monitord` ao binário novo e avisam quando a unit está
ativa e precisa reiniciar (reiniciar o monitor é seguro: ele só observa).

## Serviço systemd (motor Node)

Só vale com `--engine node`. `automacli monitor setup --engine node` cria `~/.config/systemd/user/automacli-monitor.service` (com os limites de [O custo do monitor](#o-custo-do-monitor)), habilita o serviço e liga o *linger* do usuário, para ele rodar sem sessão aberta.

```sh
journalctl --user -u automacli-monitor -f
systemctl --user restart automacli-monitor     # depois de atualizar o automacli
```
