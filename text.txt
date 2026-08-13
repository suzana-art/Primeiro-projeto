# 🗂️ CRUD PHP

Um sistema **CRUD desenvolvido em PHP** para gerenciamento de registros, permitindo realizar as principais operações de um sistema de cadastro:

> **C**reate • **R**ead • **U**pdate • **D**elete

---

## ✨ Funcionalidades

* ➕ **Cadastrar** novos registros
* 📋 **Listar** registros cadastrados
* ✏️ **Editar** registros existentes
* 🗑️ **Excluir** registros
* 🔎 Visualização organizada dos dados
* 🔐 Conexão com banco de dados
* 🎨 Interface simples e responsiva

---

## 🛠️ Tecnologias utilizadas

| Tecnologia       | Utilização                     |
| ---------------- | ------------------------------ |
| 🐘 **PHP**       | Back-end e regras da aplicação |
| 🗄️ **MySQL**    | Banco de dados                 |
| 🌐 **HTML5**     | Estrutura das páginas          |
| 🎨 **CSS3**      | Estilização                    |
| ⚡ **JavaScript** | Interações da interface        |

---

## 📁 Estrutura do projeto

```text
crud-php/
│
├── 📁 assets/
│   ├── css/
│   └── js/
│
├── 📁 config/
│   └── conexao.php
│
├── 📁 pages/
│   ├── cadastrar.php
│   ├── editar.php
│   └── listar.php
│
├── 📄 index.php
├── 📄 excluir.php
└── 📄 README.md
```

> A estrutura pode variar de acordo com a organização do projeto.

---

## 🚀 Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
```

### 2. Entre na pasta

```bash
cd crud-php
```

### 3. Configure o banco de dados

Crie um banco de dados MySQL e importe o arquivo SQL do projeto, caso exista.

Depois configure as informações de conexão no arquivo:

```text
config/conexao.php
```

Exemplo:

```php
$host = "localhost";
$usuario = "root";
$senha = "";
$banco = "crud_php";
```

### 4. Inicie o servidor

Se estiver utilizando **XAMPP**, coloque o projeto dentro da pasta:

```text
C:\xampp\htdocs\
```

Depois inicie:

* Apache
* MySQL

Acesse no navegador:

```text
http://localhost/crud-php
```

---

## 💡 Sobre o projeto

Este projeto foi desenvolvido com o objetivo de praticar conceitos fundamentais de **desenvolvimento web com PHP**, incluindo:

* Operações CRUD
* Integração com banco de dados
* Formulários HTML
* Requisições e processamento com PHP
* Organização de projetos
* Manipulação de dados com MySQL

---

## 📸 Demonstração

Adicione aqui imagens ou GIFs do projeto:

```text
📷 Screenshot do sistema
```

---

## 🔮 Melhorias futuras

* [ ] Implementar sistema de login
* [ ] Adicionar validação dos formulários
* [ ] Melhorar responsividade
* [ ] Adicionar paginação
* [ ] Implementar mensagens de sucesso/erro
* [ ] Utilizar PDO e prepared statements
* [ ] Criar API REST
* [ ] Adicionar dashboard com estatísticas

---

## 👩‍💻 Autora

Desenvolvido por **Suzana** 💜

⭐ Se este projeto foi útil para você, considere deixar uma estrela no repositório!

---

<p align="center">
  Feito com 💜 e PHP
</p>
