# EsToDoList

> Sistema web para organização de tarefas, permitindo cadastrar, editar, excluir, concluir e reabrir atividades, com controle de categorias, prazos e prioridades.

**Autor:** Richard Emanuel Alves Jardim  
**Turma:** Técnico em Desenvolvimento de Sistemas — 2026  
**Unidades curriculares:** Projetos de Software I — Programação Back-end — Banco de Dados  
**Professores:** João Paulo Lepinsk de Macedo | Rafael Ribas de Lima  
**Escola:** SENAI/SESI Itapeva

---

## Sobre o projeto

O EsToDoList é um sistema web desenvolvido para ajudar estudantes a organizar suas tarefas e atividades do dia a dia. 

A aplicação permite cadastrar tarefas com descrição, categoria, prazo e prioridade, facilitando o acompanhamento das atividades. Também é possível editar, excluir, concluir e reabrir tarefas, mantendo a organização e o controle das responsabilidades.

O sistema foi desenvolvido utilizando Python, Flask e MySQL, com uma interface responsiva construída em HTML e Tailwind CSS.

## Funcionalidades

- [x] Entrar no sistema com login e sair (logout).
- [x] Proteger as páginas: sem login, o sistema redireciona para a tela de entrada.
- [x] Cadastrar tarefas com nome, descrição, categoria, prazo e prioridade.
- [x] Listar tarefas com prioridade e status.
- [x] Validar os campos do formulário e verificar o prazo.
- [x] Concluir tarefas.
- [x] Editar tarefas cadastradas.
- [x] Excluir tarefas com tela de confirmação.
- [x] Reabrir tarefas concluídas.
- [ ] Publicar o sistema na internet (deploy).
- [ ] Implementar cadastro de novos usuários.

## Telas

Adicione abaixo as capturas de tela do sistema funcionando.

| Login | Lista de tarefas |
|---|---|
| ![Tela de login](docs/prints/login.png) | ![Lista de tarefas](docs/prints/lista.png) |

| Formulário de tarefa | Tarefa concluída e botão Reabrir |
|---|---|
| ![Formulário](docs/prints/formulario.png) | ![Tarefa reaberta](docs/prints/reabrir.png) |

## Tecnologias usadas

| Parte | Tecnologia |
|---|---|
| Linguagem | Python 3 |
| Framework back-end | Flask |
| Páginas | HTML e Jinja2 |
| Estilização | Tailwind CSS e CSS |
| Banco de dados | MySQL |
| Conexão com o banco | mysql-connector-python |
| Controle de versão | Git e GitHub |

## Como executar o projeto

### Pré-requisitos

- Python 3 instalado.
- MySQL Server e MySQL Workbench.
- Git instalado.

### Passo a passo

**1. Clonar o repositório**

```bash
git clone https://github.com/richard1309/EsToDoList-Final.git
cd EsToDoList-Final
```

**2. Instalar as bibliotecas necessárias**

```bash
pip install flask mysql-connector-python
```

**3. Criar o banco de dados**

Abra o arquivo `scriptbd.sql` no MySQL Workbench e execute o script para criar o banco de dados e suas tabelas.

> **Atenção:** verifique o conteúdo do script antes de executá-lo. Ele pode apagar o banco `estodolist` e os dados existentes.

**4. Configurar a conexão com o banco**

No arquivo `database.py`, localize a função `conectar()` e configure os dados de acesso do seu MySQL:

- host;
- usuário;
- senha;
- nome do banco de dados.

**5. Executar o sistema**

No terminal do VS Code, execute:

```bash
python app.py
```

**6. Acessar no navegador**

Abra o navegador e acesse:

```text
http://localhost:5000
```

O login de teste está configurado no arquivo `app.py`, nas variáveis `ADMIN_EMAIL` e `ADMIN_SENHA`. Utilize os dados definidos localmente no código.

## Estrutura do projeto

