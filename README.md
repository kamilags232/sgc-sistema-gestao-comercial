# Sistema de Gestão Comercial (SGC)

## Descrição

O Sistema de Gestão Comercial (SGC) é uma aplicação desenvolvida para gerenciar operações de uma loja de informática, incluindo controle de clientes, produtos, vendas e usuários.

---

##  Tecnologias Utilizadas

* Java 21+
* Spring Boot 3+
* Spring Data JPA
* MySQL
* Maven
* JWT (Autenticação)
* GitHub

---

##  Arquitetura

O sistema segue o padrão de Arquitetura em Camadas:

* Apresentação (Frontend Web)
* Controller
* Service
* Domínio
* Persistência (Repository)
* Banco de Dados

---

## 🔐 Segurança

* Autenticação via JWT
* Senhas criptografadas com BCrypt
* Controle de acesso por perfil (ADMIN, FUNCIONARIO)

---

## Funcionalidades

### Clientes

* Cadastro, edição, listagem e exclusão

### Produtos

* Cadastro, controle de estoque

### Vendas

* Registro de vendas
* Cálculo automático de valor

### Relatórios

* Vendas por período
* Vendas por cliente

---

##  Estrutura do Projeto

```
backend/
 └── src/main/java/br/com/sgc/
     ├── config/
     ├── controller/
     ├── service/
     ├── domain/
     │    ├── model/
     │    ├── repository/
     │    └── enums/
     ├── dto/
     ├── exception/
     └── util/
```

---

##  Como Executar

1. Clonar o repositório:

```
git clone https://github.com/seu-usuario/sgc.git
```

2. Configurar o banco de dados MySQL no arquivo:

```
src/main/resources/application.yml
```

3. Executar o projeto:

```
mvn spring-boot:run
```

---

##  Endpoints Principais

* POST /auth/login
* GET /clientes
* POST /clientes
* GET /produtos
* POST /vendas

---

##  Integrantes

Anne
Anna
Fêr
Kamila

---

## 📎 Observações

Projeto desenvolvido para fins acadêmicos.
