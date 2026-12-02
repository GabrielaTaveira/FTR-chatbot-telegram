# Chatbot de Temperatura no Telegram com n8n

Chatbot que recebe o nome de uma cidade brasileira pelo Telegram e responde com a temperatura atual, consultando a API gratuita da OpenWeather. Um modelo do Google Gemini, opcional, acrescenta uma dica curta. Se a chave do Gemini não estiver configurada, ou se a chamada falhar, o usuário recebe somente a mensagem obrigatória.

Projeto desenvolvido para a disciplina de pós-graduação, conforme o desafio "Chatbot de temperatura no Telegram com N8N".

---

## Sumário

1. Como o bot responde
2. Requisitos atendidos
3. Estrutura do repositório
4. Pré-requisitos
5. Variáveis de ambiente
6. Subir o ambiente com Docker
7. Importar o workflow
8. Criar a credencial do Telegram
9. Configurar a OpenWeather
10. Gemini (opcional)
11. Publicar e executar
12. Como testar
13. Regras de validação
14. Limitações conhecidas
15. Decisões técnicas
16. Segurança
17. Solução de problemas

---

## 1. Como o bot responde

**Cidade encontrada, com Gemini ativo (exemplo):**

```
🌤️ A temperatura em São Paulo é de 27°C.
Clima agradável para passear ao ar livre, aproveite o dia!
```

A primeira linha é sempre a mensagem obrigatória. A segunda linha é a dica do Gemini, e só aparece quando a resposta da API é válida.

**Cidade não encontrada, entrada fora do formato ou mensagem sem texto:**

```
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```

**Formatos aceitos:** `Cidade,UF` ou `Cidade,UF,BR`. Espaços extras e acentos são tolerados. Por exemplo, `Belo Horizonte , MG , BR` vira `belo horizonte,mg,br` antes da consulta.

---

## 2. Requisitos atendidos

| Requisito do enunciado | Onde está no workflow |
|---|---|
| Trigger para mensagens de texto | **Telegram Trigger** (`updates: message`) |
| Entrada em variável `queue` com Set node | **Definir queue** |
| Remover espaços, acentos e maiúsculas | **Normalizar queue** (Code) |
| Filtrar mensagens sem texto | **Tem texto?** (IF) |
| HTTP Request para a OpenWeather com `units`, `lang`, `q` e `appid` | **Consultar OpenWeather** |
| `appid` via `={{ $env.OPENWEATHER_API_KEY }}` | **Consultar OpenWeather** |
| Extração e arredondamento da temperatura | **Extrair temperatura** (`Math.round`) |
| IF validando campos e status da resposta | **Validar resposta** |
| Cidade não encontrada encaminhada ao erro | Saída `false` de **Validar resposta** e de **Consultar OpenWeather** |
| Mensagem de sucesso no formato do enunciado | **Extrair temperatura** |
| Mensagem de erro exata do enunciado | **Enviar erro Telegram** |
| Gemini opcional com temperatura baixa | **Preparar prompt** (`temperature: 0.2`) e **Gemini** |
| Fallback determinístico | **Validar Gemini** e **Extrair temperatura** |
| Sem credenciais no JSON | Só referências a credenciais e variáveis de ambiente |

---

## 3. Estrutura do repositório

```text
chatbot-telegram-temperatura/
├── README.md
├── docker-compose.yml
├── workflow-chatbot-telegram.json
├── .env.example
└── .gitignore
```

O arquivo `.env` **não** é versionado. Ele é ignorado pelo `.gitignore` e contém as chaves reais de cada usuário.

---

## 4. Pré-requisitos

