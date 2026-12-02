<html><body>
<!--StartFragment-->
<h1>Front-end e Telas</h1>
<p>O front-end é uma aplicação React 18 escrita em TypeScript, construída com Vite 7 e navegada com React Router 7. Esta página mostra como ela está organizada e o que cada tela faz para cada perfil.</p>
<h2>Como a interface decide o que mostrar</h2>
<p>Ao abrir a aplicação, o componente <code>App.tsx</code> verifica o usuário logado:</p>
<ol>
<li>Enquanto a sessão está sendo verificada, mostra "Carregando…".</li>
<li>Sem usuário, exibe a tela de login.</li>
<li>Com usuário, define as rotas de acordo com o perfil: administrador, cliente ou psicólogo.</li>
</ol>
<p>Essas rotas escondem telas que não pertencem ao perfil, mas isso é só uma questão de conforto. Quem garante a segurança é a API, que recusa qualquer requisição fora da permissão do usuário.</p>
<h2>Navegação</h2>
<p>O menu lateral (<code>Layout.tsx</code>) muda conforme o perfil:</p>
<div class="md-table" role="group" aria-label="Table" tabindex="0">
Perfil | Itens do menu
-- | --
Administrador | Visão geral, Usuários, Pacientes, Auditoria
Psicólogo | Hoje, Agenda, Pacientes, Solicitações, Perfil profissional, Atividade
Cliente | Encontrar psicólogo, Minhas consultas, Atividade


</div>
<h2>Comunicação com a API</h2>
<p>Toda chamada passa por <code>api.ts</code>. Esse arquivo:</p>
<ul>
<li>monta a URL a partir de <code>/api</code>, que o Vite encaminha para a API em desenvolvimento;</li>
<li>adiciona o cabeçalho <code>Authorization</code> com o token guardado no navegador;</li>
<li>converte respostas de erro em <code>ApiError</code>, para que a interface mostre a mensagem vinda da API.</li>
</ul>
<p>O estado do usuário logado fica em <code>auth.tsx</code>, que expõe o usuário, a função de login e a de logout para o resto da aplicação. O token é guardado no <code>localStorage</code> do navegador, na chave <code>psi_token</code>.</p>
<h2>Tipos compartilhados</h2>
<p><code>types.ts</code> define os formatos das respostas da API, como <code>Session</code>, <code>Patient</code>, <code>BookingRequest</code>, <code>Availability</code> e <code>AdminSummary</code>. Manter esses tipos alinhados com a API é o que permite ao TypeScript avisar sobre divergências antes de o código rodar.</p>
<h2>Estilo</h2>
<p>Os estilos ficam em um único arquivo, <code>styles.css</code>, com variáveis de cor e de espaçamento. A interface tem tema escuro com destaques em gradiente violeta e azul.</p>
<hr>
<p>Página anterior: <a href="https://c44a7af5-c145-48b9-97af-88d193c66e97.frame.claudeusercontent.com/_f/1796171656-09ca/05-API.md">API</a> · Próxima página: <a href="https://c44a7af5-c145-48b9-97af-88d193c66e97.frame.claudeusercontent.com/_f/1796171656-09ca/07-Testes-e-Qualidade.md">Testes e Qualidade</a></p>

<!--EndFragment-->
</body>
</html>Front-end e Telas

O front-end é uma aplicação React 18 escrita em TypeScript, construída com Vite 7 e navegada com React Router 7. Esta página mostra como ela está organizada e o que cada tela faz para cada perfil.
Como a interface decide o que mostrar

Ao abrir a aplicação, o componente App.tsx verifica o usuário logado:

    Enquanto a sessão está sendo verificada, mostra "Carregando…".
    Sem usuário, exibe a tela de login.
    Com usuário, define as rotas de acordo com o perfil: administrador, cliente ou psicólogo.

Essas rotas escondem telas que não pertencem ao perfil, mas isso é só uma questão de conforto. Quem garante a segurança é a API, que recusa qualquer requisição fora da permissão do usuário.
Navegação

O menu lateral (Layout.tsx) muda conforme o perfil:
Perfil 	Itens do menu
Administrador 	Visão geral, Usuários, Pacientes, Auditoria
Psicólogo 	Hoje, Agenda, Pacientes, Solicitações, Perfil profissional, Atividade
Cliente 	Encontrar psicólogo, Minhas consultas, Atividade

