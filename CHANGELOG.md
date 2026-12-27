# CHANGELOG — Padrão de Engenharia Universal

Histórico de cada versão: **o que mudou, por que mudou e de onde veio**. Nenhuma versão é apagada — cada uma fica congelada numa tag do git.

**Como ver qualquer versão antiga ou comparar duas:**

```bash
git show v3.3:CONSTITUICAO-ENGENHARIA-UNIVERSAL.md          # a Constituição exatamente como era na v3.3
git diff v3.3 v3.4 -- CONSTITUICAO-ENGENHARIA-UNIVERSAL.md  # o que mudou entre duas versões
git tag --list                                              # todas as versões publicadas
```

Regra de versionamento (`GOV-VERSION-01`): regra nova só entra depois de aplicada com sucesso em ≥1 sistema real; mudança de regra = minor; remoção ou mudança de significado = major; IDs nunca são renumerados nem reutilizados.

---

## Em preparação — candidatas (não publicadas como regra)

Lições observadas que **ainda não têm evidência de aplicação em sistema real** (`GOV-VERSION-01`). Status da última varredura (2026-10-07, nove sistemas do mesmo ecossistema, somente leitura); as seguintes entraram na v3.5.2 e ainda não foram varridas. `SEC-AUDIT-01` e `TEST-PENTEST-01` saíram deste quadro: viraram regra na v3.6. Em 2026-12-26 entraram `DEP-LICENSE-01`, `DEP-TELEMETRY-01` e `COST-AGENT-01`, e o texto da `DEP-AGENT-01` foi reforçado — origem: leitura de guias de ferramentas de terceiros e verificação de quatro plugins de agente antes de instalar. No mesmo dia, numa segunda leva, entraram `IP-ORIGIN-01`, `DEP-UNOFFICIAL-01`, `TEST-DEVICE-01` e `WEB-FIND-01`, e a `DEP-AGENT-01` ganhou a recusa de binário, cookie e token de sessão — origem: triagem de cerca de sessenta ferramentas e guias de terceiros pelo critério de risco legal, de segurança e de plágio. Numa terceira leva do mesmo dia entraram `UX-TOKENS-01`, `UX-RESPONSIVE-01`, `UX-REAL-01`, `PERF-BUDGET-01` e `IA-PROD-01` — origem: releitura de uma apostila de prompts e guias de construção de sites e de auditoria de segurança, cujos procedimentos o dono declarou ter testado; segundo ele, a apostila foi aplicada por um terceiro em dois sistemas reais (um de bingo e um de delivery), fora deste ecossistema; é relato, sem acesso ao código nem relatório, e não diz qual procedimento cobriu qual candidata — o que destrava cada uma continua sendo a evidência da coluna ao lado. Cada uma entra na versão seguinte à sua primeira aplicação comprovada.

