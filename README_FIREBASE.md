# Configuração do Firebase

## 1. Criar o projeto

1. Acesse o Console do Firebase e crie um projeto.
2. Ative Authentication com o provedor E-mail/senha.
3. Crie um banco Firestore em modo de produção.
4. Ative Firebase Storage.
5. Em Configurações do projeto, registre um aplicativo Web.
6. Copie as credenciais exibidas pelo Firebase para `firebase-config.js`.

Não use as credenciais em `firebase-config.js` até substituir todos os valores `COLOQUE_AQUI_*`.

## 2. Publicar as regras

No Console do Firebase:

- Firestore > Regras: publique o conteúdo de `firestore.rules`.
- Storage > Regras: publique o conteúdo de `storage.rules`.

Se estiver usando Firebase CLI, os arquivos podem ser associados ao projeto, mas não é necessário manter um servidor PHP ou XAMPP.

## 3. Estrutura criada

- `usuarios/{uid}`: perfil e vínculo da turma.
- `progresso/{uid}`: progresso do aluno.
- `atividades/{id}`: atividades de professores.
- `respostas/{id}`: respostas dos alunos.
- `historico/{id}`: conclusões de atividades.

As funções ficam centralizadas em `firebase-database.js`. A integração das páginas permanece em `script.js`.

## 4. Executar

Abra a pasta no VS Code e use Live Server ou outro servidor HTTP local:

```text
http://localhost:5500/modelotcc.html
```

Os módulos Firebase não devem ser executados por `file://`.

## 5. Segurança e configuração manual

- As credenciais Web do Firebase são públicas e não são senhas; mantenha a proteção nas regras.
- Uma nova conta criada em uma tela pública recebe o tipo informado pela própria tela. Para produção, recomenda-se uma Cloud Function com custom claims e criação de contas feita por um administrador.
- O cadastro inicial de professor não deve ficar aberto em produção sem essa proteção adicional.
- Configure o domínio local como domínio autorizado em Authentication > Configurações > Domínios autorizados.
- Storage exige que o Firebase Storage esteja no mesmo projeto e que o bucket esteja configurado em `firebase-config.js`.
