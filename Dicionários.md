# Dicionário de dados

Variavel | Nome | Tipo | Descrição | Domínio | Possui valores nulos? | Anotações
-- | -- | -- | -- | -- | -- | --
ID do usuário | id / id_usuario | int | Número para identificar diferentes usuários no sistema | 001-999 | não |  
Nome completo | nome | varchar | Nome real do usuário | A-Z | não |  
Nome do usuário | usuario | varchar | Nome para usuários se identificarem no sistema | Mínimo de 8 caracteres | não |  
Senha | senha | varchar | Conjunto de caracteres usado por um usuário para se autenticar no sistema | Mínimo de 8 caracteres, incluindo 1 letra maiúscula, 1 letra minúscula, 1 número e 1 caracter especial | não |  
Email | email | varchar | Endereço de e-mail do usuário |   | não |  
ID da postagem | id / id_postagem | int | Número para identificar diferentes postagens no sistema | 001-999 | não |  
Foto | foto | varchar | Caminho de uma foto postada no sistema | Endereço da foto no sistema | não |  
Legenda da postagem | legenda | varchar | Texto da legenda de uma foto postada |   | sim |  
ID da receita | id / id_receita | int | Número para identificar diferentes receitas no sistema | 001-999 | não |  
Categoria | categoria | varchar | Qual comida aparece na foto postada |   | não |  
Data da postagem | data_postagem | timestamp | Data e horário de quando a postagem foi realizada |   | não |  
ID do comentário | id / id_comentario | int | Número para identificar diferentes comentários no sistema | 001-999 | não |  
Texto do comentário | texto | varchar | Texto do comentário de uma foto postada |   | não |  
Data do comentário | data_comentario | timestamp | Data e horário de quando o comentário foi realizado |   | não |  
ID da curtida | id / id_curtida | int | Número para identificar diferentes curtidas no sistema | 001-999 | não |  
Data da curtida | data_curtida | timestamp | Data e horário de quando a curtida foi realizada |   | não |  
Texto da receita | texto | varchar | Texto da receita de uma foto postada |   | sim |  


# Dicionário de ids

Id | Descrição | Tag | Telas
-- | -- | -- | --
form_login | Formulario de login de usuario | form | Login
t_field_login | Entrada de usuario ou email | input | Login
t_field_senha | Entrada de senha | input | Login, Cadastrar
btn_login | Envio de formulário de login | button | Login
form_cadastrar | Formulario de cadastro de usuario | form | Cadastrar
t_field_nome | Entrada de nome | input | Cadastrar
t_field_usuario | Entrada de usuario | input | Cadastrar
t_field_senha | Entrada de senha | input | Cadastrar
t_field_email | Entrada de email | input | Cadastrar
btn_cadastrar | Envio de formulário de cadastro | button | Cadastrar
user_img | Imagem de perfil do usuario | img | Perfil
user_nome | Nome real do usuario | h2 | Perfil
user_usuario | Nome de usuario do usuario | p | Perfil
