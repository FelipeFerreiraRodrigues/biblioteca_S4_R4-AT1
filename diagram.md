```mermaid
---
title: Biblioteca
---
erDiagram

    ALUNOS {
        int ID PK "UNIQUE AUTOINCREMENT"
        varchar(100) nome "NOT NULL"
        varchar(20) matricula "UNIQUE NOT NULL"
        varchar(150) email
        timestamp data_cad "CURRENT_TIMESTAMP"
    }

    LIVROS {
        int ID PK "UNIQUE AUTOINCREMENT"
        varchar(150) titulo "NOT NULL"
        varchar(100) autor "NOT NULL"
        year ano_publicacao "NOT NULL"
        timestamp data_cad "CURRENT_TIMESTAMP"
    }

    EMPRESTIMOS {
        int ID PK "UNIQUE AUTOINCREMENT"
        int ID_Aluno FK "NOT NULL"
        date data_emprestimo "NOT NULL"
        date data_devolucao "NOT NULL"
        timestamp data_cad "CURRENT_TIMESTAMP"
    }

    ITENS_EMPRESTIMO {
        int ID_Emprestimo FK "NOT NULL"
        int ID_Livro FK "NOT NULL"
    }

ALUNOS ||--o{ EMPRESTIMOS : "Pega"
EMPRESTIMOS ||--|{ ITENS_EMPRESTIMO : "Possui"
LIVROS ||--o{ ITENS_EMPRESTIMO : "Esta em"
```