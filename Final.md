<html><body>
<!--StartFragment-->
<h1>Contribuição e Troubleshooting</h1>
<p>Esta é a última página da wiki. Ela explica como adicionar funcionalidades seguindo o padrão do projeto, reúne as limitações conhecidas e os problemas mais comuns, com as soluções.</p>
<h2>Padrões do projeto</h2>
<p><strong>Idioma.</strong> A interface, as mensagens de erro e os textos da documentação estão em português. Nomes de tabelas, campos e rotas da API também seguem o português (<code>sessoes</code>, <code>solicitacoes</code>, <code>anotacao_cripto</code>). Já os nomes de campos no JSON da API e os nomes de funções no código usam inglês (<code>startsAt</code>, <code>durationMin</code>). Mantenha essa separação ao criar algo novo.</p>
<p><strong>Validação antes de tudo.</strong> Toda entrada de rota é validada com Zod. Crie o schema junto da rota, na mesma pasta, e nunca confie no corpo da requisição sem passar por ele.</p>
<p><strong>Autorização no back-end.</strong> Ao criar uma rota, escolha explicitamente o perfil que pode usá-la e filtre os dados pelo dono. Um psicólogo nunca deve enxergar pacientes que não estão vinculados a ele.</p>
<p><strong>Erros com mensagem clara.</strong> Use <code>HttpError</code> com o status certo. Mensagens de erro são exibidas diretamente para o usuário, então escreva-as em português e de forma compreensível.</p>
<p><strong>Auditoria de ações relevantes.</strong> Ações que criam, alteram ou apagam dados importantes devem chamar <code>registrarLog</code>. Nunca inclua conteúdo clínico no registro.</p>
<p><strong>Dados clínicos.</strong> Anotações de sessão são sempre criptografadas com <code>encrypt</code> e lidas com <code>decrypt</code>. Não registre esse conteúdo em log, em erro nem em resposta de lista.</p>
<h2>Como adicionar uma funcionalidade</h2>
<p>Este é o caminho típico para uma nova rota com tela. Use uma funcionalidade pequena, como um campo de observação em paciente, como exemplo.</p>
<ol>
<li><strong>Banco.</strong> Se precisar de uma coluna nova, altere <code>psicogest.sql</code> e mantenha a ordem das tabelas e as chaves. Lembre que o script apaga e recria o banco.</li>
<li><strong>Tipos.</strong> Adicione o formato da resposta em <code>frontend/src/types.ts</code>.</li>
<li><strong>Schema e rota.</strong> Crie ou edite o arquivo em <code>backend/src/routes/</code>, com o schema Zod, a regra de negócio e a autorização. Se for uma rota nova, monte o router em <code>backend/src/app.ts</code> com o perfil correto.</li>
<li><strong>Teste.</strong> Escreva pelo menos um teste em <code>backend/src/app.test.ts</code> para o caminho feliz e um para o caso negativo, como acesso de outro usuário.</li>
<li><strong>Cliente HTTP.</strong> Adicione a função correspondente em <code>frontend/src/api.ts</code>.</li>
<li><strong>Tela.</strong> Crie a página em <code>frontend/src/pages/</code> e registre a rota em <code>App.tsx</code>. Se ela aparecer no menu, adicione o item em <code>Layout.tsx</code>.</li>
<li><strong>Verificação.</strong> Rode <code>npm run typecheck</code>, <code>npm test</code> e <code>npm run build</code>. Só depois disso abra o pull request.</li>
</ol>
<h2>Limitações conhecidas</h2>
<p>Estas são características do projeto atual, não necessariamente defeitos. Vale conhecê-las antes de expandir o sistema.</p>
<div class="md-table" role="group" aria-label="Table" tabindex="0">
Limitação | Impacto
-- | --
O token JWT dura 8 horas e não há renovação automática. | Depois desse prazo, o usuário precisa entrar de novo.
Não existe recuperação de senha pela tela. | Um administrador precisa redefinir o acesso, ou a senha precisa ser ajustada direto no banco.
A NOTES_KEY é a única chave de criptografia. | Trocar a chave sem recriptografar as anotações antigas deixa o conteúdo ilegível.
O banco de demonstração usa datas relativas ao dia da execução. | Os dados de exemplo podem parecer antigos se o script for executado muito depois.
O sistema não envia e-mails nem notificações. | Pedidos e confirmações dependem de o usuário abrir a aplicação.
Os valores financeiros são controlados manualmente. | Não há integração com meios de pagamento.