- **Docker** e **Docker Compose** instalados.
- **Bot do Telegram** criado com o [@BotFather](https://t.me/BotFather). Você precisa do token gerado.
- **Chave gratuita da OpenWeather**, em [openweathermap.org](https://openweathermap.org/api). A ativação pode levar alguns minutos.
- **Conta no ngrok** com authtoken e domínio fixo. O Telegram precisa acessar o webhook por uma URL pública HTTPS.
- **Chave do Google AI Studio**, opcional, para o Gemini.

---

## 5. Variáveis de ambiente

Copie `.env.example` para `.env` e preencha os valores:

```bash
cp .env.example .env
```

| Variável | Obrigatória | Usada por | Como obter |
|---|---|---|---|
| `OPENWEATHER_API_KEY` | Sim | Nó **Consultar OpenWeather** | Painel da OpenWeather, seção API keys |
| `GEMINI_API_KEY` | Não | Nós **Usar Gemini?** e **Gemini** | Google AI Studio |
| `TELEGRAM_BOT_TOKEN` | Referência | Credencial **Telegram API** no n8n | BotFather (`/newbot`) |
| `N8N_ENCRYPTION_KEY` | Sim | Container do n8n | Gerar com o comando abaixo |
| `WEBHOOK_URL` | Sim | Webhook do Telegram | Domínio HTTPS do ngrok, por exemplo `https://seu-dominio.ngrok-free.app` |
| `POSTGRES_PASSWORD` | Sim | Banco de dados do n8n | Senha de sua escolha |
| `NGROK_AUTHTOKEN` | Sim | Serviço ngrok | Painel do ngrok |
| `NGROK_DOMAIN` | Sim | Serviço ngrok | Domínio fixo da sua conta, sem `https://` |

**Atenção:** `TELEGRAM_BOT_TOKEN` aparece no `.env.example` apenas como referência. O workflow não lê essa variável. O token é cadastrado na credencial **Telegram API** dentro do n8n (seção 8).

### Gerar a chave de criptografia

```bash
openssl rand -hex 32
```

Copie o resultado para `N8N_ENCRYPTION_KEY`. Se essa chave mudar depois que as credenciais forem criadas, o n8n não consegue mais descriptografá-las, e elas precisam ser recriadas.

---

## 6. Subir o ambiente com Docker

```bash
cd chatbot-telegram-temperatura
cp .env.example .env
# preencha o .env com os valores da seção 5
docker compose up -d
docker compose ps
```

Todos os serviços devem aparecer como `running`: `n8n-ftr`, `n8n-worker`, `n8n-postgres`, `n8n-redis` e `n8n-ngrok`.

Endereços locais:

- **Editor do n8n:** `http://localhost:5678`
- **Painel do ngrok:** `http://localhost:4040`

Ao alterar uma variável do `.env`, recrie os serviços que a utilizam. O `restart` não recarrega variáveis de ambiente:

```bash
docker compose up -d --force-recreate n8n-editor n8n-worker
```

O `docker-compose.yml` usa o modo **queue**: o editor recebe as requisições e o **n8n-worker** executa os workflows, com Redis como fila e PostgreSQL como banco.

---

## 7. Importar o workflow

1. Acesse `http://localhost:5678` e crie a conta de proprietário no primeiro acesso.
2. Crie um workflow novo e escolha a opção de importar um arquivo JSON (**Import from File**). Os nomes dos menus podem variar conforme a versão do n8n.
3. Selecione o arquivo `workflow-chatbot-telegram.json`.
4. Se algum nó indicar credencial ausente, siga a seção 8.

---

## 8. Criar a credencial do Telegram

1. No Telegram, abra o [@BotFather](https://t.me/BotFather) e envie `/newbot`.
2. Informe um nome e um username terminado em `bot`.
3. Copie o token recebido.
4. No n8n, vá em **Credentials** → **New** → **Telegram API**.
5. Cole o token e salve. Dê um nome à credencial, por exemplo `Telegram account`.
6. Abra os nós **Telegram Trigger**, **Enviar sucesso Telegram** e **Enviar erro Telegram** e selecione essa credencial em cada um.

O token nunca vai para o JSON exportado. A credencial fica somente na sua instância do n8n.

---

## 9. Configurar a OpenWeather

A OpenWeather não usa credencial no n8n. A chave é lida da variável de ambiente pela expressão do parâmetro `appid`:

```
={{ $env.OPENWEATHER_API_KEY }}
```

Parâmetros enviados ao endpoint `https://api.openweathermap.org/data/2.5/weather`:

| Parâmetro | Valor | Função |
|---|---|---|
| `q` | `={{ $json.queue }}` | Cidade normalizada, no formato `cidade,uf,br` |
| `units` | `metric` | Temperatura em graus Celsius |
| `lang` | `pt_br` | Descrições em português |
| `appid` | `={{ $env.OPENWEATHER_API_KEY }}` | Chave da API |

---

## 10. Gemini (opcional)

### Onde fica no fluxo

O bloco fica depois de **Extrair temperatura**:

```
Extrair temperatura → Usar Gemini? ─┬─ true  → Preparar prompt → Gemini → Validar Gemini → Enviar sucesso Telegram
                                    └─ false → Enviar sucesso Telegram
```

| Nó | Tipo | Função |
|---|---|---|
| **Usar Gemini?** | IF | Verifica se `GEMINI_API_KEY` está definida (`!!$env.GEMINI_API_KEY`, operador *is true*) |
| **Preparar prompt** | Code | Monta o corpo da requisição, com `temperature: 0.2` e pedido de resposta em JSON |
| **Gemini** | HTTP Request | Chama o modelo com timeout de 10000 ms. Erros não interrompem o fluxo (`continueRegularOutput`) |
| **Validar Gemini** | Code | Aceita a dica só se for válida. Caso contrário, envia somente a mensagem obrigatória |

### Como ativar

1. Adicione a linha abaixo ao `.env`, sem aspas e sem espaços ao redor do `=`:

   ```
   GEMINI_API_KEY=sua-chave
   ```

2. Recrie os serviços:

   ```bash
   docker compose up -d --force-recreate n8n-editor n8n-worker
   ```

3. Confirme que a variável chegou ao container, sem exibir o valor:

   ```bash
   docker exec n8n-ftr sh -c 'test -n "$GEMINI_API_KEY" && echo definida || echo ausente'
   ```

### Como desativar

Deixe `GEMINI_API_KEY` vazia ou remova a linha do `.env`, e recrie os serviços. O nó **Usar Gemini?** passa a sair pela saída `false`, e a mensagem obrigatória é enviada diretamente.

### Comportamento por cenário

| Cenário | Resultado no chat |
|---|---|
| Chave válida e modelo disponível | Mensagem obrigatória, seguida da dica |
| Chave ausente | Somente a mensagem obrigatória |
| Erro da API (400, 403, 404 ou 429) | Somente a mensagem obrigatória |
| Timeout acima de 10 s | Somente a mensagem obrigatória |
| Dica inválida (com números, vazia ou acima de 120 caracteres) | Somente a mensagem obrigatória |

### Regras da dica

A dica é validada em **Validar Gemini**. Ela é aceita somente quando:

- o JSON retornado tem `ok: true`;
- a dica não está vazia e tem até 120 caracteres;
- a dica não contém dígitos.

Assim, a IA nunca altera a frase obrigatória com números, nome da cidade ou temperatura.

### Modelo utilizado

- **Modelo configurado:** `gemini-3.5-flash-lite`, no nó **Gemini**, com a chave enviada pelo cabeçalho `x-goog-api-key`.
- **Modelo validado no teste:** `gemini-3.5-flash-lite`
- **Data do teste:** `30/11-02/12/26`

Os modelos mudam de disponibilidade com o tempo. Para listar os modelos que a sua chave acessa, sem expor a chave no histórico, execute:

```bash
curl -s "https://generativelanguage.googleapis.com/v1beta/models?pageSize=1000" \
  -H "x-goog-api-key: $GEMINI_API_KEY" | grep '"name"'
```

Escolha um modelo cujo `supportedGenerationMethods` inclua `generateContent` e atualize a URL do nó **Gemini**.

### Timeout

O nó **Gemini** tem timeout de 10000 ms, em **Options**. Ele evita que uma API lenta mantenha a execução presa.

---

## 11. Publicar e executar

1. Salve o workflow com `Ctrl+S`.
2. Clique em **Publish** e informe uma descrição da versão.
3. Feche o editor.
4. Envie uma cidade ao bot pelo Telegram.

**Importante:** o teste só vale com o workflow publicado e o editor fechado. Os testes feitos no editor usam o webhook de teste e não comprovam a publicação.

Para o bot funcionar, estes itens precisam estar verdadeiros ao mesmo tempo:

- Os containers estão `running`.
- O túnel do ngrok está online em `http://localhost:4040`.
- `WEBHOOK_URL` tem o mesmo domínio de `NGROK_DOMAIN`.
- O workflow está publicado.
- Só uma instância usa o token do bot, porque o Telegram aceita um único webhook por bot.
- O computador está ligado e o Docker iniciou com o sistema.

---

## 12. Como testar

Teste com o workflow publicado. Os resultados abaixo são os esperados pelo fluxo:

| Entrada enviada ao bot | Resultado esperado |
|---|---|
| `São Paulo, SP` | 🌤️ A temperatura em São Paulo é de XX°C. (com dica, se o Gemini estiver ativo) |
| `Belo Horizonte , MG , BR` | 🌤️ A temperatura em Belo Horizonte é de XX°C. (entrada normalizada) |
| `Curitiba,PR` | 🌤️ A temperatura em Curitiba é de XX°C. (`br` acrescentado automaticamente) |
| `ola` | ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR). |
| `oi` | ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR). |
| `Londres,UK` | ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR). |
| `cidadeinexistente,SP` | ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR). |
| Figurinha ou áudio | ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR). |
| `Tocantins, RN, BR` | Temperatura de Tocantins (limitação documentada na seção 14) |

