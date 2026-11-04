## Dicionário de dados

### Table: alunos

| Campo | Tipo | Restrições | Descrição |
|-------|------|-----------|-----------|
| `id` | INT | PRIMARY KEY / UNIQUE AUTOINCREMENT | ID item |
| `nome` | VARCHAR(100) | NOT NULL | Nome do Aluno |
| `matricula` | VARCHAR(20) | NOT NULL | Matricula do Aluno |
| `email` | VARCHAR(150) | NOT NULL | Email do Aluno |
| `data_cad` | TIMESTAMP | NOT NULL | Data de cadastro |

### Table: livros

| Campo | Tipo | Restrições | Descrição |
|-------|------|-----------|-----------|
| `id` | INT | PRIMARY KEY / UNIQUE AUTOINCREMENT | ID do item |
| `titulo` | VARCHAR(150) | NOT NULL | Título do Livro |
| `autor` | VARCHAR(100) | NOT NULL | Autor do Livro |
| `ano_publicacao` | YEAR | NOT NULL | Ano de publicação |
| `data_cad` | TIMESTAMP | NOT NULL | Data de cadastro |

### Table: emprestimos

| Campo | Tipo | Restrições | Descrição |
|-------|------|-----------|-----------|
| `id` | INT | PRIMARY KEY / UNIQUE AUTOINCREMENT | ID do item |
| `id_aluno` | INT | FOREIGN KEY / NOT NULL | ID do aluno que pegou o empréstimo |
| `data_emprestimo` | DATE | NOT NULL | Data que foi realizado o empréstimo |
| `data_devolucao` | DATE | NOT NULL | Data de devolução do emprestimo |
| `data_cad` | TIMESTAMP | NOT NULL | Data de cadastro |

### Table: itens_emprestimo

| Campo | Tipo | Restrições | Descrição |
|-------|------|-----------|-----------|
| `id_emprestimo` | INT | FOREIGN KEY / NOT NULL | ID do emprestimo |
| `id_livro` | INT | FOREIGN KEY / NOT NULL | ID do livro do emprestimo |