| Candidata | O que exige | Status na varredura | O que destrava |
|---|---|---|---|
| `OBS-INTEGRATION-01` | credencial/integração de terceiro vencida gera alerta ao usuário e ao operador | ausente em 9/9 (só `log.warn`) | implementar alerta num sistema com integração OAuth |
| `OPS-INVENTORY-01` | inventário de serviços externos: conta dona, plano, limites, renovação | parcial em 1/9 (limites sem dono); pendência explícita em 4 | escrever o inventário e mantê-lo no `ESTADO.md` |
| `ENC-DISK-01` | criptografia de disco verificada no host com segredos/PII | ausente em 9/9; verificado DESLIGADO no host de origem | ligar e registrar a verificação |
| `SECRETS-INVENTORY-01` | paridade `.env` real ↔ `.env.example` ↔ leituras no código; órfãs removidas | parcial em 3/9 (validam obrigatórias no boot; um tem 12 órfãs no example) | script de paridade rodando no CI |
| `API-SURFACE-01` | rota sem consumidor removida ou atrás de flag; flag sem leitor proibida | ausente em 9/9 | inventário rotas × consumidores + remoção |
| `TEST-TENANT-01` | tenant/usuário de teste oficial, sinalizado, fora de métricas, cobrança e e-mails | ausente em 9/9 (um tem demo em produção sem marcação) | campo + filtros |
| `SEC-MIGRATE-01` | modo duplo de controle de segurança com data de remoção | parcial em 1/9 (modo duplo registrado em ADR, sem data — e vivo após o prazo natural) | data no ADR + remoção executada |
| `DB-DRIFT-01` | DDL fora de migration registrado em ledger e reconciliado | ausente em 9/9 | `docs/DRIFT.md` + reconciliação |
| `EDGE-PROTECT-01` | anti-bot, rate limit, TLS mínimo e HSTS na borda, registrados como código/runbook | não verificável em 9/9 (só existe no painel) | exportar a configuração da borda para o repositório |
| `DEP-AGENT-01` | skill, plugin, servidor MCP e hook do agente tratados como dependência: lidos antes de instalar, origem oficial, nome conferido, escopo de projeto por padrão, hook global só com ADR; MCP que recebe código ou dado é subprocessador (`LLM-PII-01`). Reforço de 2026-12-26: versão fixada, nunca `@latest`; a leitura lista cada hook e script do pacote e o que ele faz em disco e em rede; hook que o pacote não liga sozinho não é ligado à mão sem ADR; ferramenta que baixa e executa binário, pede cookies do navegador ou usa token de sessão já autenticada é recusada | nova na v3.5.2 — ainda sem varredura; reforço de 2026-12-26 sem varredura | inventário do ferramental do agente no `ESTADO.md` + checagem no `audit.sh` que lista skills, hooks e servidores MCP do projeto e reprova o que não está no inventário |
| `UX-A11Y-01` | acessibilidade mínima verificada por máquina no CI: contraste, área de toque ≥ 44 px, foco visível, `prefers-reduced-motion`, HTML semântico | nova na v3.5.2 — ainda sem varredura | verificação automática de acessibilidade no CI de um front real, com os achados zerados |
| `IA-DOCS-01` | código específico de framework escrito a partir da documentação oficial da versão do lockfile, com a fonte citada — nunca da memória do modelo | nova na v3.5.2 — ainda sem varredura | consulta de documentação ligada no agente de um sistema real + o primeiro caso de API desatualizada registrado em `CORRECOES.md` |
| `TEST-FIRST-01` | correção de bug começa pelo teste que falha reproduzindo o bug; o conserto vem depois | nova na v3.5.2 — ainda sem varredura | três correções seguidas num sistema real com o teste falhando antes do conserto, visível no histórico de commits |
| `DEP-LICENSE-01` | licença e termos de uso lidos antes de adotar dependência, ferramenta ou serviço: copyleft de rede (AGPL) em SaaS e licença de código disponível que proíbe oferta hospedada a terceiros só entram com ADR; plano gratuito conferido quanto a uso comercial e em projeto de cliente; a licença de cada item fica registrada no inventário | nova em 2026-12-26 — ainda sem varredura | inventário de licenças das dependências e serviços de um sistema real no `ESTADO.md` + checagem de licenças no CI que reprova o que não está no inventário |
| `DEP-TELEMETRY-01` | telemetria e estatística de uso de ferramenta de terceiro desligadas por padrão, pela opção ou variável que a própria ferramenta oferece; o que não dá para desligar é registrado como subprocessador (`LLM-PII-01`) | nova em 2026-12-26 — ainda sem varredura | um sistema real com as ferramentas do agente e de build listadas e a opção de desligar de cada uma registrada no repositório |
| `COST-AGENT-01` | agente autônomo que consome API paga tem teto de gasto por agente e por período, com parada automática no teto e aprovação humana para ultrapassá-lo — complementa o orçamento no provedor da `COST-API-01` | nova em 2026-12-26 — ainda sem varredura | um agente autônomo em sistema real com o teto configurado e uma parada por teto registrada |
| `IP-ORIGIN-01` | todo código, texto, imagem, fonte, música e modelo que entra no produto tem origem e direito de uso registrados; proibido clonar página ou software de terceiro, usar marca ou personagem alheio e pôr material de licença não comercial em trabalho pago; saída de IA passa pela mesma conferência | nova em 2026-12-26 — ainda sem varredura | registro de origem dos ativos de um sistema ou site real no repositório, sem item de origem desconhecida |
| `DEP-UNOFFICIAL-01` | integração por API não oficial ou raspagem que fere os termos do serviço nunca usa conta, número ou dado de cliente; uso interno só com ADR que registra o risco de bloqueio e o plano de saída para a API oficial | nova em 2026-12-26 — ainda sem varredura | inventário das integrações de um sistema real marcando oficial ou não oficial, com ADR para cada não oficial |
| `TEST-DEVICE-01` | SE o sistema tem frontend ENTÃO os fluxos críticos são testados em tela de celular antes da entrega, com evidência (captura ou relatório) no checkpoint | nova em 2026-12-26 — ainda sem varredura | um front real com o teste em celular rodando a cada entrega e a evidência guardada |
| `WEB-FIND-01` | SE o site é público ENTÃO sai com título e descrição por página, resposta direta e perguntas frequentes no conteúdo, dados estruturados válidos, sitemap, e robôs de busca e de IA liberados no `robots.txt` e na borda | nova em 2026-12-26 — ainda sem varredura | um site real com os dados estruturados validados por máquina e o `robots.txt` conferido no ar |
| `UX-TOKENS-01` | SE o sistema tem frontend ENTÃO cores, escala de tipografia, espaçamento e raios vivem num arquivo único de tokens do projeto, escrito antes da primeira tela; tela nova usa os tokens, e valor solto no componente é exceção justificada | nova em 2026-12-26 — ainda sem varredura | um front real com o arquivo de tokens no repositório e uma checagem que aponta cor ou tamanho fora dele |
| `UX-RESPONSIVE-01` | SE o sistema tem frontend ENTÃO funciona de 360 a 1920 px de largura sem rolagem horizontal e é inteiramente usável no toque; a verificação é a da `TEST-DEVICE-01` | nova em 2026-12-26 — ainda sem varredura | relatório por máquina de um front real nas larguras extremas, sem estouro horizontal |
| `UX-REAL-01` | depoimento, número, cliente, selo, certificação e resultado só entram na interface com fonte real registrada; seção sem dado é removida, nunca preenchida; texto gerado por IA passa pela mesma conferência | nova em 2026-12-26 — ainda sem varredura | um site real com a fonte de cada prova social e de cada número registrada no repositório |
| `PERF-BUDGET-01` | SE o sistema tem frontend ENTÃO o orçamento de desempenho é numérico e medido por máquina a cada entrega: peso de JavaScript da primeira carga e métricas de web vitals com teto escrito no `ESTADO.md`; fontes servidas pelo próprio site e nenhum script de terceiro em tempo de execução sem ADR — torna verificável a `PERF-FRONT-01` | nova em 2026-12-26 — ainda sem varredura | um front real com o teto no `ESTADO.md` e a medição automática reprovando a entrega que o estoura |
| `IA-PROD-01` | o agente construtor trabalha com credencial de teste ou só de leitura; escrita em banco de produção e publicação em produção passam por pessoa, e ferramenta de agente que dá esse acesso só é ligada a ambiente de teste | nova em 2026-12-26 — ainda sem varredura | inventário das credenciais ao alcance do agente num sistema real, sem nenhuma de escrita em produção |

