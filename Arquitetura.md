<html><body>
<!--StartFragment-->
<h1>Arquitetura</h1>
<p>Esta página descreve como o PsicoGest é organizado por dentro: as camadas, o fluxo de uma requisição, a autenticação e as decisões de projeto mais importantes.</p>
<h2>Visão em camadas</h2>
<pre><code>┌──────────────────────────────┐        HTTP/JSON         ┌──────────────────────────────┐        SQL         ┌───────────┐
│  Front-end (React + Vite)    │ ───────────────────────▶ │  API (Express 5 + TypeScript)│ ─────────────────▶ │  MySQL 8  │
│  frontend/src                │   /api/* + Bearer JWT    │  backend/src                 │   mysql2 (pool)    │ psicogest │
│  pages · components · api.ts │ ◀─────────────────────── │  routes · regras · auditoria │ ◀───────────────── │           │
└──────────────────────────────┘                          └──────────────────────────────┘                    └───────────┘
</code></pre>
<p>Em desenvolvimento, o Vite (porta 5173) serve o front-end e encaminha as chamadas <code>/api</code> para a API (porta 3333). Em produção, a própria API serve os arquivos compilados do front-end a partir de <code>frontend/dist</code>.</p>
<h2>Estrutura do back-end</h2>
<pre><code>backend/src/
├── index.ts          Ponto de entrada: abre o banco e sobe o servidor
├── app.ts            Monta o Express: middlewares, rotas e tratamento de erros
├── config.ts         Lê o ambiente (.env) e valida chaves obrigatórias
├── db.ts             Pool do mysql2 e helpers (all, one, run, tx)
├── http.ts           HttpError: erro com status HTTP
├── users.ts          Regras de usuário: cadastro, perfis e validação com Zod
├── profile.ts        Perfil profissional do psicólogo
├── audit.ts          registrarLog: grava em logs_acoes
├── crypto.ts         AES-256-GCM para as anotações clínicas
├── middleware/auth.ts  requireAuth (JWT) e requireRole (perfil)
└── routes/
    ├── auth.ts       Login, cadastro e /me
    ├── patients.ts   Pacientes do psicólogo
    ├── sessions.ts   Agenda e sessões (inclui conflito de horário)
    ├── summary.ts    Indicadores do painel do dia
    ├── profile.ts    Perfil e formação
    ├── requests.ts   Solicitações (psicólogo) e área do cliente
    ├── admin.ts      Administração de usuários e pacientes
    └── logs.ts       Consulta de auditoria
</code></pre>
<h2>Estrutura do front-end</h2>
<pre><code>frontend/src/
├── main.tsx          Ponto de entrada do React
├── App.tsx           Define as rotas de acordo com o perfil logado
├── auth.tsx          Contexto de autenticação (login, logout, usuário atual)
├── api.ts            Cliente HTTP: adiciona o token e converte erros em ApiError
├── types.ts          Tipos compartilhados das respostas da API
├── utils.ts          Formatação de datas, moeda e textos
├── components/       Peças reutilizáveis (Modal, StatusPill, SessionForm, PatientForm…)
└── pages/            Uma página por tela (Today, Agenda, Patients, AdminUsers…)
</code></pre>
<p>O roteamento depende do perfil. Um administrador vê a visão geral, usuários, pacientes e auditoria. Um psicólogo vê a agenda, os pacientes, as solicitações e o perfil. Um cliente vê a busca de psicólogos e as próprias consultas. Essa separação é só de interface: a autorização real acontece na API.</p>
<h2>Fluxo de uma requisição</h2>
<p>Exemplo: o psicólogo abre a lista de pacientes.</p>
<ol>
<li>A página <code>Patients.tsx</code> chama uma função de <code>api.ts</code>, que envia <code>GET /api/patients</code> com o cabeçalho <code>Authorization: Bearer &lt;token&gt;</code>.</li>
<li>A API recebe a requisição em <code>app.ts</code>, que aplica <code>helmet</code>, <code>cors</code> e o parser JSON com limite de 200 KB.</li>
<li>O router <code>/api/patients</code> passa primeiro por <code>requireAuth</code>, que valida o JWT e recarrega o usuário do banco. Depois, <code>requireRole("psicologo")</code> confere o perfil.</li>
<li>A rota executa a consulta SQL com <code>all()</code> ou <code>one()</code> de <code>db.ts</code>. Toda consulta usa parâmetros, nunca concatenação de texto.</li>
<li>A resposta sai em JSON. Se algo falhar, o tratador de erros de <code>app.ts</code> converte a exceção em um status apropriado: erro de validação do Zod vira 400, <code>HttpError</code> vira o status indicado e qualquer outra falha vira 500 sem vazar detalhes.</li>
</ol>
<h2>Autenticação e autorização</h2>
<p>Há duas camadas de proteção:</p>
<ul>
<li><strong>Autenticação.</strong> No login, a API gera um JWT assinado com HS256 e válido por 8 horas. O token guarda apenas o id do usuário no campo <code>sub</code>.</li>
<li><strong>Revalidação a cada requisição.</strong> <code>requireAuth</code> não confia no que está dentro do token. A cada chamada, ele busca o usuário no banco e confere a situação (<code>ativo</code>) e o perfil atual. Por isso, bloquear ou inativar uma conta tem efeito imediato, mesmo com um token ainda válido.</li>
</ul>
<p>Depois disso, <code>requireRole</code> garante que a rota só seja usada pelo perfil certo. Além disso, cada consulta filtra pelo dono dos dados: um psicólogo só acessa pacientes e sessões vinculados ao próprio <code>psicologo_id</code>. O teste "outro psicólogo, sem vínculo, não enxerga nem altera dados alheios" cobre esse caso.</p>
<h2>Decisões de projeto</h2>
<p><strong>Validação de entrada com Zod.</strong> Cada rota declara um schema. Dados inválidos são rejeitados antes de chegar ao banco, e a mensagem de erro vem em português.</p>
<p><strong>Anotações clínicas criptografadas.</strong> O texto das anotações de sessão é criptografado com AES-256-GCM antes de ir para o banco, e a chave vem de <code>NOTES_KEY</code>. O formato guardado é <code>iv.tag.dados</code>, em base64. Como o GCM autentica o conteúdo, qualquer alteração no valor gravado é detectada na leitura.</p>
<p><strong>Auditoria somente-inserção.</strong> Ações relevantes passam por <code>registrarLog</code>, que grava em <code>logs_acoes</code>. O banco impede UPDATE e DELETE nessa tabela por meio de triggers. O código de log nunca recebe conteúdo clínico.</p>
<p><strong>Operação atômica na confirmação de solicitações.</strong> Quando o psicólogo aceita um pedido de horário, a API executa em uma única transação: cria ou reativa o vínculo, cria a sessão, marca a solicitação como aceita e grava os dois registros de auditoria. Se qualquer passo falhar, nada é gravado.</p>
<p><strong>Detecção de conflito de horário.</strong> Antes de criar uma sessão, <code>findConflict</code> verifica se existe outra sessão do mesmo psicólogo no intervalo. Assim, dois clientes não conseguem marcar o mesmo horário.</p>
<p><strong>Consistência de datas.</strong> O pool do banco usa UTC em todas as conexões, e as colunas <code>DATE</code> voltam como texto no formato <code>AAAA-MM-DD</code>. Isso evita diferenças de fuso horário entre o servidor e o banco.</p>
<h2>Dependências principais</h2>
<div class="md-table" role="group" aria-label="Table" tabindex="0">
Pacote | Papel
-- | --
express 5 | Servidor HTTP e roteamento. Erros de rotas assíncronas chegam ao tratador sem try/catch extra.
mysql2 | Driver do MySQL com pool e parâmetros nomeados.
zod | Validação de entrada e tipos.
jsonwebtoken | Emissão e verificação de JWT.
bcryptjs | Hash das senhas.
helmet e cors | Cabeçalhos de segurança e controle de origem.
express-rate-limit | Limite de tentativas no login e no cadastro.
react 18, react-router 7, vite 7 | Interface e navegação.


</div>
<hr>
<p>Página anterior: <a href="https://dd82b196-9d36-4fd8-ba41-e10710923c0b.frame.claudeusercontent.com/_f/1796171596-1d38/02-Instalacao.md">Instalação</a> · Próxima página: <a href="https://dd82b196-9d36-4fd8-ba41-e10710923c0b.frame.claudeusercontent.com/_f/1796171596-1d38/04-Banco-de-Dados.md">Banco de Dados</a></p>

<!--EndFragment-->
</body>
</html>Arquitetura

Esta página descreve como o PsicoGest é organizado por dentro: as camadas, o fluxo de uma requisição, a autenticação e as decisões de projeto mais importantes.
Visão em camadas

┌──────────────────────────────┐        HTTP/JSON         ┌──────────────────────────────┐        SQL         ┌───────────┐
│  Front-end (React + Vite)    │ ───────────────────────▶ │  API (Express 5 + TypeScript)│ ─────────────────▶ │  MySQL 8  │
│  frontend/src                │   /api/* + Bearer JWT    │  backend/src                 │   mysql2 (pool)    │ psicogest │
│  pages · components · api.ts │ ◀─────────────────────── │  routes · regras · auditoria │ ◀───────────────── │           │
└──────────────────────────────┘                          └──────────────────────────────┘                    └───────────┘

Em desenvolvimento, o Vite (porta 5173) serve o front-end e encaminha as chamadas /api para a API (porta 3333). Em produção, a própria API serve os arquivos compilados do front-end a partir de frontend/dist.
Estrutura do back-end

backend/src/
├── index.ts          Ponto de entrada: abre o banco e sobe o servidor
├── app.ts            Monta o Express: middlewares, rotas e tratamento de erros
├── config.ts         Lê o ambiente (.env) e valida chaves obrigatórias
├── db.ts             Pool do mysql2 e helpers (all, one, run, tx)
├── http.ts           HttpError: erro com status HTTP
├── users.ts          Regras de usuário: cadastro, perfis e validação com Zod
├── profile.ts        Perfil profissional do psicólogo
├── audit.ts          registrarLog: grava em logs_acoes
├── crypto.ts         AES-256-GCM para as anotações clínicas
├── middleware/auth.ts  requireAuth (JWT) e requireRole (perfil)
└── routes/
    ├── auth.ts       Login, cadastro e /me
    ├── patients.ts   Pacientes do psicólogo
    ├── sessions.ts   Agenda e sessões (inclui conflito de horário)
    ├── summary.ts    Indicadores do painel do dia
    ├── profile.ts    Perfil e formação
    ├── requests.ts   Solicitações (psicólogo) e área do cliente
    ├── admin.ts      Administração de usuários e pacientes
    └── logs.ts       Consulta de auditoria

Estrutura do front-end

frontend/src/
├── main.tsx          Ponto de entrada do React
├── App.tsx           Define as rotas de acordo com o perfil logado
├── auth.tsx          Contexto de autenticação (login, logout, usuário atual)
├── api.ts            Cliente HTTP: adiciona o token e converte erros em ApiError
├── types.ts          Tipos compartilhados das respostas da API
├── utils.ts          Formatação de datas, moeda e textos
├── components/       Peças reutilizáveis (Modal, StatusPill, SessionForm, PatientForm…)
└── pages/            Uma página por tela (Today, Agenda, Patients, AdminUsers…)

O roteamento depende do perfil. Um administrador vê a visão geral, usuários, pacientes e auditoria. Um psicólogo vê a agenda, os pacientes, as solicitações e o perfil. Um cliente vê a busca de psicólogos e as próprias consultas. Essa separação é só de interface: a autorização real acontece na API.
Fluxo de uma requisição

Exemplo: o psicólogo abre a lista de pacientes.

    A página Patients.tsx chama uma função de api.ts, que envia GET /api/patients com o cabeçalho Authorization: Bearer <token>.
    A API recebe a requisição em app.ts, que aplica helmet, cors e o parser JSON com limite de 200 KB.
    O router /api/patients passa primeiro por requireAuth, que valida o JWT e recarrega o usuário do banco. Depois, requireRole("psicologo") confere o perfil.
    A rota executa a consulta SQL com all() ou one() de db.ts. Toda consulta usa parâmetros, nunca concatenação de texto.
    A resposta sai em JSON. Se algo falhar, o tratador de erros de app.ts converte a exceção em um status apropriado: erro de validação do Zod vira 400, HttpError vira o status indicado e qualquer outra falha vira 500 sem vazar detalhes.

Autenticação e autorização

Há duas camadas de proteção:

    Autenticação. No login, a API gera um JWT assinado com HS256 e válido por 8 horas. O token guarda apenas o id do usuário no campo sub.
    Revalidação a cada requisição. requireAuth não confia no que está dentro do token. A cada chamada, ele busca o usuário no banco e confere a situação (ativo) e o perfil atual. Por isso, bloquear ou inativar uma conta tem efeito imediato, mesmo com um token ainda válido.

Depois disso, requireRole garante que a rota só seja usada pelo perfil certo. Além disso, cada consulta filtra pelo dono dos dados: um psicólogo só acessa pacientes e sessões vinculados ao próprio psicologo_id. O teste "outro psicólogo, sem vínculo, não enxerga nem altera dados alheios" cobre esse caso.
Decisões de projeto

Validação de entrada com Zod. Cada rota declara um schema. Dados inválidos são rejeitados antes de chegar ao banco, e a mensagem de erro vem em português.

Anotações clínicas criptografadas. O texto das anotações de sessão é criptografado com AES-256-GCM antes de ir para o banco, e a chave vem de NOTES_KEY. O formato guardado é iv.tag.dados, em base64. Como o GCM autentica o conteúdo, qualquer alteração no valor gravado é detectada na leitura.

Auditoria somente-inserção. Ações relevantes passam por registrarLog, que grava em logs_acoes. O banco impede UPDATE e DELETE nessa tabela por meio de triggers. O código de log nunca recebe conteúdo clínico.

Operação atômica na confirmação de solicitações. Quando o psicólogo aceita um pedido de horário, a API executa em uma única transação: cria ou reativa o vínculo, cria a sessão, marca a solicitação como aceita e grava os dois registros de auditoria. Se qualquer passo falhar, nada é gravado.

Detecção de conflito de horário. Antes de criar uma sessão, findConflict verifica se existe outra sessão do mesmo psicólogo no intervalo. Assim, dois clientes não conseguem marcar o mesmo horário.

Consistência de datas. O pool do banco usa UTC em todas as conexões, e as colunas DATE voltam como texto no formato AAAA-MM-DD. Isso evita diferenças de fuso horário entre o servidor e o banco.
Dependências principais
Pacote 	Papel
express 5 	Servidor HTTP e roteamento. Erros de rotas assíncronas chegam ao tratador sem try/catch extra.
mysql2 	Driver do MySQL com pool e parâmetros nomeados.
zod 	Validação de entrada e tipos.
jsonwebtoken 	Emissão e verificação de JWT.
bcryptjs 	Hash das senhas.
helmet e cors 	Cabeçalhos de segurança e controle de origem.
express-rate-limit 	Limite de tentativas no login e no cadastro.
react 18, react-router 7, vite 7 	Interface e navegação.

Página anterior: [Instalação](https://dd82b196-9d36-4fd8-ba41-e10710923c0b.frame.claudeusercontent.com/_f/1796171596-1d38/02-Instalacao.md) · Próxima página: [Banco de Dados](https://dd82b196-9d36-4fd8-ba41-e10710923c0b.frame.claudeusercontent.com/_f/1796171596-1d38/04-Banco-de-Dados.md)