Além do menu, o cabeçalho traz o nome e o perfil do usuário e um botão para sair. Caminhos desconhecidos redirecionam para a página inicial do perfil.
Telas do psicólogo
Tela 	Arquivo 	O que mostra
Hoje 	Today.tsx 	Saudação, sessões da semana, pacientes ativos, valor a receber e comparecimento. Traz a linha do tempo do dia, com a próxima sessão em destaque.
Agenda 	Agenda.tsx 	Visão semanal ou mensal. Permite criar sessões, inclusive recorrentes, e impede horários sobrepostos.
Pacientes 	Patients.tsx 	Lista com busca por nome e opção de ver os arquivados. Botão para cadastrar novo paciente.
Detalhe do paciente 	PatientDetail.tsx 	Dados do paciente, histórico de sessões e ações para editar ou agendar.
Detalhe da sessão 	SessionDetail.tsx 	Horário, duração, valor, situação, pagamento e a anotação clínica.
Solicitações 	Requests.tsx 	Pedidos de horário pendentes, com botões para aceitar ou recusar, e o histórico de respostas.
Perfil profissional 	Profile.tsx 	Dados profissionais, área de atuação, horários de atendimento e formações. Mostra uma prévia de como o cliente vê o perfil no catálogo.
Atividade 	Activity.tsx 	Histórico das próprias ações do psicólogo.

Ao aceitar uma solicitação, a sessão aparece na agenda imediatamente. Ao recusar, o cliente recebe a resposta na tela de consultas.
Telas do cliente
Tela 	Arquivo 	O que mostra
Encontrar psicólogo 	Explore.tsx 	Saudação com o primeiro nome e busca de psicólogos por nome ou área de atuação.
Perfil do psicólogo 	PsychologistPublic.tsx 	Apresentação, formações, área de atuação e a seção "Escolha um horário", com os horários realmente livres.
Minhas consultas 	MyAppointments.tsx 	Próxima consulta em destaque, lista de consultas marcadas e as solicitações enviadas, com a possibilidade de cancelar as pendentes.
Atividade 	Activity.tsx 	Histórico das próprias ações.

O fluxo de agendamento começa na tela do psicólogo: o cliente escolhe um horário livre, envia o pedido e aguarda a confirmação. Só depois disso a consulta entra na agenda.
Telas do administrador
Tela 	Arquivo 	O que mostra
Visão geral 	AdminHome.tsx 	Totais de usuários, psicólogos, pacientes, sessões futuras e pedidos pendentes. Barras de contas por situação e por perfil, e a atividade recente.
Usuários 	AdminUsers.tsx 	Cadastro, edição e controle de acesso: ativar, bloquear ou inativar contas e definir o perfil.
Pacientes 	AdminPatients.tsx 	Cadastro de pacientes com vínculo a um psicólogo.
Auditoria 	AdminAudit.tsx 	Histórico completo de ações da plataforma, somente leitura.
Tela de login

Login.tsx tem duas abas: entrar e criar conta. No cadastro, o usuário escolhe se é psicólogo (com CRP e área de atuação) ou cliente. A tela também tem os botões de acesso rápido das contas de demonstração.
Componentes reutilizáveis
Componente 	Função
Modal.tsx 	Janela sobreposta usada em formulários e confirmações.
SessionForm.tsx 	Formulário de agendamento e edição de sessão, incluindo recorrência semanal.
PatientForm.tsx 	Formulário de cadastro e edição de paciente.
SessionRow.tsx 	Linha da lista de sessões, com horário, paciente e situação.
StatusPill.tsx 	Etiqueta colorida que mostra a situação (agendada, realizada, cancelada, faltou etc.).
LogList.tsx 	Lista de registros de auditoria.
Icon.tsx 	Conjunto de ícones SVG usados no menu e nos cartões.
Ui.tsx 	Peças básicas de interface, como cartões e cabeçalhos.
Comunicação com a API

Toda chamada passa por api.ts. Esse arquivo:

    monta a URL a partir de /api, que o Vite encaminha para a API em desenvolvimento;
    adiciona o cabeçalho Authorization com o token guardado no navegador;
    converte respostas de erro em ApiError, para que a interface mostre a mensagem vinda da API.

O estado do usuário logado fica em auth.tsx, que expõe o usuário, a função de login e a de logout para o resto da aplicação. O token é guardado no localStorage do navegador, na chave psi_token.
Tipos compartilhados

types.ts define os formatos das respostas da API, como Session, Patient, BookingRequest, Availability e AdminSummary. Manter esses tipos alinhados com a API é o que permite ao TypeScript avisar sobre divergências antes de o código rodar.
Estilo

Os estilos ficam em um único arquivo, styles.css, com variáveis de cor e de espaçamento. A interface tem tema escuro com destaques em gradiente violeta e azul.

Página anterior: [API](https://c44a7af5-c145-48b9-97af-88d193c66e97.frame.claudeusercontent.com/_f/1796171656-09ca/05-API.md) · Próxima página: [Testes e Qualidade](https://c44a7af5-c145-48b9-97af-88d193c66e97.frame.claudeusercontent.com/_f/1796171656-09ca/07-Testes-e-Qualidade.md)