---

## v3.6 — 2026-10-22 — Varredura de segurança em camadas vira regra, com dinâmica de gatilhos

Mudança de regra (minor): quatro regras novas e uma linha na Definição de Pronto.

**O que mudou**
- **`SEC-SCAN-01` [M]** (Nível 1) — varredura em camadas com cadência fixa: cada camada roda no seu gatilho (commit, PR/fim de fase, mudança sensível, antes do 1º cliente pagante, versão grande, trimestral); o `ESTADO.md` registra a última rodada de cada camada e os achados abertos; achado HIGH/CRITICAL confirmado bloqueia deploy até fechar pelo ciclo teste que falha → menor conserto → `CORRECOES.md` → mesma camada de novo.
- **`SEC-REVIEW-01` [M]** (Nível 1) — revisão de segurança do diff por agente no fim de cada fase e em todo PR no CI, com a ação fixada por hash e só em PR de autor confiável. Instância padrão: revisão de segurança da Anthropic (`/security-review` + `anthropics/claude-code-security-review`).
- **`SEC-AUDIT-01` [M]** (Nível 2, promovida do quadro de candidatas) — auditoria do código inteiro por agentes com verificação adversarial: completa antes do 1º cliente pagante e trimestral, com escopo após mudança sensível e a cada versão grande. Instância padrão: skill `security-audit` da Cloudflare.
- **`TEST-PENTEST-01` [M]** (Nível 2, promovida do quadro de candidatas) — ataque ao sistema rodando por agentes contra instância local ou descartável, nunca produção, a partir de clone sem segredo e com modelo sob contrato de dados. Instância padrão: Strix.
- **Definição de Pronto:** revisão de segurança do diff sem HIGH/CRITICAL aberto; mudança sensível com auditoria de escopo feita ou agendada.
- **Kit §11 reescrito como a dinâmica:** 11.1 quando roda o quê (oito gatilhos, com efeito do achado), 11.2 que falha cada camada pega (e o limite honesto: regra de negócio que só o dono conhece e falha de dia zero escapam), 11.3 como rodar a revisão da Anthropic (job de CI com a ação fixada em `0c6a49f`), a auditoria da Cloudflare (commit `c1c8a8c`) e o Strix (`strix-agent==1.7.0`, modelo com contrato, alvo local) sem riscos, 11.4 o ciclo do achado ao conserto. `ESTADO.md` ganha a seção "Varreduras de segurança"; o checklist do porte sistema ganha o item 21 (SaaS renumerado 22–26).
- **`audit.sh`** ganha as checagens das quatro regras (`GOV-AUDIT-01`): seção de varreduras no `ESTADO.md`; revisão de segurança no CI com a ação fixada por hash (tag móvel reprova); última rodada de `SEC-AUDIT-01` e de `TEST-PENTEST-01` há no máximo 92 dias (sem rodada registrada = aviso, porque a obrigação nasce com o 1º cliente pagante). Provadas nos dois sentidos numa pasta de teste e num sistema real.
- **Handbook:** instâncias padrão na tabela de equivalências, linha nova na matriz de rastreabilidade e a dinâmica explicada no cap. 26.

