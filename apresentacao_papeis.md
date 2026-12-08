# MachSense: apresentação por papel (6 integrantes, ~2 min cada)

> **Como ler este roteiro**
> - ✅ **Fato**: dá pra provar no repositório (commit, arquivo, teste).
> - 🎭 **Cenário**: situação de exemplo pra deixar a fala viva. Fale como **hipótese** ("imagina que...", "se acontecer...") e **não** como algo que aconteceu de verdade, a não ser que o grupo confirme que aconteceu. O sistema faz exatamente o que o cenário descreve, então dá pra demonstrar ao vivo.
> - ⚠️ **[CONFIRMAR]**: o grupo precisa validar antes de falar.

## Quem fala o quê

A divisão abaixo é só uma **sugestão** baseada nos commits. O grupo decide.

| Papel | Sugestão | Base no repositório |
|---|---|---|
| Scrum Master | [NOME] | — |
| Product Owner | [NOME] | — |
| Backend (API + simulador) | **Guilherme Somera (confirmado)** | commit "Adicionando simulador de maquinas" (18/11); `api.py` e `simulador.py` assinados |
| Backend web / Tech Lead | João Pedro Carpini | autor da maior parte dos commits (PHP, telas, integração) |
| Frontend | [NOME] | — |
| QA / Testes | [NOME] | — |

Ordem sugerida: **PO → Scrum Master → Banco/Backend → Frontend → QA → Scrum Master fecha.**

---

## 1. Product Owner (~2 min)

**O problema** ✅
"Numa fábrica, o supervisor só descobre que perdeu produção no fim do turno. Ele não sabe **quanto** cada máquina ficou parada nem **por quê**. O MachSense é um MES simplificado: mostra disponibilidade, tempo produzindo, tempo parado e o motivo de cada parada, quase em tempo real."

**A persona** 🎭
"Nossa usuária é a **Marta**, supervisora de produção de uma fábrica de bebidas fictícia com 3 envasadoras. Ela tem 2 minutos entre uma reunião e outra e precisa responder uma pergunta: **onde eu estou perdendo tempo hoje?**"

**Backlog priorizado (o que entrou e por quê)** ✅

| Prioridade | História de usuário | Entregue em |
|---|---|---|
| 1 | Como supervisora, quero entrar com usuário e senha, para que só a equipe veja os dados | Login |
| 2 | Quero ver a disponibilidade geral e por máquina numa tela só | Dashboard |
| 3 | Quero saber por que cada máquina parou | Paradas |
| 4 | Quero um relatório por período para levar na reunião | Relatórios + CSV |
| 5 | Quero cadastrar o que cada máquina vai produzir | Ordens de Produção |
| 6 | Como manutenção, quero corrigir um motivo apontado errado | Correção de parada |

**Decisão de produto** ✅
"Não tínhamos sensor físico, então priorizamos um **simulador**. Ele deixa o sistema demonstrável sem hardware, e a API já fica pronta pra receber um sensor real depois."

**Critério de aceite (exemplo)** ✅
"Uma OP **só pode ser cadastrada** se o término for igual ou posterior ao início. Senão o sistema recusa e explica o erro. Isso está implementado no navegador **e** no servidor."

---

## 2. Scrum Master (~2 min)

**Como nos organizamos** ⚠️ [CONFIRMAR: troquem pelo que o grupo realmente usou: Trello, WhatsApp, GitHub]
"Trabalhamos em sprints, com o GitHub como fonte da verdade: tudo que foi entregue está em commit."

**Linha do tempo real, montada pelos commits** ✅

| Sprint | Período | Entrega |
|---|---|---|
| 1 | 26/08 – 18/09 | Repositório criado, tela de login, primeiro CRUD de usuários |
| 2 | 06/10 – 23/10 | Banco migrado para MySQL, dashboard, máquinas, paradas, relatórios, configurações, dados de demo |
| 3 | 30/10 – 21/11 | CRUD de máquinas, proteção de páginas, **simulador + API em Python**, botão de simulação |
| 4 | 23/11 – 26/11 | Módulo Ordens de Produção, integração com o banco, telas de erro, README final |

"São **38 commits** em 4 sprints. A sprint 2 foi a mais intensa: o sistema ganhou quase todas as telas em poucos dias."

