# Roteiro do vídeo: MachSense (~5 min)

**Estrutura:** Parte 1 mostra o sistema em uso (0:00–2:35). Parte 2 mostra como ele foi construído (2:35–5:00).
**Caso de exemplo:** fábrica de bebidas fictícia. A Máquina 1 está produzindo **Refrigerante Cola 2L**, a empresa acabou de comprar a **Envasadora 04** e contratou a técnica **Carla Mendes**, que vai para a Manutenção.

---

## Checklist ANTES de gravar (hoje à noite)

- [ ] XAMPP com Apache e MariaDB ligados, `schema.sql` e `database/dados_demo.sql` importados (sem isso o dashboard abre vazio)
- [ ] Senha do `admin` definida (hash gerado com `password_hash`)
- [ ] `.env.local` com `MACHSENSE_API_KEY` e `MACHSENSE_SIMULACAO_NO_SITE=1`
- [ ] API ligada pelo `iniciar_api.bat`, com a janela aberta
- [ ] Rodar a simulação em "Máxima (600x)" por 2 ou 3 minutos e depois **Parar**, para o dashboard ter dados novos
- [ ] Apagar OPs de teste e o usuário "cmendes", se existirem, para não dar "duplicado" na gravação
- [ ] Navegador em tela cheia, zoom em 110%, sem abas nem favoritos aparecendo. Gravar em 1080p (OBS ou Win+Alt+R)
- [ ] **Preencher os `[PREENCHER]` do `pi_ordem_producao/docs/ai-usage-log.txt`**, porque esse arquivo aparece no vídeo (ver Parte 2)
- [ ] Fazer um ensaio completo com cronômetro antes da gravação final

---

## PARTE 1 — O sistema em uso (2:35)

| Tempo | Na tela (o que fazer) | Narração |
|---|---|---|
| **0:00–0:15** | Tela de login do MachSense | "Esse é o MachSense, um sistema de monitoramento de produção no estilo de um MES simplificado. Ele foi feito para o supervisor de produção, que precisa saber rápido onde a fábrica está perdendo tempo: quanto cada máquina produziu, quanto ficou parada e por quê." |
| **0:15–0:25** | Digitar `admin` com uma senha errada e mostrar o erro. Depois entrar com a senha certa | "O login guarda a senha com hash, usa token CSRF e bloqueia depois de 5 tentativas erradas em 15 minutos." |
| **0:25–0:40** | Menu **Simulação**, escolher velocidade **Rápida (120x)** e clicar em **Iniciar e abrir o dashboard** | "Não temos sensores de verdade, então criamos um simulador. Cada máquina manda um sinal a cada 5 minutos simulados dizendo se está rodando ou parada. Por esse botão a gente liga a simulação direto do site." |
| **0:40–1:00** | **Dashboard**: passar o mouse nos KPIs, no gráfico por hora e em "Paradas por motivo". Esperar um refresh de 10 s para os números mudarem | "No dashboard aparecem a disponibilidade geral, o tempo produzindo, o tempo parado e quantas máquinas bateram a meta. A página busca números novos a cada 10 segundos sem recarregar. Dá para ver os números mudando agora." |
| **1:00–1:15** | **Configurações → aba Máquinas**: adicionar `Envasadora 04` com meta `90` e mostrar o botão de ativar | "A fábrica comprou uma máquina nova. Cadastramos a Envasadora 04 com meta de 90% de disponibilidade. Como ela está ativa, o simulador já começa a mandar sinais dela." |
| **1:15–1:45** | **Ordens de Produção**: preencher `OP-0142`, artigo `Refrigerante Cola 2L`, qtd `12000`, `Máquina 1`, início **6 dias atrás**, término **antes do início** → mostrar o erro. Corrigir o término para **hoje** e cadastrar. Clicar em **Iniciar** (status Em andamento) e mostrar que não existe botão para "Concluir" uma OP planejada | "Agora a ordem de produção: o que produzir, quanto, em qual máquina e quando. Se o término vier antes do início, o sistema recusa. Corrigindo, a OP entra como Planejada. Ao iniciar, ela vai para Em andamento. O status segue regras: uma OP planejada não pode pular direto para concluída." |
| **1:45–1:55** | **Máquinas**: cards e depois clicar na Máquina 1 → cartão da OP-0142 no detalhe | "Na tela de máquinas cada card mostra o estado atual. No detalhe da Máquina 1 aparecem os indicadores, o histórico de paradas e a OP que acabamos de iniciar." |
| **1:55–2:10** | **Paradas**: filtrar por Máquina 1 e motivo `setup`, abrir uma parada e trocar o motivo para `manutenção` → **Salvar motivo** | "Em Paradas ficam os períodos em que cada máquina parou. Dá para filtrar por período, máquina e motivo. Se o operador apontou o motivo errado, a Manutenção corrige aqui." |
| **2:10–2:25** | **Relatórios**: período **7 dias**, artigo `Refrigerante Cola 2L` → **Aplicar**. Mostrar a linha "Filtrado por artigo" e clicar em **Exportar CSV** | "O relatório mostra a disponibilidade por máquina e por dia. Com o filtro por artigo ele considera só os dias em que o Refrigerante Cola estava na máquina, e tudo pode ser exportado em CSV." |
| **2:25–2:35** | **Cadastrar usuário**: `Carla Mendes`, `cmendes`, cargo **Manutenção**, senha forte → criar. Mostrar a aba **Usuários** e fazer **logout** | "Por fim, só o administrador cria contas. Cadastramos a Carla na Manutenção, que é o departamento que pode corrigir paradas. Agora vamos mostrar como tudo isso foi construído." |

