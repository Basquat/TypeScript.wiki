<html><body>
<!--StartFragment-->
<h1>Testes e Qualidade</h1>
<p>O projeto tem testes de integração para a API, verificação de tipos no back-end e no front-end, e um pipeline de integração contínua no GitHub Actions. Esta página explica o que é testado, como rodar e o que o CI confere a cada alteração.</p>
<h2>Resumo</h2>
<div class="md-table" role="group" aria-label="Table" tabindex="0">
Verificação | Comando | Onde roda
-- | -- | --
Testes de integração da API (21 testes) | npm test | Local e CI
Tipos do back-end | npm run typecheck -w backend | Local e CI
Tipos do front-end | npm run typecheck -w frontend | Local e CI
Build de produção | npm run build | Local e CI


</div>
<h3>Como rodar</h3>
<p>Na raiz do projeto:</p>
<pre><code class="language-bash">npm test
</code></pre>
<p>O resultado esperado é <code>21</code> testes, todos passando. Para rodar só o back-end:</p>
<pre><code class="language-bash">npm test -w backend
</code></pre>
<h3>Pré-requisitos dos testes</h3>
<ul>
<li>O MySQL precisa estar no ar, com o usuário e a senha definidos em <code>backend/.env</code>.</li>
<li>O usuário precisa ter permissão para criar e apagar bancos, já que o teste recria <code>psicogest_test</code> a cada execução.</li>
<li>O arquivo <code>psicogest.sql</code> precisa estar na raiz do repositório.</li>
</ul>
<h2>Verificação de tipos</h2>
<p>O TypeScript roda em modo estrito, sem gerar arquivos (<code>tsc --noEmit</code>), tanto no back-end quanto no front-end. Ela pega erros como:</p>
<ul>
<li>campos da API que não existem no tipo esperado pelo front-end;</li>
<li>parâmetros de funções com tipos incompatíveis;</li>
<li>valores que podem ser <code>null</code> ou <code>undefined</code> usados sem verificação.</li>
</ul>
<p>Como o front-end e o back-end compartilham a mesma linguagem, uma mudança de contrato da API costuma aparecer já no typecheck.</p>
<h2>Integração contínua</h2>
<p>O arquivo <code>.github/workflows/ci.yml</code> roda a cada <code>push</code> na branch <code>main</code> e a cada <code>pull request</code>. Os passos são:</p>
<ol>
<li>Sobe um serviço MySQL 8.4 com health check.</li>
<li>Faz checkout do código e instala o Node 22 com cache do npm.</li>
<li>Executa <code>npm ci</code>, que instala exatamente as versões do <code>package-lock.json</code>.</li>
<li>Executa <code>npm run typecheck</code>.</li>
<li>Executa <code>npm test</code>.</li>
<li>Executa <code>npm run build</code>.</li>
</ol>
<p>Se qualquer passo falhar, o pipeline para e o pull request fica marcado com erro. A variável <code>DB_PASSWORD</code> do CI é <code>root</code>, valor usado só para o banco descartável do pipeline.</p>
<h2>Antes de abrir um pull request</h2>
<p>Rode esta sequência na raiz do projeto:</p>
<pre><code class="language-bash">npm run typecheck
npm test
npm run build
</code></pre>
<p>Se os três passarem localmente, a chance de o CI falhar cai bastante.</p>
<h2>Boas práticas para novos testes</h2>
<ul>
<li>Teste pelo caminho HTTP, como um cliente real faria, em vez de chamar funções internas.</li>
<li>Crie os dados do teste dentro do próprio teste, para não depender da ordem de execução.</li>
<li>Quando a regra for de segurança, teste o caso negativo também. Por exemplo, verificar que outro psicólogo recebe 404, e não apenas que o dono consegue acessar.</li>
<li>Não use dados reais nos testes. Use os dados fictícios do próprio script ou crie novos.</li>
</ul>
<hr>
<p>Página anterior: <a href="https://de5217ee-8596-4d69-8830-c7e766ec89ff.frame.claudeusercontent.com/_f/1796171673-c717/06-Front-end-e-Telas.md">Front-end e Telas</a> · Próxima página: <a href="https://de5217ee-8596-4d69-8830-c7e766ec89ff.frame.claudeusercontent.com/_f/1796171673-c717/08-Contribuicao-e-Troubleshooting.md">Contribuição e Troubleshooting</a></p>

<!--EndFragment-->
</body>
</html>Testes e Qualidade

O projeto tem testes de integração para a API, verificação de tipos no back-end e no front-end, e um pipeline de integração contínua no GitHub Actions. Esta página explica o que é testado, como rodar e o que o CI confere a cada alteração.
Resumo
Verificação 	Comando 	Onde roda
Testes de integração da API (21 testes) 	npm test 	Local e CI
Tipos do back-end 	npm run typecheck -w backend 	Local e CI
Tipos do front-end 	npm run typecheck -w frontend 	Local e CI
Build de produção 	npm run build 	Local e CI