**Por que**
Pedido do decisor técnico: as três ferramentas avaliadas — a revisão do diff da Anthropic, a auditoria por agentes da Cloudflare e o Strix — passam a ser obrigatórias, cada uma no seu momento, para que cada tipo conhecido de falha tenha uma camada responsável e uma data.

**Exceção a `GOV-VERSION-01` (registrada, não silenciosa)**
A Filosofia §8 exige aplicação comprovada em sistema real antes de a regra entrar. Estas entraram antes, por decisão do decisor técnico em 2026-10-22. Prova exigida até **2026-12-15**, num sistema real do ecossistema: (a) `SEC-AUDIT-01` — rodada completa com os achados fechados pelo ciclo (a primeira rodada, perfil rápido, está em andamento); (b) `TEST-PENTEST-01` — uma rodada contra instância local descartável; (c) `SEC-REVIEW-01` — a ação ligada no CI e rodando em PR. Regra sem prova no prazo volta ao quadro de candidatas (registrado aqui, sem renumerar o ID).

---

## v3.5.3 — 2026-10-22 — Varredura de segurança em camadas

Versão de método (patch): nenhuma regra muda de texto ou significado.

**O que mudou**
- **Kit §11 — varredura de segurança em camadas:** seis camadas com o momento de cada uma — segredos no repositório, dependências, regras estáticas, revisão de segurança do diff, auditoria do código por agentes e ataque ao sistema rodando —, o passo a passo para rodar a auditoria por agentes sem riscos (versão fixada, só no projeto, fora do git, saída fora do repositório, sem tocar no sistema publicado) e o ciclo do achado ao conserto (teste que falha primeiro, menor conserto, `CORRECOES.md`, a mesma camada de novo).
- **Handbook:** cinco linhas novas na tabela de equivalências (segredos, regras estáticas, revisão do diff, auditoria por agentes, invasão simulada) e uma seção no cap. 26 explicando por que nenhuma ferramenta basta sozinha.
- **Candidata nova `SEC-AUDIT-01`** no quadro acima.

**Por que**
O padrão diz o que tem de existir e o `audit.sh` confere se existe; faltava quem perguntasse se funciona. Cada ferramenta de varredura enxerga um tipo de falha que as outras não veem, então elas entram juntas, cada uma no seu momento. A auditoria por agentes foi avaliada lendo todos os arquivos dela antes de usar (só instruções e dois validadores que leem arquivos, sem rede e sem execução) e está sendo aplicada pela primeira vez num sistema real — é essa aplicação que pode promover `SEC-AUDIT-01`.

---

## v3.5.2 — 2026-10-22 — Antes e em volta do código: decidir, entrevistar, cortar escopo, revisar