```text
EsToDoList-Final/
├── static/
│   └── style.css
├── templates/
│   ├── mensagens.html
│   ├── base.html
│   ├── confirmar_exclusao.html
│   ├── erro404.html
│   ├── formulario.html
│   ├── index.html
│   └── login.html
├── app.py
├── database.py
├── image.png
├── scriptbd.sql
├── teste_banco.py
└── README.md
```

## Rotas do sistema

| Rota | Método | Funcionalidade |
|---|---|---|
| `/` | GET | Exibe a lista de tarefas |
| `/login` | GET e POST | Exibe o formulário e valida o acesso |
| `/logout` | GET | Encerra a sessão do usuário |
| `/adicionar` | GET e POST | Exibe o formulário e cadastra uma tarefa |
| `/editar/<id>` | GET e POST | Busca e atualiza uma tarefa |
| `/concluir/<id>` | POST | Altera o status para Concluída |
| `/reabrir/<id>` | POST | Altera o status para Pendente |
| `/excluir/<id>` | GET e POST | Exibe a confirmação e exclui uma tarefa |

## Banco de dados

O projeto utiliza o banco de dados `estodolist`, com a tabela `tarefa`.

| Coluna | Tipo | Descrição |
|---|---|---|
| `idTarefa` | INT | Chave primária com numeração automática |
| `nomeTarefa` | VARCHAR(30) | Nome da tarefa |
| `descricao` | VARCHAR(100) | Descrição da atividade |
| `categoria` | VARCHAR(30) | Categoria da tarefa |
| `dataPrazo` | DATE | Data limite para realização |
| `prioridade` | ENUM | ALTA, MEDIA ou BAIXA |
| `status` | ENUM | Pendente, Concluída ou Não realizada |

## Desafio da Aula 19: Reabrir tarefa

**O problema:**

Antes da implementação dessa funcionalidade, quando uma tarefa era concluída, não havia uma opção para voltar seu status para Pendente. Isso dificultava a correção de uma conclusão feita por engano ou o retorno de uma atividade que ainda precisava ser realizada.

**Como resolvi:**

- **Em `database.py`:** foi criada a função `reabrir_tarefa()`, responsável por atualizar o status da tarefa no banco de dados, utilizando o comando SQL `UPDATE`.

- **Em `app.py`:** foi criada a rota `/reabrir/<id>`, que busca a tarefa e verifica se ela existe e se está com o status Concluída antes de permitir a alteração. A rota aceita somente POST para realizar a mudança de estado por meio de uma ação enviada pelo formulário.

- **Em `index.html`:** foi implementada uma condição para exibir o botão Reabrir somente quando a tarefa estiver concluída, evitando que ele apareça em tarefas pendentes.

**O que aprendi / maior dificuldade:**

Com essa funcionalidade, aprendi a trabalhar com atualização de dados no MySQL, criação de rotas no Flask e condições nos templates Jinja2. Minha maior dificuldade foi integrar corretamente a rota, a função do banco de dados e o botão na interface.

## Limitações conhecidas

- A chave secreta da sessão, a senha do MySQL e as credenciais do administrador precisam ser protegidas por variáveis de ambiente antes de uma publicação na internet.
- O sistema possui apenas um usuário de teste, sem funcionalidade de cadastro de novos usuários.
- O sistema ainda não possui publicação na internet (deploy).
- Não há funcionalidade de busca e filtros avançados para localizar tarefas.

## Próximos passos

- [ ] Publicar o sistema na internet (deploy).
- [ ] Proteger as credenciais utilizando variáveis de ambiente.
- [ ] Implementar cadastro de usuários.
- [ ] Adicionar filtros por categoria, prioridade e prazo.
- [ ] Implementar busca de tarefas pelo nome.

## Autor

**Richard Emanuel Alves Jardim**

- GitHub: https://github.com/richard1309

---

*Projeto desenvolvido para fins educacionais nas unidades curriculares de Projetos de Software I, Programação Back-end e Banco de Dados do SENAI/SESI Itapeva.*