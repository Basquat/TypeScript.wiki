<html><body>
<!--StartFragment-->
<h1>Visão Geral — UJCaps / PsicoGest</h1>
<h2>O que é</h2>
<p>O <strong>PsicoGest</strong> é uma plataforma web de gestão para profissionais de Psicologia. Ela cobre a rotina de consultório (agenda, pacientes, sessões, anotações clínicas e cobrança) e também o lado do cliente, que pode encontrar psicólogos, ver horários livres e pedir atendimento.</p>
<p>O projeto foi feito como atividade AV3 (Projeto Integrador) do curso, com o nome de repositório <strong>UJCaps</strong>. Front-end e back-end são escritos em <strong>TypeScript</strong>.</p>
<h2>Para quem é</h2>
<p>Existem três perfis de usuário, cada um com sua própria área:</p>
<div class="md-table" role="group" aria-label="Table" tabindex="0">
Perfil | O que faz no sistema
-- | --
Administrador | Gerencia usuários (ativar, bloquear, inativar, definir perfil), cadastra pacientes, vincula pacientes a psicólogos e consulta a auditoria.
Psicólogo | Acompanha o painel do dia, a agenda semanal/mensal, os pacientes, as sessões, as anotações criptografadas, o perfil profissional e as solicitações de horário.
Cliente | Procura psicólogos por nome ou área, vê horários realmente livres, pede um horário e acompanha as próprias consultas.


</div>
<h2>Estrutura do repositório</h2>
<pre><code>psicogest.sql   Banco MySQL: estrutura e dados fictícios de demonstração
backend/        API Express + TypeScript (rotas, regras, autenticação, testes)
frontend/       Interface React + TypeScript (telas de admin, psicólogo e cliente)
docs/           Documentação completa em Markdown (espelhada na Wiki do GitHub)
.github/        Workflow de integração contínua (ci.yml)
</code></pre>
<p>O repositório é um <strong>monorepo com workspaces do npm</strong>: <code>backend</code> e <code>frontend</code> são instalados com um único <code>npm install</code> na raiz.</p>
<h2>Destaques técnicos</h2>
<ul>
<li><strong>Autorização no back-end.</strong> Cada grupo de rotas exige login e um perfil específico. Esconder telas no front é só conforto de uso; a segurança fica na API.</li>
<li><strong>Sessão revalidada a cada requisição.</strong> O JWT (válido por 8 horas) só identifica o usuário. Perfil e situação são relidos do banco, então bloquear uma conta tem efeito imediato.</li>
<li><strong>Anotações clínicas criptografadas</strong> com AES-256-GCM e nunca gravadas em log.</li>
<li><strong>Auditoria somente-inserção.</strong> A tabela <code>logs_acoes</code> tem triggers que impedem UPDATE e DELETE.</li>
<li><strong>Validação de entrada com Zod</strong> e limite de tentativas no login.</li>
<li><strong>Inovação: agenda com confirmação.</strong> O cliente pede um horário livre, o psicólogo confirma ou recusa, e a confirmação cria vínculo e sessão numa única transação.</li>
</ul>
<h2>Como rodar (resumo)</h2>
<ol>
<li>Importar <code>psicogest.sql</code> no MySQL.</li>
<li>Copiar <code>backend/.env.example</code> para <code>backend/.env</code> e preencher <code>DB_PASSWORD</code>.</li>
<li>Na raiz: <code>npm install</code> e depois <code>npm run dev</code>.</li>
<li>Abrir http://localhost:5173. A API fica em http://localhost:3333.</li>
</ol>
<p>O passo a passo completo, com os problemas comuns, está em <a href="https://0d9e8d30-9eab-4d5c-9306-7a85346d4ff6.frame.claudeusercontent.com/_f/1796171057-549c/02-Instalacao.md">Instalação</a> (próxima página da wiki).</p>
<h2>Próximas páginas</h2>
<ol>
<li>Instalação e configuração</li>
<li>Arquitetura</li>
<li>Banco de dados</li>
<li>API</li>
<li>Front-end e telas</li>
<li>Testes e qualidade</li>
<li>Troubleshooting e contribuição</li>
</ol>

<!--EndFragment-->
</body>
</html>Visão Geral — UJCaps / PsicoGest
O que é

O PsicoGest é uma plataforma web de gestão para profissionais de Psicologia. Ela cobre a rotina de consultório (agenda, pacientes, sessões, anotações clínicas e cobrança) e também o lado do cliente, que pode encontrar psicólogos, ver horários livres e pedir atendimento.

O projeto foi feito como atividade AV3 (Projeto Integrador) do curso, com o nome de repositório UJCaps. Front-end e back-end são escritos em TypeScript.
Para quem é

Existem três perfis de usuário, cada um com sua própria área:
Perfil 	O que faz no sistema
Administrador 	Gerencia usuários (ativar, bloquear, inativar, definir perfil), cadastra pacientes, vincula pacientes a psicólogos e consulta a auditoria.
Psicólogo 	Acompanha o painel do dia, a agenda semanal/mensal, os pacientes, as sessões, as anotações criptografadas, o perfil profissional e as solicitações de horário.
Cliente 	Procura psicólogos por nome ou área, vê horários realmente livres, pede um horário e acompanha as próprias consultas.
Stack
Camada 	Tecnologias
Banco de dados 	MySQL 8 (script psicogest.sql)
API 	Node.js 22/24, Express 5, mysql2, Zod, JWT, bcrypt, helmet
Web 	React 18, React Router 7, Vite 7
Testes e CI 	Testes de integração da API, typecheck, build e GitHub Actions com MySQL 8.4
Estrutura do repositório

psicogest.sql   Banco MySQL: estrutura e dados fictícios de demonstração
backend/        API Express + TypeScript (rotas, regras, autenticação, testes)
frontend/       Interface React + TypeScript (telas de admin, psicólogo e cliente)
docs/           Documentação completa em Markdown (espelhada na Wiki do GitHub)
.github/        Workflow de integração contínua (ci.yml)

O repositório é um monorepo com workspaces do npm: backend e frontend são instalados com um único npm install na raiz.
Destaques técnicos

    Autorização no back-end. Cada grupo de rotas exige login e um perfil específico. Esconder telas no front é só conforto de uso; a segurança fica na API.
    Sessão revalidada a cada requisição. O JWT (válido por 8 horas) só identifica o usuário. Perfil e situação são relidos do banco, então bloquear uma conta tem efeito imediato.
    Anotações clínicas criptografadas com AES-256-GCM e nunca gravadas em log.
    Auditoria somente-inserção. A tabela logs_acoes tem triggers que impedem UPDATE e DELETE.
    Validação de entrada com Zod e limite de tentativas no login.
    Inovação: agenda com confirmação. O cliente pede um horário livre, o psicólogo confirma ou recusa, e a confirmação cria vínculo e sessão numa única transação.

Como rodar (resumo)

    Importar psicogest.sql no MySQL.
    Copiar backend/.env.example para backend/.env e preencher DB_PASSWORD.
    Na raiz: npm install e depois npm run dev.
    Abrir http://localhost:5173. A API fica em http://localhost:3333.

O passo a passo completo, com os problemas comuns, está em [Instalação](https://0d9e8d30-9eab-4d5c-9306-7a85346d4ff6.frame.claudeusercontent.com/_f/1796171057-549c/02-Instalacao.md) (próxima página da wiki).
Próximas páginas

    Instalação e configuração
    Arquitetura
    Banco de dados
    API
    Front-end e telas
    Testes e qualidade
    Troubleshooting e contribuição