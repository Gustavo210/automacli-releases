---
url: https://gustavo210.github.io/automacli-releases/agentes.md
---

# Agentes (daemon `automacli-agent`)

O `automacli-agent` é um daemon local, escrito em Rust, que mantém sessões interativas do Claude Code vivas em PTYs, uma por task. Funciona como um "mini tmux" feito sob medida: o agente continua rodando mesmo sem nenhum terminal aberto, e qualquer cliente (a CLI `attach`, a TUI, e depois o app GTK4 e o monitor) conecta, vê a tela atual e interage.

Tudo é local: a comunicação é um socket Unix, sem rede.

::: warning Estado do MVP
O MVP tem o daemon, o protocolo, a biblioteca cliente, a CLI com `attach`, a TUI, o app GTK4 e a integração com o monitor (API HTTP e MCP).
:::

## Instalar

Cada release do automacli traz os binários dos agentes, compilados com Rust 1.79:

| Binário | O que é | x64 | arm64 |
|---|---|---|---|
| `automacli-agent` | Daemon e CLI | sim | sim |
| `automacli-tui` | Terminal (TUI) | sim | sim |
| `automacli-gtk` | Painel nativo GTK4 | sim | **não** |

O `automacli-gtk` liga dinamicamente em `libgtk-4` (4.10 ou mais nova: Ubuntu 24.04, Debian 13, Fedora 38 e posteriores) e
não é cross-compilado, por isso o arm64 não o traz. O Rust é compilado por cross-compilação no CI.

### Pelo instalador (tarball)

O `install.sh` (e o `automacli update`) põe os três binários em `~/.local/share/automacli/bin/` e cria links em
`~/.local/bin/` para os que existem no tarball. Se já houver um **arquivo comum** com esse nome em `~/.local/bin`
(binário copiado à mão), ele é trocado pelo link de forma atômica (link temporário + rename); nada além dele é apagado.
Um link para outro lugar (por exemplo `~/.cargo/bin`) é deixado como está e o instalador avisa.

```sh
curl -fsSL https://github.com/Gustavo210/automacli-releases/releases/latest/download/install.sh | bash
```

Quem já tinha uma versão sem os binários no tarball deve rodar o instalador uma vez: o `automacli update` das versões
anteriores não cria os links.

### Pelo pacote (`.deb`, `.rpm`, AUR)

Os pacotes instalam os binários em `/usr/bin` (links para `/opt/automacli/bin`) e a unit do daemon em
`/usr/lib/systemd/user/automacli-agentd.service`, com `ExecStart=/usr/bin/automacli-agent daemon`. Nada é habilitado na
instalação. O GTK4 é só **recomendado** (`Recommends: libgtk-4-1` no deb, `gtk4` no rpm, `optdepends` no AUR), para não
puxar o GTK num servidor; sem ele, `automacli-gtk` não abre, o resto funciona.

### Pelo código-fonte

O workspace Cargo fica na raiz do repositório (`crates/`), com `rustc 1.79` ou mais novo:

```sh
cargo install --path crates/agent-cli --locked   # instala ~/.cargo/bin/automacli-agent
cargo install --path crates/agent-tui --locked   # instala ~/.cargo/bin/automacli-tui
```

## Subir o daemon

Manualmente, em primeiro plano:

```sh
automacli-agent daemon
# opções: --socket <caminho>  --state-dir <diretório>
```

Como serviço de usuário, o jeito mais simples é o comando do automacli:

```sh
automacli agent setup              # grava a unit, recarrega o systemd e faz enable --now
automacli agent setup --no-start   # só grava a unit
```

Ele grava `~/.config/systemd/user/automacli-agentd.service` com o `ExecStart` apontando para o `automacli-agent` desta
instalação (o link em `~/.local/bin` ou o de `/usr/bin`). É idempotente. Se a unit já existia com outro `ExecStart`, ela é
atualizada e o daemon só é reiniciado quando não há nenhuma sessão viva; se houver (ou se não for possível consultar),
o comando só avisa. A unit gravada por ele, em `~/.config`, tem precedência sobre a do pacote.

