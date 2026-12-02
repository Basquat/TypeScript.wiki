<html><body>
<!--StartFragment-->
<h1>Instalação e Configuração</h1>
<p>Esta página leva você do zero até a aplicação rodando na sua máquina. Os comandos são os mesmos para Windows, macOS e Linux, exceto onde indicado.</p>
<h2>Pré-requisitos</h2>
<div class="md-table" role="group" aria-label="Table" tabindex="0">
Ferramenta | Versão | Observação
-- | -- | --
Node.js | 22 ou 24 | Inclui o npm. Veja nodejs.org.
MySQL Server | 8.x | Use o MySQL Workbench ou a linha de comando para importar o banco.
Git | qualquer versão recente | Para clonar o repositório.


</div>
<hr>
<p>Próxima página: <a href="https://92c2b148-e4b2-46dd-974a-dd36290ddf21.frame.claudeusercontent.com/_f/1796171578-e3e9/03-Arquitetura.md">Arquitetura</a></p>

<!--EndFragment-->
</body>
</html>Instalação e Configuração

Esta página leva você do zero até a aplicação rodando na sua máquina. Os comandos são os mesmos para Windows, macOS e Linux, exceto onde indicado.
Pré-requisitos
Ferramenta 	Versão 	Observação
Node.js 	22 ou 24 	Inclui o npm. Veja [nodejs.org](https://nodejs.org/).
MySQL Server 	8.x 	Use o MySQL Workbench ou a linha de comando para importar o banco.
Git 	qualquer versão recente 	Para clonar o repositório.
1. Banco de dados

O arquivo psicogest.sql, na raiz do repositório, cria o banco psicogest, todas as tabelas, chaves, triggers e dados de demonstração. Ele apaga e recria o banco a cada execução.

Pela linha de comando, a partir da pasta do projeto:

mysql -u root -p < psicogest.sql

No Windows (PowerShell), use cmd /c "mysql -u root -p < psicogest.sql". Se o mysql não for reconhecido, use o caminho completo do mysql.exe.

Pelo MySQL Workbench: abra uma conexão local, vá em File → Open SQL Script…, escolha psicogest.sql e execute tudo com o ícone do raio.

Para conferir a importação:

USE psicogest;
SELECT u.nome, p.nome AS perfil, u.situacao
FROM usuarios u JOIN perfis p ON p.id = u.perfil_id;

Você deve ver cinco contas: um administrador, três psicólogos e uma cliente.
2. Configuração do back-end

Crie o arquivo de ambiente a partir do modelo:

cp backend/.env.example backend/.env

No Windows (PowerShell): Copy-Item backend/.env.example backend/.env.

Depois, edite backend/.env. As variáveis são:
Variável 	Padrão 	Para que serve
PORT 	3333 	Porta da API.
CORS_ORIGIN 	http://localhost:5173 	Origem do front-end autorizada a chamar a API.
DB_HOST 	localhost 	Endereço do MySQL.
DB_PORT 	3306 	Porta do MySQL.
DB_USER 	root 	Usuário do banco.
DB_PASSWORD 	vazio 	Preencha com a senha do usuário do MySQL.
DB_NAME 	psicogest 	Nome do banco.
JWT_SECRET 	valor de desenvolvimento 	Chave para assinar os tokens de login. Obrigatória em produção.
NOTES_KEY 	valor de desenvolvimento 	Chave de 64 caracteres hexadecimais que criptografa as anotações clínicas. Obrigatória em produção.

Para gerar as chaves de produção:

node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

    Atenção: se você perder a NOTES_KEY, as anotações de sessão já gravadas não poderão mais ser lidas. Guarde um backup dessa chave.

O arquivo .env contém senhas e já está no .gitignore. Nunca o envie para o Git.
3. Instalação das dependências

Na raiz do projeto, um único comando instala o back-end e o front-end, porque o repositório usa workspaces do npm:

npm install

4. Executando

npm run dev

Esse comando sobe a API e a interface juntas:
Serviço 	Endereço
API 	http://localhost:3333
Web 	http://localhost:5173

Para verificar se a API está no ar, acesse http://localhost:3333/api/health. A resposta esperada é {"ok":true}.

Para parar, pressione Ctrl+C no terminal.
Contas de demonstração

A tela de login tem botões de acesso rápido. Também é possível digitar as credenciais:
Perfil 	E-mail 	Senha
Administrador 	[admin@demo.com](mailto:admin@demo.com) 	admin123
Psicóloga 	[psicologo@demo.com](mailto:psicologo@demo.com) 	psicologo123
Cliente 	[cliente@demo.com](mailto:cliente@demo.com) 	cliente123
5. Build e produção

npm run build   # compila back-end (backend/dist) e front-end (frontend/dist)
npm start       # sobe a API, que também serve o front-end compilado em http://localhost:3333

Em produção, defina NODE_ENV=production, JWT_SECRET e NOTES_KEY. Sem essas variáveis, a aplicação não inicia. Sirva a aplicação atrás de HTTPS, por exemplo com um proxy reverso.
Comandos úteis
Comando 	O que faz
npm run dev 	API e front-end em modo de desenvolvimento, com recarga automática.
npm test 	Executa os 21 testes de integração da API. Cria o banco psicogest_test a partir de psicogest.sql.
npm run typecheck 	Verifica os tipos do back-end e do front-end.
npm run build 	Gera a versão compilada.
npm start 	Executa a versão compilada.
Problemas comuns
Sintoma 	Causa e solução
ER_ACCESS_DENIED_ERROR 	DB_USER ou DB_PASSWORD em backend/.env não batem com o MySQL.
ER_BAD_DB_ERROR / Unknown database 'psicogest' 	O psicogest.sql não foi importado. Volte à seção 1.
'mysql' não é reconhecido (Windows) 	O cliente MySQL não está no PATH. Use o caminho completo do mysql.exe ou o Workbench.
npm.ps1 não pode ser carregado (Windows) 	Use npm.cmd install e npm.cmd run dev.
EADDRINUSE na porta 3333 	Outro processo usa a porta. Feche o npm run dev anterior ou altere PORT.
Aviso de JWT_SECRET ou NOTES_KEY não definido 	Normal em desenvolvimento. Em produção, é obrigatório.
Botões de demonstração não funcionam 	Confira com SELECT COUNT(*) FROM psicogest.usuarios;. O resultado deve ser 5.

Próxima página: [Arquitetura](https://92c2b148-e4b2-46dd-974a-dd36290ddf21.frame.claudeusercontent.com/_f/1796171578-e3e9/03-Arquitetura.md)