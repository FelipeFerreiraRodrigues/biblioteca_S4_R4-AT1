CREATE TABLE alunos (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    matricula VARCHAR(20) NOT NULL,
    email VARCHAR(150),
    data_cad TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE livros (
    id SERIAL PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    autor VARCHAR(100) NOT NULL,
    ano_publicacao INTEGER NOT NULL,
    data_cad TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE emprestimos (
    id SERIAL PRIMARY KEY,
    id_aluno INTEGER NOT NULL REFERENCES alunos(id),
    data_emprestimo DATE NOT NULL,
    data_devolucao DATE NOT NULL,
    data_cad TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE itens_emprestimo (
    id SERIAL PRIMARY KEY,
    id_emprestimo INTEGER NOT NULL REFERENCES emprestimos(id),
    id_livro INTEGER NOT NULL REFERENCES livros(id)
);

INSERT INTO alunos (nome, matricula, email) VALUES ('Felipe', '676767', 'felipe@gmail.com');
INSERT INTO alunos (nome, matricula, email) VALUES ('Eduardo', '424242', 'eduardo@gmil.com');
INSERT INTO alunos (nome, matricula, email) VALUES ('Breno', '414141', 'breno@gmail.com');

INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Homem-Aranha: A última caçada de Kraven','J.M. DeMatteis','1987');
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Batman: Terra de Ninguém','Bob Gale','1999');
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Pra quem os sinos dobram','Ernest Hemingway','1940');
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Vingadores: Guerras Secretas','Vários autores','2015');
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Batman: A Morte da Família','Scott Snyder','2013');
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('JoJos Bizarre Adventure - Parte 7 Vol 3','Hirohiko Araki','2004');
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Darth Bane: A Regra de Dois','Drew Karpyshyn','2007');
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Star Wars: A Velha República - Revan','Drew Karpyshyn','2011');
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Powerslave: Um Clássico do Iron Maiden','Stjepan Juras','2021');
INSERT INTO livros (titulo, autor, ano_publicacao) VALUES ('Attack On Titan Vol 8','Hajime Isayama','2012');

INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (1,'2026-01-03','2026-01-13');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (2,'2026-01-03','2026-01-08');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (1,'2026-01-12','2026-01-15');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (1,'2026-01-15','2026-01-24');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (3,'2026-01-13','2026-01-23');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (3,'2026-01-23','2026-01-30');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (1,'2026-02-02','2026-02-09');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (2,'2026-02-02','2026-02-13');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (2,'2026-02-14','2026-02-25');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (1,'2026-02-13','2026-01-17');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (1,'2026-02-17','2026-02-22');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (3,'2026-02-10','2026-01-15');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (1,'2026-02-15','2026-01-20');
INSERT INTO emprestimos (id_aluno, data_emprestimo, data_devolucao) VALUES (2,'2026-03-08','2026-03-18');


SELECT titulo, autor FROM livros;
SELECT * FROM emprestimos ORDER BY data_emprestimo ASC;
