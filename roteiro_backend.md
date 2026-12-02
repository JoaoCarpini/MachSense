# Backend do MachSense: guia de estudo + roteiro de apresentação

## 1. O mapa em 30 segundos

O backend tem **duas partes**, que conversam pelo **mesmo banco MariaDB**:

```
 simulador.py ──POST /status──> api.py (FastAPI) ──INSERT──> MariaDB ──SELECT nas views──> páginas PHP
  (Python)       + X-API-Key       (Python)                    (pulsos)                    (dashboard, relatórios...)
                                                                   ▲
                       navegador ──fetch() JSON──> ordens_producao_api.php ──┘ (CRUD das OPs)
```

| Parte | Linguagem | Função | Arquivos |
|---|---|---|---|
| **API de ingestão** | Python + FastAPI | Recebe o pulso, valida e grava | `api.py` |
| **Simulador** | Python | Finge ser o sensor da máquina | `simulador.py` |
| **Backend web** | PHP puro + PDO | Login, sessão, permissões, CRUD e relatórios | `conexao.php`, `protect.php`, `login_process.php`, `Usuario.php`, `ordens_producao_api.php`, `maquinas_*.php`, `includes/` |
| **Banco** | SQL (MariaDB) | Tabelas, regras (CHECK, FK, UNIQUE) e 5 views de cálculo | `schema.sql` |

**Frase pra decorar:** *"O simulador manda um pulso a cada 5 minutos, a API em FastAPI valida e grava no MariaDB, e o PHP só lê as views para montar as telas. Cada parte faz uma coisa só."*

---

## 2. Cada peça explicada (com o que eu falaria)

### 2.1 `api.py`: a API em FastAPI (a mesma ferramenta que você usa no estágio)

**Endpoints:**

| Método | Rota | Para que serve | Protegido? |
|---|---|---|---|
| GET | `/saude` | Health check: a API está de pé e o banco responde? | não |
| POST | `/status` | **Recebe um pulso** e grava na tabela `pulsos` | **sim, X-API-Key** |
| GET | `/maquinas` | Lista as máquinas e o último pulso de cada uma (o simulador usa isso pra saber de onde continuar) | não |
| GET | `/maquinas/resumo` e `/maquinas/{id}/resumo` | Calcula tempo produzindo, tempo parado e disponibilidade | não |
| GET/POST | `/simulacao`, `/simulacao/iniciar`, `/simulacao/parar` | Liga e desliga o simulador (botão do site) | sim |

**O pulso (modelo Pydantic `Pulso`):**
```python
pulse_id: int
machine_id: int
status: Literal["produzindo", "parado"]
motivo: Optional[Literal["almoco", "furo_processo", "setup", "manutencao"]]
timestamp: datetime
```
- Se o JSON vier fora desse formato, o FastAPI devolve **422** sozinho, sem nenhum `if`.
- `@model_validator` impõe a regra de negócio: **parado precisa de motivo, produzindo não pode ter motivo**.

**O que acontece no `POST /status`, passo a passo:**
1. `exigir_chave` confere o cabeçalho `X-API-Key` usando `secrets.compare_digest`. Se estiver errado, responde **401**.
2. O Pydantic valida o corpo. Se estiver errado, responde **422**.
3. Confere se a máquina existe. Se não existir, responde **404**.
4. Faz o `INSERT` **parametrizado** (`%s`): nada do pulso vira texto de SQL, então não tem SQL injection.
5. Se o pulso for repetido (erro 1062, que vem da UNIQUE máquina + horário), responde `{"ok": true, "duplicado": true}`. Repetir o mesmo pulso não quebra nada: isso se chama **idempotência**.
6. Se o banco cair, responde **503** com mensagem genérica, e o detalhe vai pro log.

**Decisões que valem citar:**
- **A API não sobe com chave fraca.** Com menos de 16 caracteres ela dá erro na subida, e isso é proposital: o repositório é público.
- **Sem CORS**, porque quem chama é o simulador, não um navegador.
- **Só escuta em `127.0.0.1`**, então ninguém de fora da máquina acessa.
- **Ligar o simulador** usa `subprocess.Popen` com uma **lista de argumentos, sem shell**: nada que chega pela rede vira comando. O fator de velocidade só aceita valores de uma lista fixa.

**Como o resumo é calculado (`calcular_resumo`):** cada intervalo entre dois pulsos conta para o estado do pulso que **abre** o intervalo. Exemplo: um pulso "produzindo" às 06:00 e o próximo "parado" às 06:05 dão 5 minutos de produção.

### 2.2 `simulador.py`: o "sensor"

