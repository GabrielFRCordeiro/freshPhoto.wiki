# Conceitual

![modelagem_conceitual](https://github.com/user-attachments/assets/ac237881-77a2-444c-8771-df683705cd45)


# Lógica

![modelagem_logica](https://github.com/user-attachments/assets/e8d98fa7-e5b7-4cd4-a9e5-0fae0345d115)


# Física

`CREATE DATABASE fresh_photo;`  
`USE fresh_photo;`  
`CREATE TABLE usuario(`  
`id INT PRIMARY KEY AUTO_INCREMENT,`  
`nome VARCHAR(100) NOT NULL,`  
`usuario VARCHAR(20) NOT NULL UNIQUE,`  
`senha VARCHAR(100) NOT NULL,`  
`email VARCHAR(100) NOT NULL UNIQUE,`  
`foto VARCHAR(255)` 

`imagem_perfil VARCHAR(255)`

`status_usuario ENUM('ativo', 'inativo'),` 

`data_atualizacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` 

`);`  
`CREATE TABLE categoria(`  
`id INT PRIMARY KEY AUTO_INCREMENT,`  
`nome VARCHAR(20) NOT NULL UNIQUE`  
`);`  
`CREATE TABLE receita(`  
`id INT PRIMARY KEY AUTO_INCREMENT,`  
`texto VARCHAR(500) UNIQUE`  
`);`  
`CREATE TABLE postagem(`  
`id INT PRIMARY KEY AUTO_INCREMENT,`  
`id_usuario INT NOT NULL,`  
`id_categoria INT NOT NULL,`  
`foto VARCHAR(255) NOT NULL,`  
`legenda VARCHAR(50),`  
`id_receita INT,`  
`data_postagem DATE DEFAULT(NOW()),`  
`FOREIGN KEY (id_usuario) REFERENCES usuario(id),`  
`FOREIGN KEY (id_categoria) REFERENCES categoria(id),`  
`FOREIGN KEY (id_receita) REFERENCES receita(id)`  
`);`  
`CREATE TABLE comentario(`  
`id INT PRIMARY KEY AUTO_INCREMENT,`  
`id_usuario INT NOT NULL,`  
`id_postagem INT NOT NULL,`  
`texto VARCHAR(120) NOT NULL,`  
`data_comentario DATE DEFAULT(NOW()),`  
`FOREIGN KEY (id_usuario) REFERENCES usuario(id),`  
`FOREIGN KEY (id_postagem) REFERENCES postagem(id)`  
`);`  
`CREATE TABLE curtida(`  
`id INT PRIMARY KEY AUTO_INCREMENT,`  
`id_usuario INT NOT NULL,`  
`id_postagem INT NOT NULL,`  
`data_curtida DATE DEFAULT(NOW()),`  
`FOREIGN KEY (id_usuario) REFERENCES usuario(id),`  
`FOREIGN KEY (id_postagem) REFERENCES postagem(id)`  
`);`  
`CREATE TABLE imagens (`
    `id INT AUTO_INCREMENT PRIMARY KEY,`
    `usuario_id INT,`
    `caminho_imagem VARCHAR(255),`
    `FOREIGN KEY (usuario_id) REFERENCES usuario(id)`
`);`

`CREATE TABLE seguindo (`
    `id INT AUTO_INCREMENT PRIMARY KEY,`
    `seguidor_id INT,`
    `seguido_id INT,`
    `FOREIGN KEY (seguido_id) REFERENCES usuario(id),`
    `FOREIGN KEY (seguido_id) REFERENCES usuario(id)`
	`);`
  
`/* Usuario pesquisa por uma categoria de comida específica */`  
`/* trocar teste por categoria buscada */`  
`SELECT p.*, cat.nome`  
`FROM postagem p`  
`INNER JOIN categoria cat`  
`ON p.id_categoria=cat.id`  
`WHERE cat.nome='teste';`  
`/* Usuario pesquisa por um nome ou arroba de um usuário */`  
`/* trocar teste por palavra buscada */`  
`SELECT * FROM usuario`  
`WHERE usuario.nome LIKE '%teste%' OR usuario.usuario LIKE '%teste%';`  
`/* Usuario clica na foto e expandir */`  
`/* trocar 1 por id da foto clicada */`  
`SELECT * FROM postagem`  
`WHERE id=1;`  
`/* Usuario curte postagem */`  
`/* trocar 1 por id do usuario que curtiu */`  
`/* trocar 2 por id da postagem curtida */`  
`/* RECADO PRO BACK-END: isso só pode acontecer se essa combinação de id_usuario e id_postagem não existir na tabela curtida ainda */`  
`INSERT INTO curtida(id_usuario,id_postagem)`  
`VALUES(1,2);`  
`/* Usuario vê suas curtidas */`  
`/* trocar 1 por id do usuario que quer ver as curtidas */`  
`SELECT * FROM curtida`  
`WHERE id_usuario=1;`  
`/* Usuario remove curtida de postagem */`  
`/* trocar 1 por id da curtida a ser removida */`  
`DELETE FROM curtida`  
`WHERE id=1;`  
`/* Usuario comenta em postagem */`  
`/* trocar 1 por id do usuario que comentou */`  
`/* trocar 2 por id da postagem comentada */`  
`/* trocar teste por texto do comentario */`  
`INSERT INTO comentario(id_usuario,id_postagem,texto)`  
`VALUES(1,2,'teste');`  
`/* Usuario clica para ver comentários de uma postagem */`  
`/* trocar 1 por id da postagem que vai ter seus comentarios exibidos */`  
`SELECT * FROM comentario`  
`WHERE id_postagem = 1;`  
`/* Usuario posta foto sem legenda ou receita */`  
`/* trocar 1 por id do usuario que postou */`  
`/* trocar 2 por id da categoria da postagem */`  
`INSERT INTO postagem(id_usuario,id_categoria,foto)`  
`VALUES(1,2,'caminho');`  
`/* Usuario posta foto com legenda, mas sem receita */`  
`/* trocar 1 por id do usuario que postou */`  
`/* trocar 2 por id da categoria da postagem */`  
`/* trocar teste-legenda pela legenda postada */`  
`INSERT INTO postagem(id_usuario,id_categoria,foto,legenda)`  
`VALUES(1,2,'outro-caminho','teste-legenda');`  
`/* Usuario posta foto com receita, mas sem legenda */`  
`/* trocar teste-receita por receita */`  
`/* trocar 1 por id do usuario que postou */`  
`/* trocar 2 por id da categoria da postagem */`  
`/* trocar 3 por id da receita da postagem */`  
`INSERT INTO receita(texto)`  
`VALUES('teste-receita');`  
`INSERT INTO postagem(id_usuario,id_categoria,foto,id_receita)`  
`VALUES(1,2,'outro-caminho',3);`  
`/* Usuario posta foto com legenda e receita */`  
`/* trocar teste-receita por receita */`  
`/* trocar 1 por id do usuario que postou */`  
`/* trocar 2 por id da categoria da postagem */`  
`/* trocar teste-legenda pela legenda postada */`  
`/* trocar 3 por id da receita da postagem */`  
`INSERT INTO receita(texto)`  
`VALUES('teste-receita');`  
`INSERT INTO postagem(id_usuario,id_categoria,foto,legenda,id_receita)`  
`VALUES(1,2,'outro-caminho','teste-legenda',3);`  
`/* Usuario clica para ver receita de uma postagem */`  
`/* trocar 1 por id_receita da postagem clicada */`  
`SELECT texto FROM receita`  
`WHERE id=1;` 

`/* VIEWs para pesquisa */`  
`CREATE VIEW relatorio_de_usuarios AS SELECT`  
`U.nome, U.usuario, U.email, U.senha` 
`FROM usuario U;`  
 
`CREATE VIEW relatorio_de_receita AS SELECT`  
`R.texto, RU.nome`  
`FROM receita`  
`INNER JOIN usuario U`  
`ON RU.nome = U.nome;`  
 
`CREATE VIEW relatorio_de_postagem AS SELECT`  
`U.usuario, C.catg, P.legenda, P.data_postagem`  
`FROM postagem P`  
`INNER JOIN categoria C`  
`INNER JOIN usuario U`  
`ON C.catg = C.id`  
`ON U.usuario = U.id;`  
  
`CREATE VIEW get_cadastro AS SELECT`  
`usuario, email, senha FROM usuario;`  
  
`CREATE VIEW get_login AS SELECT`  
`usuario, email FROM usuario;`  
  
`/*Criando procedures*/`  
`delimiter //`  
  
`CREATE PROCEDURE login()`  
`BEGIN`  
`	SELECT usuario, email, senha FROM usuario;`  
`END //`  
  
`delimiter ;`  
  
`delimiter //`  
  
`CREATE PROCEDURE cadastrar()`  
`BEGIN`  
`	SELECT usuario, email FROM usuario;`  
`END //`  
  
`delimiter ;`  
  
`delimiter //`  
  
`CREATE PROCEDURE perfil()`  
`BEGIN`  
`	SELECT nome, usuario, foto FROM usuario;`  
`END //`  
  
`delimiter ;`  
  