Versão de método (patch): nenhuma regra muda de texto ou significado. O Kit e o Handbook ganham o como fazer de regras que já existiam, e o quadro acima ganha cinco candidatas.

**O que mudou**
- **Kit §0 — Fase 0, "vale construir?"** — conselho de cinco pareceres independentes (dois a favor, dois contra, um juiz), ficha da ideia em sete critérios e três testes baratos antes de qualquer código. Saída em `docs/adr/000-vale-construir.md`; o parecer é entrada, não decisão.
- **Kit §7B — método de entrevista** — o agente tira as decisões do dono em rodadas: pergunta de uma vez só o que já está desbloqueado, cada pergunta com a resposta recomendada, fato ele descobre sozinho, decisão é do dono. Ligado ao prompt de partida e às perguntas de produto da camada SaaS (`SAAS-ADR-01`).
- **Kit §7C — revisão em duas frentes** — o "auto-review com IA" do perfil Solo ganha forma: dois agentes separados, só com o diff, um conferindo o padrão e outro o critério da fase. Entrou também no ritual de fim do modelo de `AGENTS.md`.
- **Kit §6C — glossário do domínio** (`docs/GLOSSARIO.md`), criado com o primeiro termo definido; o ritual de início manda conferir antes de dar nome a coisa nova.
- **`FASES.md`** ganha o MVP em uma frase e a seção "Fora do escopo", com motivo e gatilho para reavaliar.
- **Retro de uma linha** no fim da sessão: atrito repetível vira pendência `processo:` no `ESTADO.md`.
- **Checklist do site estático** ganha título, descrição, `<h1>` único e imagem de prévia de link em toda página pública (a numeração dos itens seguintes andou uma casa).
- **Correção:** os prompts de partida e de instanciação e o modelo de `AGENTS.md` ainda citavam a v2.0 e a v3.0; agora usam `{{VERSAO_PADRAO}}`, e a contagem de regras do §9 foi para ~165.
- **Handbook cap. 26** explica tudo isso e apresenta as cinco candidatas; cap. 20 e a matriz de rastreabilidade apontam para o Kit.

**Por que**
O padrão cobria bem o que acontece depois que se decide construir, e deixava descobertos três momentos: antes do kit (construir o que não devia existir), a conversa com o dono (pergunta solta deixa suposição silenciosa) e o fim da fase para quem trabalha sozinho (o mesmo agente relendo o próprio diff). O conselho da Fase 0 já era prática real antes de entrar aqui; o resto veio da comparação com métodos abertos de engenharia com agentes, adaptados ao vocabulário do padrão. Ficou tudo no Kit e no Handbook porque a Constituição está a ~25 linhas do teto (`GOV-SIZE-01`) e nada disso é regra nova.

**De onde vieram as candidatas**
Da mesma comparação. `DEP-AGENT-01` é a mais urgente: ao avaliar ferramental de agente apareceram nome de pacote parecido com impostores, ferramenta de teste que manda o código para um modelo de terceiro por padrão e comando de instalação que, no shell errado, cria pasta no lugar errado — e o padrão não dizia nada sobre o que se instala no próprio agente.

---

## v3.5.1 — 2026-10-08 — Os fiscais: regra escrita passa a ser regra verificada

Versão de ferramenta (patch): nenhuma regra muda de texto ou significado; regras que só existiam no papel passam a ser checadas por máquina.

**O que mudou**
- **`audit-runtime.sh` (novo)** — audita o sistema em execução: headers por tipo de resposta, dotfiles e manifestos não servidos, `/health` mínimo, probe de prontidão, source maps e segredos ausentes do build, portas que só podem escutar no loopback, backup recente e ilegível sem a chave, ausência de dump em claro, IP real chegando ao log, worker com sinal de vida, e regressão de abuso com `--abuse`. Configuração por projeto em arquivo `.conf`; variável vazia = checagem pulada, nunca aprovada. Waivers datados (`RT_WAIVERS`). Alerta por monitor do tipo push, que também acusa quando o script não roda.
- **`audit.sh` estendido** — checagens novas: `IA-ENCODING-01` (mojibake e BOM, uma passada só), `NET-BIND-01` estático (portas do compose sem host IP), `SCALE-CAP-01`, presença versionada de `TEST-LOAD-01`/`TEST-ABUSE-01`/`TEST-RUNTIME-01`, e `GOV-ENFORCE-01` (pre-push versionado e ativado, CI rodando a auditoria). Waivers datados em `.audit-waivers`.
- **Bugs do `audit.sh` antigo corrigidos**: migrations em monorepo não eram encontradas (`apps/*/prisma/migrations`); placeholder `sk-xxxx…` acusado como segredo real; checagem de versão do padrão falhava em texto acentuado fora de locale UTF-8 (`[aã]` compara 1 byte); worktree e submódulo eram tratados como "sem git" (o `.git` é arquivo).
- **Kit §10** — templates dos 4 pontos de aplicação (pre-push, job de CI, `.conf` + agendador, seção do `AGENTS.md`) e o roteiro para provar que cada ponto dispara.