**Testes de fallback**, que a avaliação automática usa:

1. Remova `GEMINI_API_KEY` do `.env` e recrie os serviços.
2. Envie `São Paulo, SP`.
3. Esperado: somente a linha 🌤️, sem dica. No **Executions**, o nó **Usar Gemini?** deve sair pela saída `false`.

Com uma chave inválida, o resultado esperado é o mesmo: somente a mensagem obrigatória, com o nó **Gemini** sinalizando erro e o fluxo seguindo para **Validar Gemini**.

---

## 13. Regras de validação

A validação acontece em duas etapas.

**Entrada (nós antes da chamada):**

- **Tem texto?** descarta mensagens sem texto, como figurinhas e áudios, e envia o erro.
- **Normalizar queue** remove espaços extras, remove acentos, converte para minúsculas e acrescenta `br` quando a entrada tem apenas `Cidade,UF`.

**Resposta (nó Validar resposta, depois da chamada):**

A condição é uma única expressão booleana. Todas as partes precisam ser verdadeiras para o fluxo seguir com sucesso:

| Parte | Garante |
|---|---|
| `Number($json.cod) === 200` | A OpenWeather respondeu com sucesso |
| `typeof $json.main?.temp === 'number'` | A temperatura existe e é numérica |
| `$json.sys?.country === 'BR'` | A cidade encontrada é do Brasil |
| Formato com três partes e `br` no fim | A entrada seguiu o formato `Cidade,UF,BR` |