- Cada máquina é uma **máquina de estados**: entra em "produzindo" ou "parado", fica lá pelo tempo sorteado e só depois sorteia o próximo estado. O pulso só **reporta** o estado atual, não decide nada.
- As durações são sorteadas em **múltiplos de 5 minutos** (`sortear_minutos`). Como cada pulso vale 5 minutos no banco, a conta "pulsos × 5" sempre bate.
- **Resiliência:** o horário da máquina só avança quando a API **confirma** o pulso (`enviar_ate`). Se a API cair (503 ou sem resposta), ele reenvia **o mesmo pulso**, sem pular horário. Se receber 401, para de vez. Se receber 422, descarta o pulso e segue.
- Ao reiniciar, pergunta à API (`GET /maquinas`) qual foi o último pulso gravado e **continua dali**.
- A cada poucos pulsos, relê as máquinas: uma máquina cadastrada no site entra na simulação sozinha.

### 2.3 Backend PHP: o caminho de uma requisição

Toda página protegida começa com duas linhas:
```php
require_once __DIR__ . '/conexao.php';  // cria o $pdo
require_once __DIR__ . '/protect.php';  // sessão + segurança + barra quem não logou
```

**`conexao.php`:**
- PDO com `ERRMODE_EXCEPTION`, `FETCH_ASSOC` e `EMULATE_PREPARES => false`. Esse último faz os prepared statements serem **de verdade, no banco**.
- Os dados de acesso vêm do `config.local.php`, que **não vai pro Git**.
- Se a conexão falhar, o usuário vê uma página de erro amigável (503) e o detalhe técnico vai pro log.

**`protect.php`, rodando em toda página:**
- Sessão segura: cookie `HttpOnly` e `SameSite=Strict`, `use_strict_mode`.
- Cabeçalhos de segurança: **CSP** (só scripts e CSS do próprio site), `X-Frame-Options: DENY` (anti-clickjacking) e `nosniff`.
- Sem `usuario_id` na sessão, manda pro login. Se a página for uma API, responde **401 em JSON**.
- **Relê nome, cargo e perfil do banco a cada acesso.** Se o admin apagou a conta, a sessão morre na hora. Se trocou o departamento, a permissão muda sem precisar sair e entrar.

**Login (`login_process.php` + `Usuario::autenticar`):**
1. Só aceita POST e confere o **token CSRF** (prova que o formulário veio do nosso site).
2. Confere o **limite de tentativas**: 5 erros do mesmo usuário no mesmo IP em 15 minutos bloqueiam (tabela `tentativas_login`).
3. Usa `password_verify` contra o hash **bcrypt**. A senha nunca é guardada em texto puro.
4. Se o usuário não existe, roda um `password_verify` "falso" mesmo assim. O tempo de resposta fica igual e não revela quais usuários existem.
5. Login certo: `session_regenerate_id(true)`, um novo ID de sessão que evita *session fixation*.

**`ordens_producao_api.php`, uma API REST em PHP:**
- `GET` devolve as máquinas e as OPs em JSON.
- `POST` com `{acao: criar | atualizar | status | excluir | importar}`, com o CSRF no cabeçalho `X-CSRF-Token`.
- **Toda regra é validada de novo no servidor**: formato `OP-0000`, datas reais (`checkdate`), término ≥ início e transições de status (`OP_TRANSICOES`). A validação em JavaScript só serve pra tela responder rápido; **quem garante é o servidor**.

**Exclusão de máquina (`maquinas_excluir.php`):** usa uma **transação**: apaga os pulsos, depois as OPs, depois a máquina. Se qualquer passo falhar, faz `rollBack()` e nada é apagado.

### 2.4 Banco (`schema.sql`)

- **7 tabelas:** `usuarios`, `maquinas`, `motivos_parada`, `parametros`, `pulsos`, `ordens_producao` e `tentativas_login`.
- **As regras moram no banco também**, não só no código:
  - `UNIQUE (maquina_id, timestamp)`: impede pulso duplicado;
  - `CHECK`: máquina parada tem motivo e rodando não tem; quantidade > 0; término ≥ início; número no formato `OP-0000`;
  - `FOREIGN KEY ... ON DELETE RESTRICT`: não dá pra apagar uma máquina que tem pulsos sem apagar os pulsos antes (por isso a transação).
- **5 views** fazem os cálculos; o PHP só faz `SELECT` nelas. Exemplo: disponibilidade = pulsos "rodando" ÷ total de pulsos × 100.
- `vw_periodos_parada` junta pulsos parados seguidos em **um** período, usando **funções de janela** (`LAG` e `SUM() OVER`).

---

## 3. Roteiro da apresentação (~6 min)