Manualmente (a unit de exemplo fica em `system/automacli-agentd.service` e usa `%h/.cargo/bin/automacli-agent`, o caminho
do `cargo install`; ajuste o `ExecStart` se o binário estiver em outro lugar):

```sh
mkdir -p ~/.config/systemd/user
cp system/automacli-agentd.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now automacli-agentd.service
```

### Atualizar o daemon

`automacli update` e o `install.sh` trocam os binários em disco, mas o daemon em execução continua com o processo
antigo: ele só usa a versão nova depois de `systemctl --user restart automacli-agentd`. **Reiniciar encerra as sessões
dos agentes**, então o `update` nunca faz isso sozinho; ele só mostra a dica quando a unit está ativa. Confira antes com
`automacli-agent list`. Trocar o binário com o daemon rodando é seguro: o daemon aponta os hooks das novas sessões para o
caminho atual do binário, mesmo depois de a instalação antiga ter sido substituída.

O socket fica em `$XDG_RUNTIME_DIR/automacli/agentd.sock` (fallback `/tmp/automacli-$UID/agentd.sock`), com permissão `0600` em um diretório `0700`. Se já existe um daemon respondendo nesse socket, o novo se recusa a subir; um socket morto (sobra de um crash) é removido.

## Comandos

| Comando | O que faz |
|---|---|
| `automacli-agent daemon` | Roda o servidor em primeiro plano |
| `automacli-agent list [--json]` | Lista as sessões (id, status, clientes, nome, branch) |
| `automacli-agent start <task_dir> [--prompt "..."] [--name nome]` | Inicia o Claude Code na task e imprime o id da sessão |
| `automacli-agent attach <id> [--detach-key ctrl+a]` | Conecta o terminal à sessão |
| `automacli-agent stop <id>` | SIGTERM; se o processo não sair em 5 s, SIGKILL |
| `automacli-agent kill <id>` | SIGKILL imediato |
| `automacli-agent forget <id>` | Remove do estado uma sessão já encerrada (`exited` ou `lost`) |
| `automacli-agent events` | Imprime, em JSON por linha, os eventos de todas as sessões: a `SessionInfo` a cada mudança e `{"removed":"<id>"}` quando uma sessão é esquecida |
| `automacli-agent hook <Evento>` | Uso interno: chamado pelos hooks do Claude Code (veja abaixo) |

Todos aceitam `--socket <caminho>` para falar com outro daemon.

### Attach e tecla de detach

`attach` coloca o terminal em modo raw, ajusta o PTY ao tamanho do terminal, redesenha a tela atual da sessão e repassa teclado e saída. Mudanças de tamanho da janela (SIGWINCH) são repassadas ao PTY. A tecla de detach padrão é `Ctrl+]` (byte `0x1d`): ela desconecta, restaura o terminal e imprime `desconectado de <nome>`. O agente continua rodando. O terminal é restaurado em qualquer saída (detach, fim da sessão, erro, pânico): saem do modo raw e são desligados mouse, colagem entre colchetes, foco, protocolo de teclado do kitty e tela alternativa, e o cursor volta a aparecer. A entrada é lida com `poll(2)`, sem thread presa depois que a sessão acaba. A mesma implementação (`agent_cli::attach::attach`) é usada pela TUI.

Vários clientes podem conectar na mesma sessão: todos recebem a saída e a entrada de qualquer um é aceita. Quem redimensionou por último define o tamanho do PTY.

## Status das sessões

| Status | Significado |
|---|---|
| `starting` | Processo sendo criado |
| `running` | Agente trabalhando |
| `waiting_input` | O Claude pediu permissão ou atenção (hook `Notification`) |
| `idle` | O Claude terminou o turno (hook `Stop`) |
| `exited` | O processo terminou; `exit_code` traz o código |
| `lost` | O daemon anterior morreu junto com o PTY; só a última tela resta |