**Impedimentos que removemos** ✅ (aconteceram; estão no histórico e no README)
- **Banco:** começamos em PostgreSQL, mas o ambiente da turma é o XAMPP. Migramos para MySQL/MariaDB para cada integrante conseguir rodar em casa (commit "Migra configuracao do banco de PostgreSQL para MySQL").
- **Dados presos no navegador:** a primeira versão das OPs salvava no `localStorage`. Sem banco, a OP não aparecia na página da máquina nem filtrava o relatório. Levamos tudo para a tabela `ordens_producao`.
- **"Na minha máquina funciona":** erros de porta (3306 x 3307), de coluna `cargo` faltando e de "nenhum banco selecionado". Viraram a seção **Problemas comuns** do README, para ninguém travar duas vezes no mesmo erro.

**Cenário de daily** 🎭 (falar como exemplo de como uma daily funciona, não como ata real)
"Uma daily nossa tem três perguntas. Exemplo: *'Ontem terminei o simulador. Hoje vou ligar ele na API. Impedimento: a API dá 401.'* O SM puxa a conversa e descobre que a chave do `.env.local` era diferente entre a API e o simulador. Resolvido em 5 minutos, e virou mais uma linha do README."

**Uso de IA como processo** ✅
"Usamos IA (Claude Code) com regras: prompt estruturado, IA proibida de fazer commit e todo prompt registrado com o motivo em `docs/ai-usage-log.txt`."

---

## 3. Backend: API e simulador em Python (~2 min)

> Material completo: `roteiro_backend.md`.

**O que foi feito** ✅
"Duas peças em Python. O **simulador** finge ser o sensor da máquina. A **API em FastAPI** recebe cada pulso, valida e grava no MariaDB."

**Como funciona** ✅
- Um pulso é um JSON: `machine_id`, `status` (produzindo/parado), `motivo`, `timestamp`.
- O **Pydantic** valida o formato. Uma regra extra garante que **parado precisa de motivo e produzindo não pode ter motivo**. Se vier errado, responde 422.
- O `POST /status` exige o cabeçalho **X-API-Key**. Sem ele, responde 401.
- O INSERT é parametrizado, então não tem SQL injection.
- Pulso repetido não quebra nada: a API responde `"duplicado": true` (**idempotência**).

**Decisão técnica de destaque** ✅
"O simulador sorteia as durações em **múltiplos de 5 minutos**. Cada pulso vale 5 minutos no banco, então a conta 'pulsos × 5' bate exatamente com o que foi sorteado."

**Cenário: a API cai no meio do turno** 🎭 (demonstrável: feche a API e abra de novo)
"Imagina que às 14h a API cai. O simulador recebe erro, **não avança o horário** e reenvia o **mesmo pulso** a cada tentativa. Quando a API volta, ele continua de onde parou, sem buraco no gráfico. Se o simulador for reiniciado, ele pergunta à API qual foi o último pulso gravado e segue dali."

---

## 4. Backend web e banco de dados (PHP + MariaDB) (~2 min)

**O que foi feito** ✅
"O site em PHP puro: login, sessão, permissões, CRUDs, relatórios e uma API JSON para as ordens de produção. E o banco: 7 tabelas e 5 views."

**Como funciona** ✅
- Toda página começa com `conexao.php` (PDO com prepared statements reais) e `protect.php` (sessão segura, CSP, barra quem não está logado).
- **Login:** token CSRF, senha com **bcrypt**, **5 erros em 15 min bloqueiam** e novo ID de sessão a cada login.
- **Permissões conferidas no banco a cada página**, não só na sessão.
- **Cálculos em views:** o PHP só faz `SELECT`. A regra de disponibilidade existe num lugar só.
- **Regras também no banco:** `CHECK` (parada sempre tem motivo), `UNIQUE` (sem pulso duplicado) e `FOREIGN KEY`.

**Cenário: a técnica foi demitida** 🎭 (demonstrável)
"Imagina que a Carla, da Manutenção, sai da empresa e o admin apaga a conta dela **enquanto ela está logada**. No próximo clique, o `protect.php` relê o usuário no banco, não encontra e derruba a sessão na hora. Ela não precisa nem sair."

**Cenário: excluir uma máquina** 🎭 (demonstrável)
"Excluir a Envasadora 04 apaga os pulsos, as OPs e a máquina **numa transação**. Se o segundo DELETE falhar, o `rollBack()` desfaz tudo e nada fica pela metade."

---

## 5. Frontend (~2 min)

**O que foi feito** ✅
"Todas as telas em **HTML, CSS e JavaScript puros**, sem framework: login, dashboard, máquinas, paradas, relatórios, configurações, simulação e o módulo de Ordens de Produção."

