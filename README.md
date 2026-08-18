# Atividades Práticas - Autenticação e Autorização com JWT

**Disciplina:** Desenvolvimento Web II
**Tema:** Segurança e Integração em Aplicações Web
**Assunto:** Autorização e Autenticação
**Professor:** Bruno Silva
**Duração estimada:** 2h30 (pode ser adaptado para várias aulas)

## Como Entregar

1. Faça um **fork** do repositório da aula
2. Clone o repositório forkado na sua máquina
3. Complete as atividades conforme as instruções
4. Faça **commit** e **push** das alterações
5. Envie o **link do seu repositório** (GitHub)

**Exemplo de link:** `https://github.com/seu-usuario/aula-marp-jwt`

## Atividade 1: Exercício de Decodificação

**Nível:** Básico
**Tempo estimado:** 15 minutos
**Objetivo:** Entender a estrutura de um JWT e identificar suas partes

### Enunciado

Um token JWT foi interceptado durante uma comunicação entre cliente e servidor. Sua tarefa é decodificar o token e responder as perguntas sobre seu conteúdo.

**Token para análise:**

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IlByb2Zlc3NvciBCcnVubyBTaWx2YSIsImVtYWlsIjoiYnJ1bm9AdW5pZmlwLmVkdS5iciIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTc4NzA4MTQzMCwiZXhwIjoxNzg3MDg1MDMwfQ.HlK7Gz4dEkPM3VNxqVfVFQ3pNOMDJpXz0eXfkYY
```

### Passo a Passo

1. Acesse [jwt.io](https://www.jwt.io/)
2. Cole o token no campo **Encoded**
3. Observe a decodificação automática nos campos **Decoded**

### Perguntas para Responder

**1. Quais são as três partes do token?**

**2. Qual algoritmo de assinatura está sendo utilizado?**

**3. Quais informações estão contidas no payload?**

**4. O que significam as claims `iat` e `exp`?**

**5. Este token é criptografado? Os dados são seguros?**

## Atividade 2: Laboratório - Criar e Validar JWT

**Nível:** Intermediário
**Tempo estimado:** 30 minutos
**Objetivo:** Praticar a geração, validação e testes de segurança com JWT

### Pré-requisitos

- Node.js instalado (versão 14+)
- Acesso ao projeto `exemplo-jwt`

### Passo 1: Configurar o Ambiente

```bash
# Navegue até a pasta do projeto
cd exemplo-jwt

# Instale as dependências
npm install

# Inicie o servidor
npm start
```

Acesse `http://localhost:3000` no navegador.

### Passo 2: Gerar um Token

1. No **Card 1 (Gerar Token)**, preencha:
   - Usuário: Seu nome
   - Email: Seu email
2. Clique em **Gerar Token**
3. Observe o token gerado e o payload decodificado

**Exercício:** Gere 3 tokens com dados diferentes e observe se o payload muda.

### Passo 3: Validar o Token

1. Copie o token gerado
2. No **Card 2 (Validar Token)**, cole o token
3. Clique em **Validar**
4. Observe a mensagem de sucesso

**Exercício:** Altere um caractere no token e tente validar. O que acontece?

### Passo 4: Decodificar o Token

1. No **Card 3 (Decodificar Token)**, cole o token
2. Clique em **Decodificar**
3. Observe o header, payload e signature separados

**Exercício:** Compare a assinatura exibida com a que está no token original. São iguais?

### Passo 5: Testar o Ataque de Manipulação

1. No **Card 4 (Ataque de Manipulação)**, o token já deve estar preenchido
2. No campo **Payload Modificado**, cole o seguinte (Base64):

   ```text
   eyJzdWIiOiIxMjM0NSIsIm5hbWUiOiJVc2Vycm8gRmFsdXMiLCJlbWFpbCI6ImZhbHVzQGV4ZW1wbG8uY29tIiwicm9sZSI6ImFkbWluIiwiaWF0IjoxNzg3MDgxNDMwLCJleHAiOjE3ODcwODUwMzB9
   ```

3. Clique em **Enviar Token Modificado**
4. Observe a mensagem de erro

**Pergunta:** Por que o servidor rejeitou o token mesmo que o payload tenha formato válido?

### Passo 6: Testar a Vulnerabilidade