Para o Claude Code, o daemon grava um `settings.json` por sessão com hooks `UserPromptSubmit` e `SessionStart` (running), `Notification` (waiting_input) e `Stop` (idle). Cada hook roda `<caminho absoluto de automacli-agent> hook <Evento>`, que lê o JSON do hook no stdin e avisa o daemon usando `AUTOMACLI_AGENT_ID` e `AUTOMACLI_AGENT_SOCK` do ambiente. O `hook` nunca falha e não imprime nada: se o daemon sumiu, o agente não é afetado.

## O que o daemon recusa

O `start` é recusado, com um código estável de erro, quando:

| Código | Motivo |
|---|---|
| `task_not_found` | O diretório não existe ou não é um repositório git |
| `base_repo_forbidden` | O diretório se chama `task-base-*`: o repo base nunca recebe agente |
| `main_branch_forbidden` | A branch atual é `main` ou `master` |
| `limit_reached` | Já há `max_sessions` sessões vivas (padrão 4) |
| `low_memory` | `MemAvailable` está abaixo de `min_available_mib` (padrão 4096) |
| `agent_not_found` | Agente desconhecido ou binário `claude` não encontrado |

## Configuração

Opcional, em `~/.config/automacli/agents.json` (ausente = padrões; JSON inválido é erro, para que um typo não desligue um limite):

```json
{
  "max_sessions": 4,
  "min_available_mib": 4096,
  "detach_key": "ctrl+]",
  "claude_bin": "/home/voce/.local/bin/claude",
  "deny": ["Bash(rm -rf*)"]
}
```