**Como foi feito** ✅
- **Layout compartilhado** (`includes/layout_inicio.php`): menu lateral e cabeçalho escritos uma vez só. O menu mostra **Cadastrar usuário** só para o admin e **Simulação** só para admin e Produção.
- **Dashboard ao vivo:** o `dashboard.js` busca `dashboard_dados.php` a cada **10 segundos** com `fetch()` e atualiza os números sem recarregar a página.
- **CSS com variáveis** (`:root`), **Grid e Flexbox**, **mobile-first** com `@media (min-width)`.
- **HTML semântico** (`header`, `nav`, `main`, `section`, `article`) e `label` ligado a cada campo.
- **Nenhum script ou estilo inline**, por causa da CSP do backend. Frontend e backend combinaram essa regra.
- **Anti-XSS:** dado do usuário entra na tela via `textContent` ou escapado. Um texto como `<img onerror=...>` aparece escrito em vez de virar código.

**Cenário: a supervisora no celular** 🎭
"A Marta está no chão de fábrica e abre o dashboard no celular. Como o CSS é mobile-first, os cards empilham em uma coluna e nada vaza da tela. Testamos em larguras de 320 a 1440 px."

**Validação na tela** ✅
"No formulário de OP, um término antes do início mostra a mensagem na hora, sem ir ao servidor. Mas o frontend **não é a última barreira**: o servidor valida tudo de novo."

---

## 6. QA / Testes (~2 min)

**O que foi feito** ✅
"Testes em três níveis: **teste de integração da API** automatizado, **testes no navegador com Playwright** pedidos em cada entrega e **regras no banco** como última camada."

**Resultado real do teste de integração** ✅ (`python tests/teste_integracao.py`)
```
PASSOU  a API sobe e /saude responde (banco ok)
PASSOU  12 pulsos aceitos (HTTP 200, duplicado=false)
PASSOU  o banco tem os 12 pulsos com estado e motivo traduzidos
PASSOU  pulso repetido: HTTP 200, duplicado=true e nenhuma linha nova
PASSOU  machine_id inexistente -> 404
PASSOU  parado sem motivo -> 422
PASSOU  produzindo com motivo -> 422
PASSOU  sem X-API-Key -> 401
PASSOU  X-API-Key errada -> 401
PASSOU  resumo bate com a regra (54,55% de disponibilidade)
PASSOU  GET /maquinas lista a máquina e o último pulso

11 verificações, 0 falha(s).
```
"O teste cria uma máquina temporária com data de 2000, então não suja os dados reais, e apaga tudo no final."

**Casos de teste do módulo de OP** ✅ (pedidos no prompt v2 e registrados no log de IA)

| # | Entrada | Esperado |
|---|---|---|
| 1 | OP válida | Cadastra como "Planejada" |
| 2 | Número repetido (OP-0142 duas vezes) | Recusa |
| 3 | Quantidade 0, negativa ou decimal | Recusa |
| 4 | Término antes do início | Recusa com mensagem |
| 5 | Planejada direto para Concluída | Botão nem aparece; servidor recusa |
| 6 | Artigo `<img src=x onerror=...>` | Aparece como texto (sem XSS) |
| 7 | Tela de 320 px | Sem rolagem horizontal |

**Cenário de bug encontrado** 🎭 (falar como **exemplo de como reportamos**, a não ser que tenha acontecido de verdade)
"Exemplo de bug report: *'Passos: logar, abrir Paradas, filtrar Máquina 1 + Setup. Esperado: lista de paradas. Obtido: lista vazia.'* Na investigação, não era bug: a Máquina 1 não teve nenhum setup no período. Por isso é importante a tela dizer **'Nenhuma parada encontrada com esses filtros'** em vez de ficar em branco, e o sistema já faz isso (`paradas.php`)."

**Cenário de teste de segurança** 🎭 (demonstrável)
"Tentei logar como admin com senha errada 6 vezes. Na 6ª, o sistema bloqueou por 15 minutos. Dá pra mostrar ao vivo."

---

## 7. Fechamento (Scrum Master, ~30 s)

"Em 4 sprints e 38 commits, saímos de uma tela de login para um sistema com dados simulados em tempo real, validação em três camadas (navegador, servidor e banco) e 11 testes automatizados passando. Próximo passo: trocar o simulador por um sensor real. A API já está pronta para isso."

---

## Checklist antes de apresentar
- [ ] Definir os nomes nos [NOME] e confirmar os itens ⚠️
- [ ] Cada um decide: os cenários 🎭 entram como **hipótese** ou viram um caso **real** do grupo
- [ ] Rodar `python tests/teste_integracao.py` no PC da apresentação (MariaDB ligado + `.env.local`)
- [ ] Deixar a API e o site abertos para as demos (API caindo, conta apagada, login bloqueado)
- [ ] Preencher os `[PREENCHER]` do `pi_ordem_producao/docs/ai-usage-log.txt`