Na raiz do projeto, npm run typecheck executa as duas verificações de tipos de uma vez.
Testes de integração da API

Os testes ficam em backend/src/app.test.ts. Eles sobem a API de verdade e fazem requisições HTTP reais contra um banco MySQL, sem simular o banco.

Antes de rodar, o teste cria um banco separado chamado psicogest_test, a partir do mesmo psicogest.sql usado na aplicação. Assim, o banco de desenvolvimento nunca é alterado pelos testes.

Os testes usam o runner nativo do Node (node:test) com tsx. As configurações específicas de teste ficam em backend/src/test-setup.ts, que define o ambiente antes de o config.ts ser carregado. Em modo de teste, o custo do bcrypt também é reduzido para deixar a execução mais rápida.
O que os testes cobrem
Área 	Exemplos de comportamento verificado
Modelo de dados 	Os três perfis e todas as tabelas principais existem no banco.
Autenticação 	Cadastro de psicólogo, login, rejeição de senha errada, e-mail repetido, CRP repetido e CRP inválido. Rotas sem token ou com token falso são bloqueadas. Uma conta bloqueada perde o acesso na hora, mesmo com token válido.
Pacientes, vínculos e sessões 	Cadastrar paciente cria o vínculo. Agenda não aceita horários sobrepostos. Anotações ficam criptografadas no banco e voltam legíveis pela API. Sessão com anotações não pode ser excluída. O resumo financeiro conta sessões realizadas e não pagas. Outro psicólogo, sem vínculo, não vê nem altera dados alheios. Arquivar encerra o vínculo e reativar o reabre.
Auditoria 	Ações relevantes são registradas sem vazar conteúdo clínico. Cada psicólogo vê só o próprio histórico. O banco recusa UPDATE e DELETE na tabela de logs. Login e tentativas falhas ficam registrados.
Administrador 	Só o administrador acessa as rotas de admin. O cadastro público não cria administradores. Admin cria usuário, bloqueia contas e não altera o próprio perfil. Cadastra paciente já vinculado a psicólogo.
Cliente e agenda com confirmação 	Cliente pede horário livre, psicólogo aceita e a sessão aparece sem anotações. Sessão semanal cria N sessões e recusa todas se uma colidir.
Como rodar

Na raiz do projeto:

npm test

O resultado esperado é 21 testes, todos passando. Para rodar só o back-end:

npm test -w backend

Pré-requisitos dos testes

    O MySQL precisa estar no ar, com o usuário e a senha definidos em backend/.env.
    O usuário precisa ter permissão para criar e apagar bancos, já que o teste recria psicogest_test a cada execução.
    O arquivo psicogest.sql precisa estar na raiz do repositório.

Verificação de tipos

O TypeScript roda em modo estrito, sem gerar arquivos (tsc --noEmit), tanto no back-end quanto no front-end. Ela pega erros como:

    campos da API que não existem no tipo esperado pelo front-end;
    parâmetros de funções com tipos incompatíveis;
    valores que podem ser null ou undefined usados sem verificação.

Como o front-end e o back-end compartilham a mesma linguagem, uma mudança de contrato da API costuma aparecer já no typecheck.
Integração contínua

O arquivo .github/workflows/ci.yml roda a cada push na branch main e a cada pull request. Os passos são:

    Sobe um serviço MySQL 8.4 com health check.
    Faz checkout do código e instala o Node 22 com cache do npm.
    Executa npm ci, que instala exatamente as versões do package-lock.json.
    Executa npm run typecheck.
    Executa npm test.
    Executa npm run build.

Se qualquer passo falhar, o pipeline para e o pull request fica marcado com erro. A variável DB_PASSWORD do CI é root, valor usado só para o banco descartável do pipeline.
Antes de abrir um pull request

Rode esta sequência na raiz do projeto:

npm run typecheck
npm test
npm run build

Se os três passarem localmente, a chance de o CI falhar cai bastante.
Boas práticas para novos testes

    Teste pelo caminho HTTP, como um cliente real faria, em vez de chamar funções internas.
    Crie os dados do teste dentro do próprio teste, para não depender da ordem de execução.
    Quando a regra for de segurança, teste o caso negativo também. Por exemplo, verificar que outro psicólogo recebe 404, e não apenas que o dono consegue acessar.
    Não use dados reais nos testes. Use os dados fictícios do próprio script ou crie novos.

Página anterior: [Front-end e Telas](https://de5217ee-8596-4d69-8830-c7e766ec89ff.frame.claudeusercontent.com/_f/1796171673-c717/06-Front-end-e-Telas.md) · Próxima página: [Contribuição e Troubleshooting](https://de5217ee-8596-4d69-8830-c7e766ec89ff.frame.claudeusercontent.com/_f/1796171673-c717/08-Contribuicao-e-Troubleshooting.md)