| Campo | Padrão | Descrição |
|---|---|---|
| `max_sessions` | `4` | Máximo de sessões vivas |
| `min_available_mib` | `4096` | Memória disponível mínima para iniciar uma sessão |
| `detach_key` | `ctrl+]` | Tecla de detach do `attach` (`ctrl+<letra>`, `ctrl+]`, `ctrl+\`...) |
| `claude_bin` | `claude` no `PATH` | Caminho do binário do Claude Code |
| `deny` | `[]` | Regras extras em `permissions.deny` de cada sessão |

### Variável `AUTOMACLI_AGENT_CMD`

Troca o comando do agente por `sh -c "<valor>"`. Existe para testes e desenvolvimento (por exemplo, um shell falso no lugar do Claude); não use no dia a dia. Nesse modo o `settings.json` ainda é gerado, mas o comando não o recebe.

## Permissões negadas por padrão

Cada sessão do Claude Code sobe com `permissions.deny` para:

```
Bash(git push*main*)    Bash(git push*master*)    Bash(git push --force*)
Bash(git merge*main*)   Bash(kubectl*production*) Bash(kubectl config use-context*)
Bash(argocd*)
```

::: danger É um cinto de segurança, não uma garantia
As regras são casamento de padrões sobre o texto do comando e valem no melhor esforço: um comando reescrito, um script ou outra ferramenta pode contorná-las. Elas reduzem o risco de erro do agente; não substituem permissões mínimas nas credenciais nem a proteção de branch no GitHub.
:::

## Onde fica o estado

`$XDG_STATE_HOME/automacli/agents/` (fallback `~/.local/state/automacli/agents/`):

| Arquivo | Conteúdo |
|---|---|
| `sessions.json` | Lista das sessões, gravada de forma atômica (arquivo temporário + rename) |
| `<id>/screen.ansi` | Última tela formatada, salva a cada 2 s quando muda e na saída |
| `<id>/output.log` | Histórico bruto da saída, com teto de 2 MiB (gira para `output.log.1`) |
| `<id>/settings.json` | `settings.json` do Claude Code gerado para a sessão |

Ao subir, sessões que estavam vivas viram `lost` (o PTY morreu junto com o daemon anterior). Continuam listadas, e o `attach` mostra a última tela, até um `forget`.

## Parar o daemon

Ao receber SIGTERM (ou `systemctl --user stop`), o daemon encerra as sessões: SIGTERM nos agentes e, se não saírem em poucos segundos, SIGKILL. As telas são gravadas e as sessões ficam `exited` (ou `lost`, se nem o SIGKILL as encerrar). **Parar o daemon, portanto, não preserva os agentes.** Isso é uma decisão do MVP: um agente sem daemon não teria como ser observado nem controlado.

## TUI (`automacli-tui`)

Terminal para quem prefere teclado: lista as sessões do daemon ao vivo, mostra detalhes da selecionada, anexa ao agente, inicia, para e mata sem sair do terminal. Leve (cerca de 4 MB de memória e 0% de CPU parada) e sem tarefas em loop: só redesenha quando chega um evento do daemon, uma tecla ou o relógio (1 vez por segundo, para a idade das sessões).

```sh
automacli-tui                       # usa o socket padrão e o monitor em http://127.0.0.1:7777
automacli-tui --socket /tmp/x.sock  # outro daemon
# opções: --detach-key ctrl+a  --monitor-url http://host:porta
```

### Tela

* Cabeçalho: contadores (rodando, esperando você, ociosos, encerrados) e o estado do daemon e do monitor.
* Lista: status (ícone e cor; `▲ esperando` em amarelo e negrito), nome, branch, idade da última atualização e clientes anexados.
* Detalhes da selecionada: diretório, branch, ciclo de vida e PR (do monitor), mais `git diff --stat` e `git log --oneline` da branch contra `origin/main` (ou `main`, e `master`). O git roda sob demanda, em outra thread, com cache de 10 s.
* Barra de mensagem com o código e o texto de qualquer erro do daemon (`limit_reached`, `low_memory`, `base_repo_forbidden`...). Erros nunca derrubam a TUI.

### Teclas

| Tecla | Ação |
|---|---|
| `j`/`k`, `↑`/`↓` | Move a seleção |
| `g` / `G` | Primeira / última |
| `Ctrl+d` / `Ctrl+u` | Meia página para baixo / cima |
| `/` | Filtra por nome ou branch (busca por subsequência, sem diferenciar maiúsculas); `Enter` mantém, `Esc` limpa |
| `Esc` | Na lista: limpa o filtro; sem filtro, limpa as marcas |
| `Enter` ou `a` | Anexa ao terminal do agente |
| `Ctrl+]` (ou `detach_key`) | Dentro do agente: desanexa e volta à lista |
| `n` | Novo agente: escolhe a task e, opcionalmente, escreve um prompt |
| `Space` | Marca/desmarca a sessão (lote para `s`, `K`, `x`); no seletor de tasks, marca a task |
| `N` | Com tasks marcadas: vai direto ao prompt e inicia o mesmo prompt em cada uma (fan-out) |
| `s` | Parar (SIGTERM), pede `y/n` |
| `K` | Matar (SIGKILL), pede `y/n` |
| `x` | Esquecer sessões encerradas |
| `r` | Recarregar tudo (reconecta ao daemon, relê sessões e tasks) |
| `w` | Pula para a próxima sessão esperando você (dá a volta) |
| `?` | Ajuda completa |
| `q`, `Ctrl+c` | Sai |

No seletor de **novo agente**: digitar filtra, `↑`/`↓` (ou `Ctrl+n`/`Ctrl+p`) movem, `Space`/`Tab` marcam várias tasks, `Ctrl+a` marca ou desmarca todas as visíveis e `Enter` segue para o prompt. No prompt, `Enter` ou `Ctrl+s` confirma; `Alt+Enter` ou `Ctrl+j` quebra a linha; `Esc` cancela. Sem tasks marcadas, o agente vai para a task destacada. O seletor nunca oferece o repo base (`task-base-*`) nem tasks na `main`/`master`.

No **fan-out**, cada task marcada recebe uma chamada `start` própria. Se alguma for recusada, abre um resultado com cada task, o código do erro e o motivo; as recusadas continuam marcadas para você tentar de novo.

O **anexar** acontece no próprio processo: a TUI sai da tela alternativa, entrega o terminal ao agente (mesmo fluxo do `automacli-agent attach`) e, ao detach, volta com a seleção, o filtro e as marcas como estavam.

### Offline primeiro

* **Daemon parado:** a TUI abre mesmo assim, mostra um aviso vermelho com o motivo e tenta reconectar sozinha com espera crescente (1, 2, 4, 8 e 10 s). `r` tenta na hora. A lista mostra o último estado conhecido.
* **Monitor parado:** a TUI continua só com o daemon. A lista de tasks do "novo agente" vem de uma varredura do diretório de tasks (`AUTOMACLI_TASKS_DIR`, senão o `clonePath` do `~/.config/automacli/config.json`, senão `~/tasks`), filtrando `task-base-*`. Com o monitor, o seletor também mostra o ciclo de vida e o PR.
* O monitor é consultado a cada 30 s (`GET /api/branches`) e quando você aperta `r`. Para outro endereço: `--monitor-url`, `AUTOMACLI_MONITOR_URL` ou `monitor_url` no `agents.json`.

## Protocolo (para clientes)

Respostas do daemon em streams de `subscribe`: `sessions` (estado inicial), `event{session}` a cada mudança e `removed{id}` quando uma sessão é esquecida com `forget`. Ao parar, o daemon fecha os streams de `subscribe` e `attach` abertos: os clientes veem EOF.

Cada mensagem é um frame: `u32` big-endian com o tamanho (tipo + carga), um byte de tipo e a carga. Tipo `0` é JSON de controle; tipo `1` são bytes crus de terminal. O limite de um frame é 4 MiB. A versão do protocolo (`protocol_version`) continua 1: nada foi publicado ainda. A biblioteca `agent-client` (`crates/agent-client`) encapsula tudo isso: `list`, `start`, `stop`, `kill`, `forget`, `subscribe` e `attach`. Os tipos ficam em `crates/agent-proto`.

Detalhes da biblioteca:

* `Client::connect` desiste do handshake `Hello` após 5 s (`connect_with_timeout` aceita outro prazo); depois disso as chamadas bloqueiam, a não ser que se use `set_timeout`.
* `Subscription` itera `Result<SubscriptionEvent>`, onde `SubscriptionEvent` é `Session(SessionInfo)` ou `Removed(String)`. `subscription.closer()` devolve um handle (`SubscriptionCloser::close`) que fecha o stream de outra thread: o iterador acorda e termina. O fim do stream (daemon parou ou handle fechado) é `None`, não erro.
* `AttachWriter::close` fecha a conexão e acorda um `AttachReader` bloqueado.
* `agent_cli::attach::attach(socket, id, AttachOptions{detach_key, clear_screen})` é o attach completo para quem embute a lógica (como a TUI).

## App nativo (GTK4)

O `automacli-gtk` (`crates/agent-gtk`) é um painel nativo em GTK4 puro para as sessões do daemon: lista ao vivo (sem polling), detalhes da sessão, notificações e as ações de parar, matar, esquecer e iniciar agentes. Não há terminal embutido: o botão "Abrir terminal" abre um emulador externo rodando `automacli-agent attach <id>`.

O binário vem no release x64 (veja [Instalar](#instalar)). Para compilar do código-fonte, precisa dos headers do GTK 4, por exemplo `libgtk-4-dev` no Debian/Ubuntu; o Arch já traz no pacote `gtk4`:

```sh
cargo install --path crates/agent-gtk --locked   # instala ~/.cargo/bin/automacli-gtk
automacli-gtk [--socket <caminho>]               # ou AUTOMACLI_AGENT_SOCK
```

O app é de instância única: abrir de novo apenas traz a janela existente. Fechar a janela só a esconde (as sessões vivem no daemon e o processo segue entregando notificações); `Ctrl+Q` encerra o app. O arquivo `system/io.github.gustavo210.automacli.Agents.desktop` é um atalho de menu opcional; nada o instala automaticamente.

| Atalho | Ação |
|---|---|
| `Enter` / `Ctrl+T` | Abrir terminal na sessão selecionada |
| `Ctrl+N` | Novo agente: escolha uma ou mais tasks e um prompt opcional |
| `Ctrl+S` | Parar a sessão (pede confirmação) |
| `Ctrl+K` | Matar a sessão (pede confirmação) |
| `Delete` | Esquecer uma sessão encerrada |
| `Ctrl+W` | Ir para a próxima sessão esperando você |
| `Ctrl+F` | Buscar por nome ou branch |
| `F5` | Atualizar (ou reconectar ao daemon) |
| `Ctrl+?` / `F1` | Janela de atalhos |
| `Ctrl+Q` | Sair |

**Fan-out.** No diálogo de novo agente, marque várias tasks: o mesmo prompt vai para todas. O daemon decide caso a caso; as recusadas (repositório base, branch principal, limite de sessões, pouca memória) aparecem numa janela com o motivo. As tasks vêm do monitor (`http://localhost:7777`, ou `AUTOMACLI_MONITOR_PORT`); com o monitor offline, o app varre o `clonePath` do `~/.config/automacli/config.json` (padrão `~/tasks`). `task-base-*` e a branch `main` nunca aparecem.

