# 🧪 Automação de Testes E2E e API — Adopet

![Cypress](https://img.shields.io/badge/Cypress-13.6.4-17202C?style=for-the-badge&logo=cypress&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Mochawesome](https://img.shields.io/badge/Reporter-Mochawesome-4CAF50?style=for-the-badge)

Projeto de automação de testes End-to-End (E2E) e de API REST desenvolvido para validar os principais fluxos da plataforma **Adopet** (aplicação web voltada para adoção de animais).

Este repositório consolida boas práticas de Engenharia de Qualidade (QA), incluindo seletores resilientes (`data-test`), comandos customizados (*Custom Commands*), testes orientados a dados (*Data-Driven Testing* com fixtures), simulação de respostas HTTP com *stubs* (`cy.intercept`), validação de endpoints autenticados e geração automatizada de relatórios em HTML.

---

## 🎯 Escopo e Cenários Cobertos

### 🖥️ Testes End-to-End (Interface Web)
* **Cadastro com sucesso (`cadastro-correto.cy.js`):** Valida o preenchimento completo do formulário e o fluxo de criação de um novo usuário.
* **Validação de campos no cadastro (`cadastro-incorreto.cy.js`):** Verifica a exibição correta das mensagens de obrigatoriedade ao submeter o formulário vazio.
* **Cadastro em massa (`cadastro-massa.cy.js`):** Executa múltiplos cenários de cadastro dinamicamente a partir de uma massa de dados externa (`fixtures/usuarios.json`).
* **Login com sucesso (`login-correto.cy.js`):** Testa o fluxo de autenticação utilizando o comando customizado `cy.login()` para reaproveitamento de código.
* **Login incorreto e simulação de falha (`login-incorreto.cy.js`):** Valida as mensagens de campos obrigatórios e utiliza `cy.intercept()` para simular um erro HTTP `400` no endpoint `/adotante/login`, garantindo que a interface exiba o alerta de falha nas credenciais.

### 🔌 Testes de API REST
* **Consulta de mensagens (`API-mensagens.cy.js`):** Realiza requisições `GET` autenticadas via token JWT para o endpoint `/mensagem/{id}`, validando o *status code* `200`, a estrutura da resposta (`propriedade msg`) e a integridade do corpo retornado.

---

## 🛠️ Tecnologias Utilizadas

* **[Cypress](https://www.cypress.io/) (v13.6.4):** Framework principal para automação de testes E2E, interceptação de rede e requisições HTTP.
* **[Node.js](https://nodejs.org/) & npm:** Ambiente de execução e gerenciamento de dependências.
* **[Mochawesome](https://www.npmjs.com/package/mochawesome) (v8.1.1):** Gerador de relatórios visuais em HTML com detalhamento de execução dos testes.

---

## 📂 Estrutura do Projeto

```text
curso_cypress/
├── cypress/
│   ├── e2e/
│   │   ├── API-mensagens.cy.js        # Testes de integração na API REST
│   │   ├── cadastro-correto.cy.js     # Fluxo positivo de cadastro
│   │   ├── cadastro-incorreto.cy.js   # Validação de mensagens de erro no cadastro
│   │   ├── cadastro-massa.cy.js       # Testes orientados a dados (Fixtures)
│   │   ├── login-correto.cy.js        # Fluxo positivo de autenticação
│   │   └── login-incorreto.cy.js      # Validação de erro e stub de API (cy.intercept)
│   ├── fixtures/
│   │   ├── example.json               # Fixture padrão de exemplo do Cypress
│   │   └── usuarios.json              # Massa de dados para testes automatizados
│   └── support/
│       ├── commands.js                # Comandos customizados (cy.login)
│       └── e2e.js                     # Configurações globais de suporte
├── .gitignore                         # Arquivos e pastas ignorados no versionamento
├── cypress.config.js                  # Configurações do Cypress e do Mochawesome
├── cypress.env.example.json           # Modelo de variáveis de ambiente
├── package.json                       # Dependências e scripts do projeto
└── README.md                          # Documentação do repositório
```

---

## 🚀 Como Executar o Projeto

### 1. Pré-requisitos
Certifique-se de ter o **Node.js** (versão 18 ou superior) e o **Git** instalados em sua máquina.

### 2. Instalação
Clone este repositório e instale as dependências:

```bash
git clone [https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git](https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git)
cd SEU-REPOSITORIO
npm install
```

### 3. Configuração de Variáveis de Ambiente
Para executar o teste de API (`API-mensagens.cy.js`), crie um arquivo `cypress.env.json` na raiz do projeto (baseado no `cypress.env.example.json`) e insira um token de autorização válido:

```json
{
  "authorization": "Bearer SEU_TOKEN_JWT_AQUI"
}
```

> **Nota de segurança:** O arquivo `cypress.env.json` está listado no `.gitignore` para evitar a exposição de credenciais no repositório público.

### 4. Execução dos Testes

* **Modo interativo (interface gráfica do Cypress):**
  ```bash
  npx cypress open
  ```

* **Modo *headless* (via terminal, gerando vídeos e relatórios):**
  ```bash
  npx cypress run
  ```

---

## 📊 Relatórios de Execução

Ao rodar os testes via `npx cypress run`, o **Mochawesome** gera automaticamente relatórios detalhados em formato `.html` dentro da pasta `cypress/results/`. Basta abrir o arquivo gerado em qualquer navegador para visualizar os resultados, tempos de execução e eventuais falhas.

---

## 👤 Autor

**Frederico Lucas de Carlo**  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](www.linkedin.com/in/frederico-lucas-de-carlo-8aaa32143)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Fredecarlo)