1. No **Card 5 (Validação Sem Assinatura)**, o token já deve estar preenchido
2. No campo **Payload Modificado**, cole o mesmo payload modificado anterior
3. Clique em **Enviar (Sem Validar Assinatura)**
4. Observe que o token foi ACEITO

**Pergunta:** Por que este endpoint aceitou o token inválido?

## Atividade 3: Desafio - Implementar Autenticação

**Nível:** Avançado
**Tempo estimado:** 45 minutos
**Objetivo:** Criar uma API simples com autenticação JWT completa

### Enunciado

Crie uma API de autenticação com as seguintes funcionalidades:

1. **Rota de Login** - Recebe email/senha e retorna JWT
2. **Rota Protegida** - Apenas usuários autenticados podem acessar
3. **Middleware de Autenticação** - Valida o token em cada requisição

### Passo 1: Criar o Projeto

```bash
# Crie uma pasta para o projeto
mkdir atividade-jwt
cd atividade-jwt

# Inicie o projeto
npm init -y

# Instale as dependências
npm install express jsonwebtoken bcryptjs
```

### Passo 2: Criar o Arquivo `server.js`

```javascript
const express = require('express');
const jwt = require('jsonwebtoken');
const bcrypt = require('bcryptjs');

const app = express();
const PORT = 3001;
const SECRET_KEY = 'minha-chave-secreta-super-segura-123';

app.use(express.json());

// Banco de dados simulado
const usuarios = [
  {
    id: 1,
    nome: 'Admin',
    email: 'admin@exemplo.com',
    senha: bcrypt.hashSync('123456', 10),
    role: 'admin'
  },
  {
    id: 2,
    nome: 'Usuário',
    email: 'usuario@exemplo.com',
    senha: bcrypt.hashSync('654321', 10),
    role: 'user'
  }
];

// Middleware de autenticação
function autenticar(req, res, next) {
  const authHeader = req.headers.authorization;

  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ erro: 'Token não fornecido' });
  }

  const token = authHeader.split(' ')[1];

  try {
    const payload = jwt.verify(token, SECRET_KEY, { algorithms: ['HS256'] });
    req.usuario = payload;
    next();
  } catch (error) {
    return res.status(401).json({ erro: 'Token inválido' });
  }
}

// Middleware de autorização por role
function autorizar(...rolesPermitidas) {
  return (req, res, next) => {
    if (!rolesPermitidas.includes(req.usuario.role)) {
      return res.status(403).json({ erro: 'Acesso negado' });
    }
    next();
  };
}

// Rota de login
app.post('/api/login', (req, res) => {
  const { email, senha } = req.body;

  const usuario = usuarios.find(u => u.email === email);

  if (!usuario || !bcrypt.compareSync(senha, usuario.senha)) {
    return res.status(401).json({ erro: 'Credenciais inválidas' });
  }

  const token = jwt.sign(
    {
      sub: usuario.id,
      nome: usuario.nome,
      email: usuario.email,
      role: usuario.role
    },
    SECRET_KEY,
    { algorithm: 'HS256', expiresIn: '1h' }
  );

  res.json({
    mensagem: 'Login realizado com sucesso',
    token: token
  });
});

// Rota protegida - qualquer usuário autenticado
app.get('/api/perfil', autenticar, (req, res) => {
  res.json({
    mensagem: 'Perfil do usuário',
    usuario: req.usuario
  });
});

// Rota protegida - apenas admin
app.get('/api/admin/usuarios', autenticar, autorizar('admin'), (req, res) => {
  res.json({
    mensagem: 'Lista de usuários (área admin)',
    usuarios: usuarios.map(u => ({ id: u.id, nome: u.nome, email: u.email, role: u.role }))
  });
});

app.listen(PORT, () => {
  console.log(`Servidor rodando em http://localhost:${PORT}`);
  console.log('Credenciais de teste:');
  console.log('  Admin: admin@exemplo.com / 123456');
  console.log('  User: usuario@exemplo.com / 654321');
});
```

### Passo 3: Testar a API

**Login como Admin:**

```bash
curl -X POST http://localhost:3001/api/login \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@exemplo.com", "senha": "123456"}'
```

**Acessar perfil (com token):**

```bash
# Substitua SEU_TOKEN pelo token obtido no login
curl http://localhost:3001/api/perfil \
  -H "Authorization: Bearer SEU_TOKEN"