**Detalhes.** Para a sessão selecionada o painel mostra task, branch, ciclo de vida e PR (se o monitor responder), além de `git diff --stat` e `git log --oneline` contra `origin/main` (ou `main`), calculados fora da thread da interface e guardados em cache por 15 s.

**Terminal.** Por padrão o app tenta `alacritty -e` e, se não existir, `konsole -e`. Para usar outro, defina `terminal` (lista de argv) em `~/.config/automacli/agents.json`; o app lê só essa chave e o daemon ignora-a:

```json
{ "terminal": ["foot", "--"] }
```

O app acrescenta `automacli-agent attach <id>` (e `--socket` quando o socket não é o padrão). O `automacli-agent` é procurado ao lado do `automacli-gtk` e, depois, no `PATH`.

**Notificações.** O app envia uma notificação do desktop (`gio::Notification`, serviço `org.freedesktop.Notifications`) quando uma sessão passa para `waiting_input`, termina um turno (`idle`, depois de trabalhar) ou encerra (`exited`). Cada mudança de status notifica uma vez só; a lista inicial não notifica. Clicar na notificação ativa o app e seleciona a sessão (`app.select-session`).

**Daemon offline.** Um aviso no topo explica o erro e o app reconecta sozinho com espera crescente (1, 2, 4, 8 e depois 10 s); "Tentar agora" ou `F5` pula a espera. Erros do daemon aparecem como aviso temporário, nunca derrubam o app.

