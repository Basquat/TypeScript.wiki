<html><body>
<!--StartFragment-->
<h1>Banco de Dados</h1>
<p>O banco é MySQL 8 e o esquema completo fica em <code>psicogest.sql</code>, na raiz do repositório. Este arquivo cria o banco <code>psicogest</code>, todas as tabelas, chaves, restrições, triggers e os dados de demonstração.</p>
<h2>Modelo de entidades</h2>
<pre><code>perfis ─&lt; usuarios ─1:1─ psicologos ─&lt; vinculos &gt;─ clientes_pacientes
              │               │  ├─&lt; sessoes &gt;───────────────┘
              │               │  ├─&lt; horarios_disponiveis
              │               │  ├─&lt; formacoes
              │               │  └─&lt; solicitacoes &gt;── usuarios (cliente)
              └─&lt; logs_acoes
</code></pre>
<p>Leia <code>A ─&lt; B</code> como "um A tem muitos B" e <code>A ─1:1─ B</code> como "um A tem exatamente um B".</p>
<h2>Tabelas</h2>
<div class="md-table" role="group" aria-label="Table" tabindex="0">
Tabela | Finalidade | Destaques
-- | -- | --
perfis | Os três perfis do sistema: admin, psicólogo e cliente. | Nome único.
usuarios | Conta de acesso: nome, e-mail, hash da senha e situação. | E-mail único. Situação ativo, inativo ou bloqueado. A senha fica só como hash bcrypt de 60 caracteres.
psicologos | Dados profissionais, em relação 1:1 com usuarios. | CRP único. Guarda área de atuação, bio e valor da sessão em centavos.
horarios_disponiveis | Janelas semanais de atendimento. | dia_semana de 0 (domingo) a 6 (sábado). Hora de início sempre antes da hora de fim.
formacoes | Cursos e certificados exibidos no perfil público. | Tipo certificado ou curso.
clientes_pacientes | Dados administrativos do paciente. | usuario_id é opcional e só existe quando o paciente tem conta de cliente.
vinculos | Associação entre um psicólogo e um paciente. | Par único (psicólogo, paciente). Arquivar um paciente muda a situação para encerrado; não há exclusão.
sessoes | Consultas agendadas, realizadas ou canceladas. | Duração entre 10 e 240 minutos. Situação agendada, realizada, cancelada ou faltou. Guarda valor, pagamento e a anotação criptografada.
solicitacoes | Pedidos de horário feitos pelos clientes. | Situação pendente, aceita, recusada ou cancelada. Quando aceita, aponta para a sessão criada.
logs_acoes | Auditoria: quem fez o quê, em qual entidade e quando. | Precisão de milissegundos. Triggers bloqueiam UPDATE e DELETE.


</div>
<p>As senhas das contas de demonstração estão nos hashes do script. As datas das sessões são relativas ao dia em que o script é executado, então a agenda sempre mostra compromissos recentes.</p>
<h2>Consultas úteis</h2>
<p>Ver quem tem acesso e qual perfil:</p>
<pre><code class="language-sql">SELECT u.nome, p.nome AS perfil, u.situacao
FROM usuarios u
JOIN perfis p ON p.id = u.perfil_id;
</code></pre>
<p>Ver as sessões de um psicólogo em ordem cronológica:</p>
<pre><code class="language-sql">SELECT s.inicio, c.nome AS paciente, s.situacao, s.valor_centavos, s.pago
FROM sessoes s
JOIN clientes_pacientes c ON c.id = s.cliente_paciente_id
WHERE s.psicologo_id = 1
ORDER BY s.inicio;
</code></pre>
<p>Ver os pedidos pendentes:</p>
<pre><code class="language-sql">SELECT r.id, r.inicio, r.duracao_min, r.mensagem
FROM solicitacoes r
WHERE r.situacao = 'pendente'
ORDER BY r.inicio;
</code></pre>
<hr>
<p>Página anterior: <a href="https://9ac177be-fcff-4e50-99cc-75db46f95e38.frame.claudeusercontent.com/_f/1796171612-051b/03-Arquitetura.md">Arquitetura</a> · Próxima página: <a href="https://9ac177be-fcff-4e50-99cc-75db46f95e38.frame.claudeusercontent.com/_f/1796171612-051b/05-API.md">API</a></p>

<!--EndFragment-->
</body>
</html>Banco de Dados

O banco é MySQL 8 e o esquema completo fica em psicogest.sql, na raiz do repositório. Este arquivo cria o banco psicogest, todas as tabelas, chaves, restrições, triggers e os dados de demonstração.
Modelo de entidades

perfis ─< usuarios ─1:1─ psicologos ─< vinculos >─ clientes_pacientes
              │               │  ├─< sessoes >───────────────┘
              │               │  ├─< horarios_disponiveis
              │               │  ├─< formacoes
              │               │  └─< solicitacoes >── usuarios (cliente)
              └─< logs_acoes

