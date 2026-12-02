<html><body>
<!--StartFragment-->
<h1>API</h1>
<p>A API é uma aplicação Express 5 que responde em JSON. Todas as rotas começam com <code>/api</code>. Em desenvolvimento, ela roda em <code>http://localhost:3333</code>.</p>
<h2>Convenções gerais</h2>
<p><strong>Autenticação.</strong> Exceto no login, no cadastro e no health check, toda rota exige o cabeçalho:</p>
<pre><code>Authorization: Bearer &lt;token&gt;
</code></pre>
<p>O token é obtido no login ou no cadastro e vale por 8 horas. Depois disso, a API responde 401 e o usuário precisa entrar de novo.</p>
<p><strong>Formato de erro.</strong> Toda falha responde com um corpo no formato:</p>
<pre><code class="language-json">{ "error": "Mensagem legível para o usuário." }
</code></pre>
<div class="md-table" role="group" aria-label="Table" tabindex="0">
Status | Quando acontece
-- | --
400 | Dados inválidos ou JSON malformado. A mensagem aponta o problema.
401 | Token ausente, inválido, expirado, ou conta não encontrada.
403 | Conta inativa ou bloqueada, ou perfil sem permissão para a rota.
404 | Recurso não existe ou não pertence ao usuário logado.
409 | Conflito de regra de negócio, como horário ocupado ou solicitação já respondida.
429 | Muitas tentativas de login ou cadastro em pouco tempo.
500 | Erro interno. A resposta é genérica e o detalhe vai para o log do servidor.