Qualquer falha leva à saída `false`, que envia a mensagem de erro.

---

## 14. Limitações conhecidas

- **O estado (UF) não é validado.** O endpoint de clima não retorna o estado de forma confiável. Por isso, `Tocantins, RN, BR` é aceito e retorna a temperatura de Tocantins. O bot valida formato, país e existência da cidade, mas não confere se o UF informado corresponde à cidade encontrada.
- **Entradas inválidas consomem uma chamada à OpenWeather.** A validação de formato acontece depois da consulta. Assim, `ola` e `sao paulo` chegam à API antes de serem recusados. Isso consome a cota gratuita, mas não altera o resultado para o usuário.
- **A dica do Gemini não é determinística.** A mensagem obrigatória é sempre a mesma, mas a dica muda a cada execução.
- **Disponibilidade do Gemini.** Modelos podem sair do ar (404) ou ter cota esgotada (429). Nesses casos, o fallback mantém o bot funcionando.
- **Dependência da máquina.** O bot depende de o computador, o Docker e o ngrok estarem em execução.

---

## 15. Decisões técnicas

- **Chave da saída do Gemini é `dica`**, e não `message`. O enunciado usa `{"message":"...","ok":true}` como exemplo. A mensagem obrigatória é montada pelo código, e a IA só acrescenta a dica. Assim, a IA nunca altera a frase exigida.
- **`N8N_BLOCK_ENV_ACCESS_IN_NODE=false`** permite que os nós leiam variáveis com `$env`. Sem essa configuração, a OpenWeather e o Gemini não recebem suas chaves.
- **`continueErrorOutput` na OpenWeather e `continueRegularOutput` no Gemini** impedem que falhas externas interrompam o fluxo. O tratamento é feito pela lógica do workflow.
- **`appendAttribution: false`** nos nós Telegram remove a assinatura automática do n8n.
- **Validação em uma expressão só.** A regra inteira fica em um único lugar, sem depender de conversão automática de tipos.
- **Modo queue** (Redis e worker) separa a recepção das mensagens da execução dos workflows.
- **Versão do n8n fixada em `2.49.8`**, no `docker-compose.yml`, para reprodução do ambiente.