**Renderização.** O app usa o renderizador por software do GTK (`GSK_RENDERER=cairo`) por padrão: some o contexto de GPU e o consumo cai de ~180 MB para ~57 MB. Defina `GSK_RENDERER` para escolher outro.

Limitações: sem terminal embutido (o GTK4 puro não tem widget de terminal e o projeto não depende de `vte4`); a idade das sessões é atualizada a cada 30 s.

## Monitor, API e MCP

O monitor conversa com o daemon pelo mesmo socket (`AUTOMACLI_AGENT_SOCK` muda o caminho): segura uma inscrição (`subscribe`) que reconecta sozinha, com espera crescente (0,5 s até 30 s), e mantém as sessões em memória. Cada sessão é associada à task pelo `task_dir` (comparado por `realpath`).

### Offline primeiro

O monitor não depende do daemon. Com o `automacli-agent` parado:

* todas as rotas de leitura respondem como antes; cada task traz `agents: []` e a resposta traz `agentd: "down"`;
* as rotas e ferramentas que escrevem (iniciar, parar, matar, esquecer) respondem `503` com `{"error": {"code": "agentd_down", ...}}`;
* `remove_task` funciona como sempre (sem daemon, não há sessão a proteger).

Quando o daemon volta, o monitor reconstrói o estado pelo snapshot da inscrição, sem reiniciar.

### Rotas HTTP