| Tempo | Fala (resumo) | Na tela |
|---|---|---|
| **0:00–0:40** | "O backend tem duas partes que se encontram no banco: uma API em Python que recebe os dados das máquinas e o backend em PHP que serve o site." | Diagrama da seção 1 |
| **0:40–2:00** | "A API é em FastAPI. O endpoint principal é o `POST /status`: o Pydantic valida o formato, um validador garante que parada tem motivo, a chave X-API-Key é conferida e o INSERT é parametrizado. Pulso repetido não é erro: a API responde 'duplicado', então o simulador pode reenviar sem medo." | `api.py`: classe `Pulso` e função `receber_pulso` |
| **2:00–2:50** | "O simulador é uma máquina de estados. Ele sorteia durações em múltiplos de 5 pra conta bater com o banco, e só avança quando a API confirma. Se a API cai, ele reenvia o mesmo pulso." | `simulador.py`: `sortear_minutos` e `enviar_ate` |
| **2:50–4:20** | "No PHP, toda página passa por dois arquivos. O `conexao.php` cria o PDO com prepared statements reais. O `protect.php` liga a sessão segura e a CSP e relê o usuário no banco a cada acesso. No login tem CSRF, bcrypt, limite de 5 tentativas e troca do ID de sessão." | `protect.php` e `login_process.php` |
| **4:20–5:10** | "As ordens de produção têm uma API JSON em PHP. O JavaScript valida pra ser rápido, mas o servidor valida tudo de novo, inclusive as transições de status. Excluir uma máquina usa transação: ou apaga tudo, ou nada." | `ordens_producao_api.php` (`OP_TRANSICOES`) e `maquinas_excluir.php` |
| **5:10–5:50** | "No banco, as regras também estão nas constraints, e os cálculos ficam em views. Se o código tiver bug, o banco ainda barra dado inválido." | `schema.sql`: tabela `pulsos` e uma view |
| **5:50–6:00** | "Resumindo: cada parte tem uma responsabilidade, e a validação acontece em camadas." | — |

**Demo de impacto (30 s, se der tempo):** com a API ligada, abra `http://127.0.0.1:8000/docs` (Swagger automático do FastAPI). Mostre o `POST /status` sem chave dando **401** e com motivo faltando dando **422**.

---

## 4. Perguntas que o professor pode fazer (e respostas curtas)

1. **Por que duas linguagens?** A ingestão de dados é um serviço separado. Em Python/FastAPI você tem validação automática (Pydantic) e documentação grátis (`/docs`). O site ficou em PHP porque é o que a disciplina pede e o que roda no XAMPP.
2. **O que é prepared statement e por que usar?** A consulta vai com "buracos" (`:id`, `%s`) e os valores vão separados. O banco nunca interpreta o valor como SQL, então não existe SQL injection.
3. **Para que serve o token CSRF?** Ele impede que outro site faça o navegador do usuário logado enviar um formulário pro nosso sistema. Sem o token certo, que fica na sessão, o POST é recusado.
4. **Por que bcrypt e não MD5?** O bcrypt é lento de propósito e tem salt, então força bruta e tabelas prontas ficam inviáveis. O MD5 é rápido demais.
5. **O que é idempotência no seu sistema?** Mandar o mesmo pulso duas vezes tem o mesmo efeito que mandar uma vez. É a UNIQUE no banco + a API respondendo "duplicado".
6. **Por que validar no servidor se o JavaScript já valida?** Qualquer um pode desligar o JavaScript ou chamar a API direto. A validação do navegador é conforto; a do servidor é segurança.
7. **Por que relê o usuário no banco a cada página?** Para que uma permissão revogada ou uma conta apagada valha na hora, sem esperar o usuário sair.
8. **O que acontece se o banco cair?** A API responde 503 e o simulador guarda o pulso e reenvia. O PHP mostra uma página de erro amigável. Ninguém vê erro técnico na tela.
9. **Por que transação na exclusão?** São três DELETEs. Se o segundo falhar, sem transação a máquina ficaria pela metade. Com `rollBack()`, volta tudo.
10. **O que é uma view e por que usar?** É uma consulta salva no banco com nome. O cálculo fica num lugar só, e todas as páginas usam a mesma regra.
11. **Por que `secrets.compare_digest` e não `==`?** O `==` para no primeiro caractere diferente, e pelo tempo de resposta daria pra adivinhar a chave aos poucos. O `compare_digest` leva sempre o mesmo tempo.

---

## 5. Pra estudar nos próximos 30 minutos (nesta ordem)
1. `api.py`: as classes `Pulso` e `receber_pulso` (lembra o que você faz no estágio).
2. `protect.php`: leia de cima a baixo, é curto.
3. `login_process.php`, do final pro começo.
4. `schema.sql`: só a tabela `pulsos` e a view `vw_indicadores_maquina`.
5. Treine as perguntas 2, 3, 5 e 6 em voz alta. São as mais prováveis.