---

## 16. Segurança

- O `.env` está no `.gitignore` e não é versionado.
- O JSON exportado não contém tokens, chaves nem chat ids. Os IDs de credencial que aparecem no arquivo são referências internas do n8n, e não expõem segredos.
- O `docker-compose.yml` contém somente referências `${VARIAVEL}`, sem valores.
- **Domínio do ngrok:** o serviço encaminha o domínio para o editor do n8n inteiro, e não só para o webhook. Por isso, use uma senha forte na conta de proprietário do n8n e não compartilhe o acesso ao editor.
- Se alguma chave tiver aparecido em print, terminal ou URL, revogue-a e gere outra.

Verificação recomendada antes de publicar o repositório:

```bash
grep -rnE "[0-9]{8,}:[A-Za-z0-9_-]{30,}|AIza[0-9A-Za-z_-]{20,}" --exclude-dir=.git --exclude=.env .
```

O comando não deve retornar nenhuma linha.

---

## 17. Solução de problemas

| Sintoma | Causa provável | Ação |
|---|---|---|
| O bot não responde | Workflow não publicado, ngrok fora do ar ou `WEBHOOK_URL` diferente do domínio | Publicar o workflow, conferir o painel do ngrok e comparar as URLs |
| Erro 401 na OpenWeather | Chave inválida ou ainda não ativada | Conferir a chave no `.env` e aguardar a ativação |
| Erro 400 `API_KEY_INVALID` no Gemini | Chave incorreta, com espaços ou aspas no `.env` | Corrigir o `.env` e recriar os serviços |
| Erro 404 no Gemini | Modelo indisponível | Listar os modelos e atualizar a URL do nó **Gemini** |
| Erro 429 no Gemini | Cota gratuita esgotada | Aguardar. O fallback mantém a mensagem obrigatória |
| `Credential not found` | Credencial do Telegram não associada | Recriar a credencial e associá-la aos três nós Telegram |
| Variável não chega ao n8n | Serviços não recriados | Rodar `docker compose up -d --force-recreate n8n-editor n8n-worker` |
| Mensagem sem o emoji 🌤️ | Versão publicada diferente do JSON final | Comparar o código de **Extrair temperatura** e publicar novamente |