| Método | Rota | O que faz |
|---|---|---|
| `GET` | `/api/branches`, `/api/branches/:dirName` | Ganham `agents` em cada task (`id`, `name`, `status`, `updatedAt` ISO, `attachedClients`, `exitCode`) e `agentd` na raiz. Os campos antigos não mudam. Sessão viva aparece em `lifecycle.blockers` (e `canDelete` vira `false`). |
| `GET` | `/api/agents` | `{data: {agentd, sessions}}`; cada sessão traz também `agent`, `branch`, `taskDir`, `dirName`, `pid`, `createdAt`. |
| `GET` | `/api/agents/stream` | SSE: `snapshot` ao conectar, depois `session` (uma sessão que mudou), `removed` (`{id}` de uma sessão esquecida com `forget`, por qualquer cliente) e `state` (`{agentd}` quando o daemon cai ou volta). |
| `POST` | `/api/agents` | Corpo `{dirName | taskDir, prompt?, name?}`. `201` com a sessão. Só aceita diretórios que o monitor conhece como task. |
| `POST` | `/api/agents/:id/stop` | Pede ao agente para encerrar. |
| `POST` | `/api/agents/:id/kill` | Mata o processo. |
| `DELETE` | `/api/agents/:id` | Esquece a sessão (só `exited`/`lost`). |

Os erros vêm como `{"error": {"code", "message"}}`:

| Status | Códigos |
|---|---|
| `422` | `bad_request`, `task_not_found`, `base_repo_forbidden`, `main_branch_forbidden`, `agent_not_found`, `spawn_failed` |
| `409` | `limit_reached`, `low_memory`, `session_not_running`, `session_running` |
| `404` | `session_not_found` |
| `503` | `agentd_down`, `agentd_timeout`, `agentd_protocol`, `protocol_mismatch` |

A autenticação é a de sempre: da própria máquina, livre; de fora, token, e as rotas que escrevem exigem aparelho com escopo de controle. `GET /api/agents` e o stream só pedem token.

`POST /api/tasks/:dirName/remove` recusa (`409`) se a task tem sessão viva (`starting`, `running`, `waiting_input`, `idle`). Sessões `exited` e `lost` não bloqueiam.

### Ferramentas MCP

| Ferramenta | Parâmetros | O que faz |
|---|---|---|
| `list_agents` | `task?` | Sessões e `agentd`. Com o daemon parado, `{agentd: "down", agents: []}`. |
| `start_agent` | `dirName`, ou `branch` + `repo`; `prompt?`, `name?` | Inicia um agente numa task que já existe. |
| `stop_agent` | `id`; `force?` | Pede para encerrar; `force` mata. |
| `fan_out_agents` | `repo`, `branches` (1 a 8), `prompt`; `from?` | Para cada branch: cria a task se não existir (como `create_task`) e inicia o agente. Devolve `{started, notStarted, results}`, e cada item é `{branch, dirName, sessionId}`, `{branch, dirName?, error: {code, message}}` ou `{branch, notStarted: true, reason}`. |

O `fan_out_agents` trabalha em ordem e para no primeiro `low_memory`, `limit_reached` ou `agentd_down`: as branches seguintes não são criadas nem iniciadas e voltam como `notStarted`. Com o daemon parado, nenhuma task é criada. Não inicia um segundo agente numa task que já tem um vivo (`already_running`) e recusa `main`/`master`.

`remove_task` (e a rota HTTP equivalente) recusa a task com sessão viva e diz quais são. Com `force=true`, manda `stop` a cada uma e espera até 15 s que saiam; se alguma não sair, nada é apagado (use `stop_agent` com `force` e tente de novo). `get_task` e `list_tasks` trazem `agents`, e as sessões vivas entram em `lifecycle.blockers`.

Agentes nunca rodam no repo base: o monitor recusa antes e o daemon recusa de novo.

## Limitações do MVP

* Sem retomada: se o daemon cai, as sessões viram `lost`; o Claude Code não é reiniciado automaticamente.
* Parar o daemon encerra os agentes (veja acima).
* Entrada de todos os clientes anexados é aceita sem controle de quem "tem a vez".
* Sem autenticação além da permissão do socket (`0600`, mesmo usuário).
* Só o agente `claude` é suportado.
* O histórico completo da saída é um log bruto; a rolagem do `attach` é a do seu terminal, não a do daemon.
* O prompt inicial vai ao `claude` depois de `--`, então um prompt que começa com `-` funciona. Um prompt igual ao nome de um subcomando do Claude Code (por exemplo `doctor`) não foi testado.
* Um cliente que não consome a saída é desconectado com o erro `slow_client`.