</div>
<h2>Onde pedir ajuda</h2>
<ul>
<li><strong>Documentação detalhada:</strong> a pasta <code>docs/</code> do repositório tem arquivos sobre requisitos, casos de uso, DER, API, testes e manual do usuário.</li>
<li><strong>Código:</strong> os testes em <code>backend/src/app.test.ts</code> são uma boa referência de como cada regra deve se comportar.</li>
<li><strong>Histórico:</strong> o <code>git log</code> mostra a evolução de cada funcionalidade.</li>
</ul>
<hr>
<p>Página anterior: <a href="https://4eedc77e-96ac-4c46-8d5d-79fd02df6e51.frame.claudeusercontent.com/_f/1796171695-40a7/07-Testes-e-Qualidade.md">Testes e Qualidade</a> · <a href="https://4eedc77e-96ac-4c46-8d5d-79fd02df6e51.frame.claudeusercontent.com/_f/1796171695-40a7/01-Visao-Geral.md">Visão Geral</a></p>

<!--EndFragment-->
</body>
</html>Contribuição e Troubleshooting

Esta é a última página da wiki. Ela explica como adicionar funcionalidades seguindo o padrão do projeto, reúne as limitações conhecidas e os problemas mais comuns, com as soluções.
Padrões do projeto

Idioma. A interface, as mensagens de erro e os textos da documentação estão em português. Nomes de tabelas, campos e rotas da API também seguem o português (sessoes, solicitacoes, anotacao_cripto). Já os nomes de campos no JSON da API e os nomes de funções no código usam inglês (startsAt, durationMin). Mantenha essa separação ao criar algo novo.

Validação antes de tudo. Toda entrada de rota é validada com Zod. Crie o schema junto da rota, na mesma pasta, e nunca confie no corpo da requisição sem passar por ele.

Autorização no back-end. Ao criar uma rota, escolha explicitamente o perfil que pode usá-la e filtre os dados pelo dono. Um psicólogo nunca deve enxergar pacientes que não estão vinculados a ele.

Erros com mensagem clara. Use HttpError com o status certo. Mensagens de erro são exibidas diretamente para o usuário, então escreva-as em português e de forma compreensível.

Auditoria de ações relevantes. Ações que criam, alteram ou apagam dados importantes devem chamar registrarLog. Nunca inclua conteúdo clínico no registro.

Dados clínicos. Anotações de sessão são sempre criptografadas com encrypt e lidas com decrypt. Não registre esse conteúdo em log, em erro nem em resposta de lista.
Como adicionar uma funcionalidade

Este é o caminho típico para uma nova rota com tela. Use uma funcionalidade pequena, como um campo de observação em paciente, como exemplo.

    Banco. Se precisar de uma coluna nova, altere psicogest.sql e mantenha a ordem das tabelas e as chaves. Lembre que o script apaga e recria o banco.
    Tipos. Adicione o formato da resposta em frontend/src/types.ts.
    Schema e rota. Crie ou edite o arquivo em backend/src/routes/, com o schema Zod, a regra de negócio e a autorização. Se for uma rota nova, monte o router em backend/src/app.ts com o perfil correto.
    Teste. Escreva pelo menos um teste em backend/src/app.test.ts para o caminho feliz e um para o caso negativo, como acesso de outro usuário.
    Cliente HTTP. Adicione a função correspondente em frontend/src/api.ts.
    Tela. Crie a página em frontend/src/pages/ e registre a rota em App.tsx. Se ela aparecer no menu, adicione o item em Layout.tsx.
    Verificação. Rode npm run typecheck, npm test e npm run build. Só depois disso abra o pull request.

Limitações conhecidas

