# Sistema de Gestão de Consumo de Energia (API Back-end)

API REST para monitoramento de consumo de energia elétrica por ambiente e equipamento, controlando usuários, cadastrando medições em kWh, classificando níveis de consumo e calculando médias.

## 🚀 Tecnologias Utilizadas
* **Node.js** & **Express (v5)**
* **MariaDB / MySQL** (com driver nativo)
* **CORS** & ferramentas de teste (Thunder Client / Insomnia / Postman)

## 📊 Diagrama de Classes

![diagrama](./docs/diagrama.jpg)

## Passo a Passo para Testar
1. **Pré-requisitos:** Node.js e servidor MariaDB/MySQL em execução.
2. **Clonar o repositório:**
   ```bash
   git clone https://github.com
   cd sesi_pbe1_node_mariadb_consumo_2026
   ```
3. **Banco de Dados:** Execute o arquivo `script.sql` para criar o banco `gestao_consumo` e as tabelas.
4. **Instalar e rodar:**
   ```bash
   npm install
   node --watch server.js
   ```

## Endpoints Principais
* **Usuários:** `POST /login`, `POST /usuarios`, `GET /usuarios`, `PUT /usuarios/:id`, `DELETE /usuarios/:id`
* **Consumo:** `POST /consumo`, `GET /consumo`, `PUT /consumo/:id`, `DELETE /consumo/:id`, `GET /consumo/resumo`

## Prints dos Testes
### Usuários (login, cadastrar, listar, atualizar excluir)

![Teste Usuarios](./docs/login_usuario.jpg)
![Teste Usuarios](./docs/cadastrar_usuario.jpg)
![Teste Usuarios](./docs/atualizar_usuario.jpg)
![Teste Usuarios](./docs/excluir_usuario.jpg)

### Consumo (cadastrar, listar, atualizar, excluir, resumo)

![Teste Usuarios](./docs/cadastrar_consumo.jpg)
![Teste Usuarios](./docs/listar_consumo.jpg)
![Teste Usuarios](./docs/atualizar_consumo.jpg)
![Teste Usuarios](./docs/excluir_cnsumo.jpg)
![Teste Usuarios](./docs/resumo.jpg)