**Por que**
`GOV-ENFORCE-01` (v3.3) exige que toda regra `[M]` rode por máquina em 4 pontos — e até aqui os scripts que a cumpririam não existiam (exceção registrada com prazo). Instalados primeiro no sistema de origem da auditoria e provados nos dois sentidos: aprovam o ambiente correto (16 ✅ no sistema rodando, 24 ✅ no código) e reprovam o errado — configuração sabotada (porta exposta, backup em claro, worker parado, waiver vencido) deu 5 ❌; push com arquivo corrompido foi barrado no pre-push pelo motivo certo. A primeira versão da checagem de encoding levava 2min41s por rodar processos por arquivo no Windows — caiu para 5,7 s; pre-push lento vira pre-push pulado.

**Exceção `GOV-AUDIT-01` — situação após a v3.5.1**
- **Com checagem automática (15):** `IA-ENCODING-01`, `NET-BIND-01`, `SCALE-CAP-01`, `TEST-LOAD-01`, `TEST-ABUSE-01`, `TEST-RUNTIME-01`, `GOV-ENFORCE-01`, `SEC-HEADERS-02`, `OBS-HEALTH-02`, `BKP-VERIFY-01`, `BKP-REMEDIATE-01`, `RATE-LIMIT-03`, `OBS-WORKER-02`, e `RATE-LIMIT-02`/`AUTH-PACE-01` pela regressão de abuso (`--abuse`).
- **Ainda manual até 2026-11-06 (22):** `PERF-HOTPATH-01`, `DB-POOL-01`, `DB-CURSOR-01`, `DB-INDEX-02`, `QUEUE-ONE-01`, `QUEUE-HYGIENE-01`, `SEC-WEBHOOK-IN-01`, `SEC-SANITIZE-01`, `SEC-CONTROL-LIVE-01`, `NET-UPSTREAM-01`, `DEP-SERVICE-01`, `HARD-CAP-01`, `OPS-RESTART-01`, `OBS-LOG-02`, `OBS-HEALTH-02` (lado do watchdog), `RES-CACHE-01`, `CODE-ERR-02`, `PIPE-PARITY-01`, `SAAS-IMPERSONATE-02`, `TEST-CHAOS-01`, `IA-HOSTSEC-01`, `ENC-FIELD-01`. A maioria depende de como cada projeto implementa; o caminho provável é cada projeto provar a sua via teste próprio (como a regressão de abuso já faz para os limites).

---

## v3.5 — 2026-10-07 — Candidatas promovidas por evidência: varredura de nove sistemas

**O que mudou**
- Constituição: +2 regras `[M]` — `BKP-REMEDIATE-01` (corrigido um backup ou controle de segurança, o legado inseguro é inventariado e expurgado só após restore confirmado no formato novo) e `TEST-CHAOS-01` (falha de dependência externa testada em instância descartável, com trava anti-produção; cache/banco/worker fora exigem staging).
- Handbook cap. 25 atualizado: as duas lições promovidas, contra-exemplos encontrados na varredura (12 variáveis órfãs; tolerância de token viva após o prazo; demo em produção sem marcação) e a seção "Como as candidatas viram regra".
- Este changelog ganha o quadro **Em preparação** acima, com o status de cada candidata.
- Kit de Partida segue na v3.4 (sem mudança).

**Por que**
Depois da v3.4 ficaram dez lições documentadas sem regra, porque `GOV-VERSION-01` exige aplicação em sistema real. Em vez de esperar, fez-se uma varredura somente leitura em nove sistemas do mesmo ecossistema — construídos por outros agentes — procurando evidência concreta (arquivo e linha, script, tarefa agendada, artefato no disco) de cada candidata. Resultado: duas com prova, sete parciais ou ausentes, uma não verificável de fora. Só as duas entraram.

