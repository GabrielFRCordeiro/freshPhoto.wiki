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
btn_cadastrar | Envio de formulário de cadastro | button | Cadastrar, Home, Outro Perfil, Perfil, Seguindo
btn_login | Envio de formulário de login | button | Login, Home, Outro Perfil, Perfil, Seguindo
btn_voltar | Volta para página anterior | button | Cadastrar, Desenvolvimento, Login, Minha Conta
form_cadastrar | Formulario de cadastro de usuario | form | Cadastrar
form_login | Formulario de login de usuario | form | Login
img_preview | Exibe imagem inserida em input | img, div | Cadastrar, Perfil
modal_config_nav | Exibe configurações na navegação | div | Home, Outro Perfil, Perfil, Seguindo
modal_entrar_nav | Exibe botões de entrar na navegação | div | Home, Outro Perfil, Perfil, Seguindo
parallax | Adição de parallax no fundo | div | Cadastrar, Desenvolvimento, Home, Login, Minha Conta, Outro Perfil, Perfil, Seguindo
t_field_email | Entrada de email | input | Cadastrar
t_field_login | Entrada de usuario ou email | input | Login
t_field_nome | Entrada de nome | input | Cadastrar
t_field_receita | Entrada de receita | input | Perfil
t_field_senha | Entrada de senha | input | Login, Cadastrar, Minha Conta
t_field_usuario | Entrada de usuario | input | Cadastrar
user_img | Imagem de perfil do usuario | img | Cadastrar, Minha Conta, Outro Perfil, Perfil
user_nome | Nome real do usuario | h2 | Minha Conta, Outro Perfil, Perfil
user_usuario | Nome de usuario do usuario | p | Minha Conta, Outro Perfil, Perfil