</div>
<p>Ações registradas incluem <code>login</code>, <code>login_falhou</code>, <code>sessao_agendada</code>, <code>solicitacao_aceita</code>, <code>solicitacao_recusada</code> e <code>solicitacao_cancelada</code>. O registro guarda autor, ação, entidade, identificador e data. Nunca guarda conteúdo clínico.</p>
<h2>Exemplo completo com curl</h2>
<pre><code class="language-bash"># 1. Entrar e guardar o token
TOKEN=$(curl -s -X POST http://localhost:3333/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"psicologo@demo.com","password":"psicologo123"}' | node -pe "JSON.parse(require('fs').readFileSync(0)).token")

# 2. Listar pacientes
curl -s http://localhost:3333/api/patients -H "Authorization: Bearer $TOKEN"

# 3. Buscar um paciente pelo nome
curl -s "http://localhost:3333/api/patients?q=lucia" -H "Authorization: Bearer $TOKEN"
</code></pre>
<hr>
<p>Página anterior: <a href="https://149b5228-5cc8-45d2-b6b2-0b8a3624ced9.frame.claudeusercontent.com/_f/1796171634-1e1a/04-Banco-de-Dados.md">Banco de Dados</a> · Próxima página: <a href="https://149b5228-5cc8-45d2-b6b2-0b8a3624ced9.frame.claudeusercontent.com/_f/1796171634-1e1a/06-Front-end-e-Telas.md">Front-end e Telas</a></p>

<!--EndFragment-->
</body>
</html>API

A API é uma aplicação Express 5 que responde em JSON. Todas as rotas começam com /api. Em desenvolvimento, ela roda em http://localhost:3333.
Convenções gerais

Autenticação. Exceto no login, no cadastro e no health check, toda rota exige o cabeçalho:

Authorization: Bearer <token>

O token é obtido no login ou no cadastro e vale por 8 horas. Depois disso, a API responde 401 e o usuário precisa entrar de novo.

Formato de erro. Toda falha responde com um corpo no formato:

{ "error": "Mensagem legível para o usuário." }

Status 	Quando acontece
400 	Dados inválidos ou JSON malformado. A mensagem aponta o problema.
401 	Token ausente, inválido, expirado, ou conta não encontrada.
403 	Conta inativa ou bloqueada, ou perfil sem permissão para a rota.
404 	Recurso não existe ou não pertence ao usuário logado.
409 	Conflito de regra de negócio, como horário ocupado ou solicitação já respondida.
429 	Muitas tentativas de login ou cadastro em pouco tempo.
500 	Erro interno. A resposta é genérica e o detalhe vai para o log do servidor.

Datas. Os horários são enviados em ISO 8601 (por exemplo, 2026-12-10T14:00:00Z). O corpo das requisições tem limite de 200 KB.

Acesso por perfil. Cada grupo de rotas exige um perfil específico. Uma requisição de um perfil para a área de outro recebe 403.
Autenticação
Método 	Rota 	Descrição 	Acesso
POST 	/api/auth/register 	Cadastra um psicólogo ou um cliente. Retorna token e usuário. 	Público
POST 	/api/auth/login 	Entra com e-mail e senha. Retorna token e usuário. 	Público
GET 	/api/auth/me 	Devolve o usuário do token atual. 	Logado
GET 	/api/health 	Verificação de saúde. Retorna {"ok":true}. 	Público

O cadastro público não cria administradores. Os limites de tentativas se aplicam ao login e ao cadastro.

Exemplo de login:

POST /api/auth/login
{ "email": "psicologo@demo.com", "password": "psicologo123" }

Resposta de sucesso:

{
  "token": "eyJhbGciOi...",
  "user": { "id": 2, "nome": "Ana Souza", "perfil": "psicologo", "situacao": "ativo" }
}

Ao entrar com uma conta inativa ou bloqueada, a resposta é 403. Com senha errada, é 401 com a mensagem genérica "E-mail ou senha incorretos.", e a tentativa fica registrada na auditoria.
Área do psicólogo

Todas as rotas abaixo exigem perfil psicologo.
Pacientes
Método 	Rota 	Descrição
GET 	/api/patients 	Lista os pacientes do psicólogo. Aceita q para busca por nome e archived=1 para ver os arquivados.
POST 	/api/patients 	Cadastra um paciente já vinculado ao psicólogo.
GET 	/api/patients/:id 	Detalhe do paciente, com o histórico de sessões.
PATCH 	/api/patients/:id 	Atualiza dados. Também arquiva ou reativa o vínculo.

Campos do paciente: name (obrigatório, mínimo de 2 caracteres), birthDate (AAAA-MM-DD), phone e email.
Sessões
Método 	Rota 	Descrição
GET 	/api/sessions 	Lista sessões. Filtros: from, to, patientId e status.
POST 	/api/sessions 	Agenda uma sessão. Com repeatWeeks, cria a mesma hora por N semanas.
GET 	/api/sessions/:id 	Detalhe da sessão, incluindo a anotação já descriptografada.
PATCH 	/api/sessions/:id 	Altera horário, duração, situação, valor, pagamento ou anotação.
DELETE 	/api/sessions/:id 	Remove a sessão. Não é permitido se a sessão tiver anotações.

Exemplo de agendamento semanal:

POST /api/sessions
{
  "patientId": 3,
  "startsAt": "2026-12-10T14:00:00Z",
  "durationMin": 50,
  "feeCents": 18000,
  "repeatWeeks": 4
}

Regras da agenda:

    A duração vai de 10 a 240 minutos, com padrão de 50.
    Sessões do mesmo psicólogo não podem se sobrepor.
    Um agendamento recorrente é tudo ou nada: se uma das semanas colidir, nenhuma sessão é criada.
    A situação aceita agendada, realizada, cancelada e faltou.

Resumo do painel
Método 	Rota 	Descrição
GET 	/api/summary 	Indicadores do painel do dia: sessões na semana, pacientes ativos, valores a receber e comparecimento.
Perfil profissional
Método 	Rota 	Descrição
GET 	/api/profile 	Dados do psicólogo, horários de atendimento e formações.
PUT 	/api/profile 	Atualiza dados profissionais e horários.
POST 	/api/profile/education 	Adiciona um certificado ou curso.
DELETE 	/api/profile/education/:id 	Remove uma formação.
Solicitações recebidas
Método 	Rota 	Descrição
GET 	/api/requests 	Lista os pedidos de horário recebidos.
PATCH 	/api/requests/:id 	Responde ao pedido com action igual a accept ou decline, mais um reply opcional.

Ao aceitar, a API confirma que o horário ainda está livre e que não passou. Depois, cria o vínculo (se não existir), a sessão e os registros de auditoria em uma única transação. Responder a um pedido que já foi respondido retorna 409.
Área do cliente

Todas as rotas abaixo exigem perfil cliente.
Método 	Rota 	Descrição
GET 	/api/client/psychologists 	Catálogo de psicólogos. Aceita busca por nome ou área de atuação.
GET 	/api/client/psychologists/:id 	Perfil público, com formações e horários de atendimento.
GET 	/api/client/sessions 	Consultas do próprio cliente.
GET 	/api/client/requests 	Pedidos enviados pelo cliente.
POST 	/api/client/requests 	Envia um pedido de horário.
PATCH 	/api/client/requests/:id 	Cancela um pedido, desde que ainda esteja pendente.

Exemplo de pedido:

POST /api/client/requests
{
  "psychologistId": 2,
  "startsAt": "2026-12-11T10:00:00Z",
  "message": "Prefiro horários de manhã."
}

Os horários exibidos ao cliente são os que realmente estão livres: a disponibilidade do psicólogo menos as sessões já marcadas e os pedidos pendentes.
Área do administrador

Todas as rotas abaixo exigem perfil admin.
Método 	Rota 	Descrição
GET 	/api/admin/summary 	Totais de usuários, contas por situação e por perfil, e pedidos pendentes.
GET 	/api/admin/users 	Lista todos os usuários.
POST 	/api/admin/users 	Cria um usuário com o perfil escolhido.
PATCH 	/api/admin/users/:id 	Altera nome, perfil ou situação (ativo, inativo ou bloqueado).
GET 	/api/admin/patients 	Lista todos os pacientes da plataforma.
POST 	/api/admin/patients 	Cadastra um paciente e o vincula a um psicólogo.
PATCH 	/api/admin/patients/:id 	Atualiza um paciente.
GET 	/api/admin/logs 	Consulta a auditoria completa.

Regra de segurança: o administrador não altera o próprio perfil nem a própria situação. Assim, não é possível se rebaixar nem se bloquear por engano.
Auditoria
Método 	Rota 	Descrição
GET 	/api/logs 	Histórico de ações. Um psicólogo vê apenas as próprias ações.

Ações registradas incluem login, login_falhou, sessao_agendada, solicitacao_aceita, solicitacao_recusada e solicitacao_cancelada. O registro guarda autor, ação, entidade, identificador e data. Nunca guarda conteúdo clínico.
Exemplo completo com curl

# 1. Entrar e guardar o token
TOKEN=$(curl -s -X POST http://localhost:3333/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"psicologo@demo.com","password":"psicologo123"}' | node -pe "JSON.parse(require('fs').readFileSync(0)).token")

# 2. Listar pacientes
curl -s http://localhost:3333/api/patients -H "Authorization: Bearer $TOKEN"

# 3. Buscar um paciente pelo nome
curl -s "http://localhost:3333/api/patients?q=lucia" -H "Authorization: Bearer $TOKEN"

Página anterior: [Banco de Dados](https://149b5228-5cc8-45d2-b6b2-0b8a3624ced9.frame.claudeusercontent.com/_f/1796171634-1e1a/04-Banco-de-Dados.md) · Próxima página: [Front-end e Telas](https://149b5228-5cc8-45d2-b6b2-0b8a3624ced9.frame.claudeusercontent.com/_f/1796171634-1e1a/06-Front-end-e-Telas.md)