```

**Acessar área admin (apenas admin):**

```bash
curl http://localhost:3001/api/admin/usuarios \
  -H "Authorization: Bearer SEU_TOKEN"
```

**Testar sem token:**

```bash
curl http://localhost:3001/api/perfil
```

### Exercícios Extras

1. **Adicione validação de email:** Crie uma rota `/api/registrar` que valide o formato do email
2. **Adicione expiração:** Configure o token para expirar em 30 minutos
3. **Adicione refresh token:** Crie uma rota `/api/refresh` que gere um novo token

## Atividade 4: Projeto Integrador (Desafio Final)

**Nível:** Especialista
**Tempo estimado:** 60 minutos (ou atividade para casa)
**Objetivo:** Criar um sistema completo de autenticação com boas práticas de segurança

### Enunciado

Crie um sistema de autenticação completo que inclua:

1. **Login com Access Token e Refresh Token**
2. **Armazenamento seguro em HttpOnly cookies**
3. **Logout com invalidação de token**
4. **Proteção contra ataques XSS e CSRF**

### Requisitos Funcionais

#### 1. Rota de Login

- Recebe email e senha
- Retorna Access Token (curta duração: 15 min)
- Retorna Refresh Token (longa duração: 7 dias)
- Armazena tokens em HttpOnly cookies

#### 2. Rota de Refresh

- Valida o Refresh Token
- Gera um novo par de tokens
- Invalida o Refresh Token anterior (Rotation)

#### 3. Rota de Logout

- Invalida o Refresh Token
- Limpa os cookies

#### 4. Rotas Protegidas

- Validam o Access Token
- Retornam dados do usuário

### Esqueleto do Código

```javascript
// Estrutura sugerida

// 1. Login
app.post('/api/login', async (req, res) => {
  // Validar credenciais
  // Gerar Access Token (15 min)
  // Gerar Refresh Token (7 dias)
  // Salvar Refresh Token no banco (ou Redis)
  // Enviar tokens em HttpOnly cookies
});

// 2. Refresh
app.post('/api/refresh', async (req, res) => {
  // Ler Refresh Token do cookie
  // Validar se não expirou
  // Validar se não foi revogado
  // Gerar novos tokens
  // Invalidar Refresh Token anterior
});

// 3. Logout
app.post('/api/logout', async (req, res) => {
  // Revogar Refresh Token
  // Limpar cookies
});

// 4. Rota protegida
app.get('/api/dados', autenticar, (req, res) => {
  // Retornar dados do usuário
});
```

### Implementação com Redis (Opcional)

```javascript
const redis = require('redis');
const client = redis.createClient();

// Ao fazer logout ou revogar token
async function revogarRefreshToken(jti) {
  await client.setEx(`revoked:${jti}`, 7 * 24 * 60 * 60, 'revoked');
}

// Ao validar Refresh Token
async function isTokenRevogado(jti) {
  const resultado = await client.get(`revoked:${jti}`);
  return resultado !== null;
}
```

### Critérios de Avaliação

| Critério | Pontos |
| ------------------------------- | ------ |
| Login funcional com dois tipos de token | 25 |
| Armazenamento em HttpOnly cookies | 25 |
| Refresh Token Rotation | 25 |
| Logout com invalidação | 15 |
| Tratamento de erros | 10 |

### Dicas de Segurança

1. **NUNCA** armazene tokens em `localStorage` (vulnerável a XSS)
2. **SEMPRE** use `HttpOnly` e `SameSite=Strict` nos cookies
3. **VALIDE** o algoritmo de assinatura explicitamente
4. **USE** HTTPS em produção
5. **ROTACIONE** os Refresh Tokens a cada uso

## Lembrete de Entrega

Após completar todas as atividades:

1. Verifique se todos os commits foram feitos
2. Acesse seu repositório no GitHub
3. Copie o link do repositório
4. Envie o link na plataforma de ensino (Google Classroom, Moodle, etc.)

**Formato de entrega:** Apenas o link do repositório GitHub

**Exemplo:**

```text
https://github.com/seu-usuario/aula-marp-jwt
```

## Referências

- [JWT.io](https://jwt.io/) - Ferramenta de decodificação
- [RFC 7519](https://tools.ietf.org/html/rfc7519) - Especificação JWT
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html) - Boas práticas