> Se estourar o tempo, corte o erro de senha (0:15) e o card da máquina (1:45). São os trechos mais fáceis de tirar sem perder o fluxo.

---

## PARTE 2 — Como foi feito (2:25)

### 2:35–3:05 · Arquitetura
**Na tela:** um slide ou desenho simples com o caminho dos dados:
```
simulador.py ──HTTP + X-API-Key──> api.py (FastAPI) ──> MariaDB (tabela pulsos)
                                                            │
                                                     5 views SQL
                                                            │
                                                  páginas PHP + JS (fetch a cada 10 s)
```
**Narração:** "O dado nasce no simulador em Python, passa por uma API em FastAPI que grava no MariaDB, e as páginas em PHP leem o resultado. O site é feito em PHP puro com PDO, HTML, CSS e JavaScript, sem framework. Escolhemos assim para dominar cada camada do sistema."

### 3:05–3:45 · Decisões técnicas
**Na tela:** `schema.sql` (as views), `git log` e trechos do README.

1. **Modelo de pulsos.** Cada sinal vale 5 minutos, então tempo produzindo = pulsos rodando × 5. O simulador sorteia durações em múltiplos de 5 para a conta do banco bater exatamente. *(mostrar `simulador.py`)*
2. **Cálculo no banco, em views.** São 5 views (`vw_indicadores_maquina`, `vw_periodos_parada`...) e as páginas só leem delas. A `vw_periodos_parada` junta pulsos parados seguidos em um período usando funções de janela. *(mostrar a view)*
3. **Mudamos de ideia duas vezes, e isso foi bom.** Começamos em PostgreSQL e migramos para MySQL/MariaDB por causa do XAMPP (commit "Migra configuracao do banco..."). As ordens de produção começaram no `localStorage` e foram para o banco, porque dado preso no navegador não aparece na página da máquina nem filtra o relatório.
4. **Simulador resiliente.** Se a API cai, ele reenvia o mesmo pulso sem pular horário. Se for reiniciado, continua do último horário gravado.

### 3:45–4:10 · Segurança
**Na tela:** `protect.php` e `includes/seguranca.php`.
"Prepared statements em todas as consultas, `htmlspecialchars` em tudo que volta para a tela, CSRF em todos os formulários, CSP que bloqueia script inline e permissões conferidas no banco a cada acesso, não só na sessão. A API só escuta em 127.0.0.1 e exige chave. O botão de simulação não executa programa pelo PHP: ele pede para a API ligar o simulador."

### 4:10–4:45 · Uso de IA e engenharia de prompt
**Na tela:** `pi_ordem_producao/docs/ai-usage-log.txt`, rolando do Prompt v1 até o v2.4.
- **v1** era uma frase genérica ("crie um módulo de ordem de produção... salve no navegador"). O resultado funcionava, mas não seguia nossos padrões.
- **v2** passou a ter estrutura fixa: **PAPEL / CONTEXTO / TAREFA / RESTRIÇÕES / SAÍDA**.
  - Restrições claras: mexer só em uma pasta, sem bibliotecas nem código inline, código que um aluno consiga explicar linha a linha e **sem commit pela IA, porque os commits são nossos**.
  - O prompt já pedia **testes reais** com Playwright: OP duplicada, quantidade negativa, XSS (`<img onerror>`), layout em 320 px.
  - A saída pedia "10 perguntas que um professor faria sobre o código" para a gente estudar.
- **v2.1 → v2.4**: um prompt pequeno para cada melhoria (botão voltar, OP na página da máquina, resumo por artigo, filtro por artigo no relatório), cada um com o motivo registrado.
- **Narração-chave:** "A IA acelerou o trabalho, mas a gente definiu as regras, revisou e testou. Tudo o que ela gerou está registrado no log."

### 4:45–5:00 · Fechamento
"Limitações: os dados são simulados e o filtro por artigo usa as datas planejadas das OPs, não o que aconteceu de fato. O próximo passo seria ligar sensores reais no lugar do simulador, porque a API já está pronta para receber os sinais. Esse foi o MachSense, obrigado."
**Na tela:** nomes do grupo (vindos do `GRUPO.txt`).

---

## Dica de divisão (6 pessoas)
Se o professor quiser todo mundo aparecendo, cada um narra um bloco: (1) abertura + login + simulação, (2) dashboard + máquinas, (3) OP + paradas, (4) relatórios + usuário, (5) arquitetura + decisões, (6) segurança + IA + fechamento. Grave a tela uma vez só e coloque as vozes por cima depois. Fica mais limpo do que 6 gravações separadas.
