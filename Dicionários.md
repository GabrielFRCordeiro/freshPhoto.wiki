# Dicionário de dados

Variavel | Nome | Tipo | Descrição | Domínio | Possui valores nulos? | Anotações
-- | -- | -- | -- | -- | -- | --
ID do usuário | id / id_usuario | int | Número para identificar diferentes usuários no sistema | 001-999 | não |  
Nome completo | nome | varchar | Nome real do usuário | A-Z | não |  
Nome do usuário | usuario | varchar | Nome para usuários se identificarem no sistema | Mínimo de 8 caracteres | não |  
Senha | senha | varchar | Conjunto de caracteres usado por um usuário para se autenticar no sistema | Mínimo de 8 caracteres, incluindo 1 letra maiúscula, 1 letra minúscula e 1 número | não |  
Email | email | varchar | Endereço de e-mail do usuário |   | não |  
ID da postagem | id / id_postagem | int | Número para identificar diferentes postagens no sistema | 001-999 | não |  
Foto | foto | varchar | Caminho de uma foto postada no sistema | Endereço da foto no sistema | não |  
Receita | receita | varchar | Receita da postagem | A-Z | sim |  
Categoria | categoria | enum | Qual comida aparece na foto postada | Bolo, Fruta, Dia-a-dia, Fast food, Fruto do mar, Legumes, Bebidas, Caldo, Sopa, Pizza, Massa, Hamburger, Salgado, Graos, Vegano, Carne, Laticinio, Legume, Sobremesa, Gelado  | não |  
Data da postagem | data_postagem | timestamp | Data e horário de quando a postagem foi realizada |   | não |  
ID da tabela seguindo | id | int | Número para identificar relacionamento entre usuários no sistema | 001-999 | não |  
ID do usuário seguidor | seguidos_id | int | Número para identificar usuário que segue outro no sistema | 001-999 | não |  
ID do usuário seguido | seguido_id | int | Número para identificar usuário seguido por outro no sistema | 001-999 | não |  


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