**Origem de cada regra e ressalvas (registradas por honestidade)**
- `BKP-REMEDIATE-01`: sistema em produção do ecossistema; 18 backups legados em claro (locais e remotos) inventariados no ledger de restauração e apagados só depois do roundtrip de restore; rotação passou a aceitar só o formato cifrado; tarefa agendada rodando, 0 artefatos em claro restantes. No sistema de origem da auditoria, a mesma correção ainda está **pendente** (aguarda decisão de expurgo).
- `TEST-CHAOS-01`: sistema de monitoramento do ecossistema, **ainda em construção** (fase 4 de 8, não deployado): a dependência externa é derrubada pelo lado servidor numa instância descartável; trava recusa alvo de produção; 15 testes, 2 execuções verdes registradas. A regra foi escrita no escopo do que foi provado (dependência externa) — o escopo maior (cache, banco, worker) fica explícito como exigência de staging. O decisor técnico aceitou "sistema real em construção com teste executado" como aplicação válida.

**Exceção registrada (`GOV-AUDIT-01`), ainda vigente:** checagens automáticas das regras novas da v3.3 em diante — prazo 2026-11-06.

---

## v3.4 — 2026-10-07 — Lições operacionais: reinício, carga e defesa

**O que mudou**
- Constituição: +5 regras `[M]` — `SEC-CONTROL-LIVE-01` (todo controle de segurança tem prova de disparo), `NET-UPSTREAM-01` (upstream do proxy verificado em cada família de IP + keepalive), `DEP-SERVICE-01` (serviço gerenciado que dorme é proibido em produção), `HARD-CAP-01` (teto de recursos em host compartilhado; sem ferramenta interativa na produção), `OPS-RESTART-01` (checklist pós-reinício com conexão TCP real).
- Handbook: novo **capítulo 25** — as quinze lições da auditoria que originou a v3.3 e a v3.4, com o que aconteceu, o que ensina e onde cada uma foi parar; dez delas ficam como **candidatas à v3.5**.
- Kit de Partida: template de `ESTADO.md` ganha "Capacidade e hardware" e "Serviços externos".
- Este `CHANGELOG.md` passa a existir.

**Por que**
A segunda camada da mesma auditoria: ao reiniciar a infraestrutura, portas "escutavam" mas fechavam a conexão (três sistemas fora com todos os containers "Up"); sob carga, o proxy alternava para um endereço IPv6 morto (rajadas de 502 aos 100 usuários); um detector de anomalia existia havia meses e nunca tinha disparado (montado antes da autenticação); um banco gerenciado em plano gratuito pausou por inatividade e derrubou um site; e o teto de escala era um notebook de 2 núcleos dividindo RAM com o cliente de IA. Cada regra nova é a forma verificável de impedir a repetição.

**Por que só cinco das quinze lições viraram regra**
`GOV-VERSION-01`: regra só entra depois de aplicada em sistema real. As cinco estavam implementadas e verificadas no sistema de origem; as outras dez estão documentadas no cap. 25 do Handbook e entram quando a correção correspondente estiver no ar e medida.

---

## v3.3 — 2026-10-06 — Regra executável e auditoria do sistema em execução

**O que mudou**
- +30 regras. A central é `GOV-ENFORCE-01`: toda regra `[M]` roda por máquina em 4 pontos — hook de pre-push, CI que bloqueia o merge, verificação diária do ambiente em execução com alerta, e evidência colada pelo agente antes de declarar "pronto". Pular um ponto exige waiver com prazo.
- Testes que passam a ser obrigatórios: `TEST-RUNTIME-01` (auditar o sistema rodando, não só o código), `TEST-LOAD-01` (carga com perfil de uso humano), `TEST-ABUSE-01` (regressão das defesas de abuso), `SCALE-CAP-01` (hardware e teto medido registrados).
- Segurança: `RATE-LIMIT-02/03` (limites em camadas; IP real comprovado no log), `AUTH-PACE-01` (espera progressiva no login, e-mail normalizado), `SEC-WEBHOOK-IN-01`, `SEC-HEADERS-02`, `SEC-SANITIZE-01`, `NET-BIND-01`, `BKP-VERIFY-01`, `SAAS-IMPERSONATE-02`, `ENC-FIELD-01`.
- Desempenho e operação: `PERF-HOTPATH-01`, `DB-POOL-01`, `DB-CURSOR-01`, `DB-INDEX-02`, `QUEUE-ONE-01`, `QUEUE-HYGIENE-01`, `OBS-WORKER-02`, `OBS-HEALTH-02`, `OBS-LOG-02`, `RES-CACHE-01`, `PIPE-PARITY-01`, `SCALE-PROC-01`, `CODE-ERR-02`.
- Agentes de IA: `IA-ENCODING-01`, `IA-HOSTSEC-01`.
- Definição de Pronto passa a exigir `audit.sh` verde e, quando a mudança toca infra/auth/limites/desempenho/backup, `audit-runtime.sh` verde com saída colada.

