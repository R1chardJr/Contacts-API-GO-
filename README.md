# API de Contatos em Go

Esta é uma API RESTful simples para gerenciamento de contatos, desenvolvida em Go (Golang). A API permite realizar operações **CRUD** (Criar, Ler, Atualizar, Deletar) em uma lista de contatos que é armazenada em memória durante a execução do programa.

## ✨ Funcionalidades

* Criar um novo contato.
* Listar todos os contatos.
* Obter um contato específico por ID.
* Atualizar as informações de um contato existente.
* Deletar um contato.

## 🚀 Como Executar

Para rodar este projeto, você precisa ter o [Go](https://go.dev/doc/install) instalado em sua máquina.

1.  Clone o repositório ou salve o arquivo `crud.go` em um diretório.
2.  Abra o terminal nesse diretório.
3.  Execute o seguinte comando para iniciar o servidor:
    ```bash
    go run crud.go
    ```
4.  O servidor estará rodando em `http://localhost:8080`.

## 🛠️ Endpoints da API

A seguir estão os endpoints disponíveis e como utilizá-los.

### Criar Contato

* **Método:** `POST`
* **Endpoint:** `/contacts`
* **Body (JSON):**
    ```json
    {
        "name": "Ana Silva",
        "email": "ana.silva@example.com",
        "phone": "11987654321"
    }
    ```
* **Resposta (Sucesso - `201 Created`):**
    ```json
    {
        "id": 1,
        "name": "Ana Silva",
        "email": "ana.silva@example.com",
        "phone": "11987654321"
    }
    ```

<hr/>

### Listar todos os Contatos

* **Método:** `GET`
* **Endpoint:** `/contacts`
* **Resposta (Sucesso - `200 OK`):**
    ```json
    [
        {
            "id": 1,
            "name": "Ana Silva",
            "email": "ana.silva@example.com",
            "phone": "11987654321"
        },
        {
            "id": 2,
            "name": "Bruno Costa",
            "email": "bruno.costa@example.com",
            "phone": "21912345678"
        }
    ]
    ```

<hr/>

### Obter Contato por ID

* **Método:** `GET`
* **Endpoint:** `/contacts?id={id}`
* **Exemplo:** `/contacts?id=1`
* **Resposta (Sucesso - `200 OK`):**
    ```json
    {
        "id": 1,
        "name": "Ana Silva",
        "email": "ana.silva@example.com",
        "phone": "11987654321"
    }
    ```
* **Resposta (Erro - `404 Not Found`):** Se o contato não for encontrado.

<hr/>

### Atualizar Contato

* **Método:** `PUT`
* **Endpoint:** `/contacts?id={id}`
* **Exemplo:** `/contacts?id=1`
* **Body (JSON):**
    ```json
    {
        "name": "Ana Silva Santos",
        "email": "ana.santos@example.com",
        "phone": "11999999999"
    }
    ```
* **Resposta (Sucesso - `200 OK`):** Corpo da resposta vazio.

<hr/>

### Deletar Contato

* **Método:** `DELETE`
* **Endpoint:** `/contacts?id={id}`
* **Exemplo:** `/contacts?id=1`
* **Resposta (Sucesso - `200 OK`):** Corpo da resposta vazio.

## 💻 Tecnologias Utilizadas

* **Go** (Linguagem de Programação)
* **Biblioteca Padrão do Go:** `net/http`, `encoding/json`, `log`.
