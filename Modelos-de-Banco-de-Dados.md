# Conceitual

![modelagem_conceitual](https://github.com/user-attachments/assets/92e38a12-1890-4ca0-b644-165d96888b4a)

# Lógica

![modelagem_logica](https://github.com/user-attachments/assets/bb486e02-a34d-450d-a153-6748a2a9e0be)

# Física

`CREATE DATABASE fresh_photo;`  
`USE fresh_photo;`  
`CREATE TABLE usuario(`  
`id INT PRIMARY KEY AUTO_INCREMENT,`  
`nome VARCHAR(100) NOT NULL,`  
`usuario VARCHAR(20) NOT NULL,`  
`senha VARCHAR(100) NOT NULL,`  
`email VARCHAR(100) NOT NULL`  
`);`  
`CREATE TABLE postagem(`  
`id INT PRIMARY KEY AUTO_INCREMENT,`  
`id_usuario INT NOT NULL,`  
`foto VARCHAR(255) NOT NULL,`  
`legenda VARCHAR(50),`  
`receita VARCHAR(1000),`  
`categoria VARCHAR(20) NOT NULL,`  
`data_postagem DATE DEFAULT(NOW()),`  
`FOREIGN KEY (id_usuario) REFERENCES usuario(id)`  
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