Leia A ─< B como "um A tem muitos B" e A ─1:1─ B como "um A tem exatamente um B".
Tabelas
Tabela 	Finalidade 	Destaques
perfis 	Os três perfis do sistema: admin, psicólogo e cliente. 	Nome único.
usuarios 	Conta de acesso: nome, e-mail, hash da senha e situação. 	E-mail único. Situação ativo, inativo ou bloqueado. A senha fica só como hash bcrypt de 60 caracteres.
psicologos 	Dados profissionais, em relação 1:1 com usuarios. 	CRP único. Guarda área de atuação, bio e valor da sessão em centavos.
horarios_disponiveis 	Janelas semanais de atendimento. 	dia_semana de 0 (domingo) a 6 (sábado). Hora de início sempre antes da hora de fim.
formacoes 	Cursos e certificados exibidos no perfil público. 	Tipo certificado ou curso.
clientes_pacientes 	Dados administrativos do paciente. 	usuario_id é opcional e só existe quando o paciente tem conta de cliente.
vinculos 	Associação entre um psicólogo e um paciente. 	Par único (psicólogo, paciente). Arquivar um paciente muda a situação para encerrado; não há exclusão.
sessoes 	Consultas agendadas, realizadas ou canceladas. 	Duração entre 10 e 240 minutos. Situação agendada, realizada, cancelada ou faltou. Guarda valor, pagamento e a anotação criptografada.
solicitacoes 	Pedidos de horário feitos pelos clientes. 	Situação pendente, aceita, recusada ou cancelada. Quando aceita, aponta para a sessão criada.
logs_acoes 	Auditoria: quem fez o quê, em qual entidade e quando. 	Precisão de milissegundos. Triggers bloqueiam UPDATE e DELETE.
Regras de integridade

O banco tem regras próprias, além das validações da API:

    Chaves estrangeiras conectam todas as tabelas. Remover um psicólogo apaga em cascata seus horários, formações, vínculos, sessões e solicitações. Já a remoção de uma sessão, quando ligada a uma solicitação, apenas limpa o campo sessao_id.
    Restrições CHECK garantem duração de sessão entre 10 e 240 minutos, dia da semana entre 0 e 6 e intervalo de horário válido.
    Índices em (psicologo_id, inicio) nas sessões e em (psicologo_id, situacao) nas solicitações aceleram a agenda e as listas de pedidos pendentes.
    Log imutável. As triggers logs_acoes_sem_update e logs_acoes_sem_delete disparam antes de qualquer alteração ou exclusão e geram um erro com a mensagem "logs_acoes e somente insercao".

Como as tabelas se conectam na prática

    Um psicólogo e seus pacientes. A agenda do psicólogo é sessoes filtrada por psicologo_id. Cada sessão aponta para um paciente em clientes_pacientes, e o vínculo em vinculos define quais pacientes ele pode ver.
    Uma conta de cliente. Quando um cliente se cadastra, cria um registro em usuarios com perfil cliente e outro em clientes_pacientes apontando para essa conta. Assim, o cliente consegue acompanhar as próprias sessões.
    Um pedido de horário. O cliente grava uma linha em solicitacoes com situação pendente. Quando o psicólogo aceita, a API cria o vínculo (se ainda não existir), cria a sessão e atualiza a solicitação para aceita, tudo em uma única transação.
    Horário livre. O sistema calcula os horários disponíveis cruzando horarios_disponiveis com as sessões já marcadas e os pedidos pendentes.

Anotações clínicas

A coluna sessoes.anotacao_cripto não guarda texto legível. A aplicação criptografa a anotação com AES-256-GCM antes de gravar, e o formato é iv.tag.dados em base64. A chave vem da variável NOTES_KEY, que não fica no banco. Sem essa chave, o conteúdo não pode ser recuperado.
Dados de demonstração

O script insere um conjunto fictício para testar a aplicação:
Tabela 	Quantidade
usuarios 	5 contas: 1 administrador, 3 psicólogos e 1 cliente
psicologos 	3
clientes_pacientes 	5
sessoes 	11
solicitacoes 	1

As senhas das contas de demonstração estão nos hashes do script. As datas das sessões são relativas ao dia em que o script é executado, então a agenda sempre mostra compromissos recentes.
Consultas úteis

Ver quem tem acesso e qual perfil:

SELECT u.nome, p.nome AS perfil, u.situacao
FROM usuarios u
JOIN perfis p ON p.id = u.perfil_id;

Ver as sessões de um psicólogo em ordem cronológica:

SELECT s.inicio, c.nome AS paciente, s.situacao, s.valor_centavos, s.pago
FROM sessoes s
JOIN clientes_pacientes c ON c.id = s.cliente_paciente_id
WHERE s.psicologo_id = 1
ORDER BY s.inicio;

Ver os pedidos pendentes:

SELECT r.id, r.inicio, r.duracao_min, r.mensagem
FROM solicitacoes r
WHERE r.situacao = 'pendente'
ORDER BY r.inicio;

Página anterior: [Arquitetura](https://9ac177be-fcff-4e50-99cc-75db46f95e38.frame.claudeusercontent.com/_f/1796171612-051b/03-Arquitetura.md) · Próxima página: [API](https://9ac177be-fcff-4e50-99cc-75db46f95e38.frame.claudeusercontent.com/_f/1796171612-051b/05-API.md)