**Por que**
Auditoria de um SaaS multi-tenant em produção que **tinha as regras de segurança escritas e violava várias sem perceber**: backup subindo em claro para a nuvem (regra desde a v3.1), worker parado três dias sem alerta, rate limit virando balde único da plataforma por falta de IP real (o sistema caía com 20 usuários), `/health` detalhado público. Todas marcadas "verificação manual" — e verificação manual nunca acontecia. A v3.3 muda a natureza da regra: escrita não basta, tem que rodar.

**Exceção registrada (`GOV-AUDIT-01`)**
As checagens automáticas das regras novas ainda não estão no `audit.sh` nem existe o `audit-runtime.sh`. Prazo: **2026-11-06**. Até lá, verificação manual no checkpoint — a mesma fraqueza que a versão combate, assumida com data.

---

## v3.2 — 2026-08-23 — Pontos de restauração: reversibilidade sem memória

**O que mudou:** `CTX-RESTORE-01/02/03` — ledger append-only `docs/PONTOS-DE-RESTAURACAO.md` + savepoint antes de qualquer mudança de risco; o git guarda o conteúdo, o ledger guarda o significado; "desfazer" nunca depende da memória do chat. Handbook cap. 24; Kit §6B. Licença atualizada; URL do repositório removida do texto.

**Por que:** incidente real — um agente apagou código correto e não conseguiu reverter porque o registro do que havia feito morava só na janela de contexto (`GOV-POSTMORTEM-01`).

---

## v3.1 — 2026-08-09 — Documentação viva, APIs expostas e quarentena de dependências

**O que mudou:** `DOC-VIVA-01`/`DOC-API-01` (a documentação nasce com a feature, nunca no final); `API-KEY-01`/`WEBHOOK-OUT-01` (chaves de API emitidas e webhooks enviados); backup **comprimido e criptografado** (`BKP-DUMP-01`); `DEP-QUARENTENA-01`/`DEP-MINIMAL-01` (release com menos de ~14 dias não entra; pergunta obrigatória antes de adicionar dependência). Handbook cap. 23. Primeira publicação com guia de uso e licença CC BY-ND.

**Por que:** documentação escrita "depois" nunca era escrita; ataques à cadeia de suprimentos de pacotes descobertos nos primeiros dias após a publicação.

---

## v3.0 — Validada em uso real

**O que mudou:** `§ORD` (ordem de construção: dados → segurança → domínio → API → front, segurança transversal desde o primeiro commit), `SCALE-READY-01` (escalável-pronto por design, escalado por evidência), `LEG-HUMANO-01` (código gerado por IA indistinguível do de um sênior — teste dos 10 minutos), `IA-EVIDENCE-01` (alegação sem evidência = não verificado), e a **instanciação** da Constituição como modo preferido. Handbook cap. 22.

**Por que:** primeira versão validada construindo um sistema real do zero com o padrão.

---

## v2.0 — Protocolo de contexto e Kit de Partida

**O que mudou:** `§CTX` (a memória do projeto mora no repositório, nunca no chat: `AGENTS.md`, `ESTADO.md`, `FASES.md`, ADR, CORRECOES), parâmetro `{{PORTE}}` (dosagem de rigor por tamanho do projeto) e o Kit de Partida com templates e prompts. Handbook cap. 21.

**Por que:** o maior risco de construir com IA não era código ruim — era amnésia de contexto entre sessões.

---

*O histórico público do repositório antes da v3.2 foi condensado; as tags `v3.1` e `v3.2` apontam para as versões publicadas. A partir da v3.3 cada versão é um commit próprio, com mensagem explicando o porquê.*