Estas são características do projeto atual, não necessariamente defeitos. Vale conhecê-las antes de expandir o sistema.
Limitação 	Impacto
O token JWT dura 8 horas e não há renovação automática. 	Depois desse prazo, o usuário precisa entrar de novo.
Não existe recuperação de senha pela tela. 	Um administrador precisa redefinir o acesso, ou a senha precisa ser ajustada direto no banco.
A NOTES_KEY é a única chave de criptografia. 	Trocar a chave sem recriptografar as anotações antigas deixa o conteúdo ilegível.
O banco de demonstração usa datas relativas ao dia da execução. 	Os dados de exemplo podem parecer antigos se o script for executado muito depois.
O sistema não envia e-mails nem notificações. 	Pedidos e confirmações dependem de o usuário abrir a aplicação.
Os valores financeiros são controlados manualmente. 	Não há integração com meios de pagamento.
Problemas comuns

Os problemas abaixo são os mais frequentes ao rodar o projeto.
Sintoma 	Causa provável 	Solução
ER_ACCESS_DENIED_ERROR ao rodar npm run dev ou npm test 	Usuário ou senha do MySQL em backend/.env estão errados. 	Corrija DB_USER e DB_PASSWORD e rode de novo.
ER_BAD_DB_ERROR ou Unknown database 'psicogest' 	O psicogest.sql não foi importado. 	Importe o script, como descrito na página de instalação.
ECONNREFUSED 127.0.0.1:3306 	O MySQL não está rodando. 	Inicie o serviço do MySQL e confira a porta em DB_PORT.
Unknown collation: 'utf8mb4_0900_ai_ci' 	O servidor de banco não é MySQL 8. Esse nome de collation só existe no MySQL 8. 	Use MySQL 8, como indicado nos pré-requisitos. Outros bancos exigem outra collation no script.
'mysql' não é reconhecido (Windows) 	O cliente MySQL não está no PATH. 	Use o caminho completo do mysql.exe ou o MySQL Workbench.
npm.ps1 não pode ser carregado (Windows) 	A política de execução do PowerShell bloqueia scripts. 	Use npm.cmd install e npm.cmd run dev.
EADDRINUSE na porta 3333 	Outro processo, possivelmente um npm run dev anterior, usa a porta. 	Feche o processo antigo ou altere PORT em backend/.env.
Tela em branco ou erros de rede no navegador 	A API não está rodando ou a CORS_ORIGIN não bate com a origem do front-end. 	Confira http://localhost:3333/api/health e o valor de CORS_ORIGIN.
Erro 401 com "Sessão expirada" 	O token passou das 8 horas de validade. 	Entre de novo.
Erro 403 com "Esta conta não está ativa" 	A conta está inativa ou bloqueada. 	Um administrador precisa reativar a conta na tela de usuários.
Erro 403 ao acessar uma tela 	O perfil logado não tem permissão para a rota. 	Entre com a conta do perfil correto.
Login não aceita os botões de demonstração 	O script não foi importado ou os dados foram alterados. 	Rode SELECT COUNT(*) FROM psicogest.usuarios;. O resultado deve ser 5.
Aviso de JWT_SECRET ou NOTES_KEY não definido 	Normal em desenvolvimento. 	Em produção, defina as duas variáveis, senão a aplicação não inicia.
Anotações de sessão aparecem com erro de formato 	A NOTES_KEY mudou desde a gravação. 	Restaure a chave original. Sem ela, o conteúdo antigo não pode ser lido.
Onde pedir ajuda

    Documentação detalhada: a pasta docs/ do repositório tem arquivos sobre requisitos, casos de uso, DER, API, testes e manual do usuário.
    Código: os testes em backend/src/app.test.ts são uma boa referência de como cada regra deve se comportar.
    Histórico: o git log mostra a evolução de cada funcionalidade.

Página anterior: [Testes e Qualidade](https://4eedc77e-96ac-4c46-8d5d-79fd02df6e51.frame.claudeusercontent.com/_f/1796171695-40a7/07-Testes-e-Qualidade.md) · [Visão Geral](https://4eedc77e-96ac-4c46-8d5d-79fd02df6e51.frame.claudeusercontent.com/_f/1796171695-40a7/01-Visao-Geral.md)