# Configuração inicial da aplicação

Esses passos devem ser seguidos no ambiente de desenvolvimento ou produção, para que o projeto funcione.

1. Instale os [requisitos](https://book.cakephp.org/4/en/installation.html#installation) do CakePHP 4.
2. Instale o gerenciador de dependências [composer](https://getcomposer.org/download/).
3. Baixe o projeto: `git clone https://github.com/arthusantiago/KeyAnyWhere.git`
4. Instale as dependências:
    - Ambiente de desenvolvimento: `composer install`
    - Ambiente de produção: `composer install --no-dev`
5. Instale o SGBD de sua preferência e a extensão PDO dele no PHP. Recomendo o Postgres e nesse [post](https://avds.eti.br/redes-de-computadores/linux/como-instalar-o-postgre-e-agadmin-no-linux/217/) ensino como instalar.
6. Crie banco de dados que será usado.

## Ambiente de desenvolvimento

Essas são as configurações necessárias para executar o projeto no ambiente de desenvolvimento.

1. Na pasta `config/`, crie o arquivo `config/app.php` copiando o conteúdo do arquivo `config/app.exemple.php`. No começo do arquivo você deve fazer o import da classe do SGBD escolhido.
2. Como estamos em ambiente de desenvolvimento, podemos criar o arquivo `config/app_local.php` copiado o conteúdo do arquivo `config/app_local.exemplo.php`. As configurações que estiverem nele irão sobrescrever o arquivo `config/app.php`.
3. No arquivo `config/app_local.php`, na propriedade `Datasources`, você deve inserir as configurações do banco de dados. A [documentação](https://book.cakephp.org/4/en/quickstart.html#database-configuration) do CakePHP é uma boa ajuda nessa parte.
4. Na pasta `config/`, crie o arquivo `.env` a partir do arquivo `config/.env.example`. Esse arquivo deve conter as variáveis de ambiente que são utilizadas pela aplicação no **ambiente de desenvolvimento**. Os segredos vêm vazios no exemplo: preencha `SECURITY_SALT`, `KEY_CRIPTOGRAFIC` e `CONFIG_INICIAL_TOKEN` com valores gerados por você (seção 'Gerando chaves de segurança').
5. Execute as migrations do BD: `php bin/cake.php migrations migrate`
6. Você pode utilizar o servidor WEB interno do CakePHP para executar o projeto: `php bin/cake.php server`
7. No primeiro acesso, abra `http://localhost:8765/users/config-inicial?token=<CONFIG_INICIAL_TOKEN>` (troque `<CONFIG_INICIAL_TOKEN>` pelo valor do seu `.env`) para seguir o tutorial inicial. Veja a seção 'Token da configuração inicial'.

### Dados para testes

Execute as Seeds na ordem:

1. Tenha um usuário cadastrado
2. `php bin/cake.php migrations seed --seed=CategoriasSeed`
3. `php bin/cake.php migrations seed --seed=EntradasSeed`
Todas as entradas seram vinculadas a usuário ID 1

### Minificação de assets

Ao fazer modificações nos arquivos `.js` e `.css`, você deve executar via CLI, a ferramenta interna de minificação:

`composer run-script minificar-assets`

## Ambiente de produção

Este é um **exemplo** de passos a conseguir para a aplicação executar em produção. Fique a vontade para fazer do seu jeito.

1. Seguir os passos listados na seção 'Configuração inicial da aplicação'.
2. Neste [post](https://avds.eti.br/programacao/postgresql-em-producao/451/) dou algumas dicas de como configurar o banco de dados com segurança em Produção.
3. Instalar o Apache2 ([post](https://avds.eti.br/programacao/instalando-o-apache2-e-configurando-ssl-tls/399/)).
    * A pasta `webroot/` deve ser o DocumentRoot do site. No arquivo de configuração do site (ex.:`/etc/apache2/sites-enabled/000-default.conf`), insira a configuração `DocumentRoot /var/www/html/webroot`.
4. **É OBRIGATÓRIO** que você configure o SSL/TLS no seu domínio. Nesse [post](https://avds.eti.br/programacao/instalando-o-apache2-e-configurando-ssl-tls/399/) eu ensino como fazer isso.
5. Configure variáveis de ambiente.
Há diferentes maneiras de criá-las, uma delas é criar as variaveis dentro do Apache. [post](https://avds.eti.br/programacao/configurando-variaveis-de-ambiente-no-apache/411/)
Para gerar as chaves de segurança (`SECURITY_SALT`, `KEY_CRIPTOGRAFIC` e `CONFIG_INICIAL_TOKEN`), leia a seção 'Gerando chaves de segurança'. Leia o arquivo de configuração `config/app.php` e veja quais variáveis são utilizadas na função `env()`.
6. Executando a CLI do CakePHP em produção.
Dependendo de como você configura as variáveis de ambiente, a CLI do CakePHP não consegue enxerga-lás.
Dentro do arquivo `config/app.php`, você precisa passar como segundo parâmetro da função `env()` o valor da variável de ambiente, exemplo: `env('MINHA_VAR_AMB', 'valorDaVarAmb')`.
Isso deve ser feito **temporariamente**, somente durante o processo de deploy. Depois de executar tudo o que precisava na CLI do CakePHP, remova do arquivo `config/app.php` todos os valores das variáveis.
7. Execute as migrations do DB: `php bin/cake.php migrations migrate`
8. Execute  os passos da seção "Catálogo de senhas insegura".
9. Permissões de acesso
    * Usando o Apache, sete o `www-data` como dono e grupo da pasta: `sudo chown -R www-data:www-data /var/www/html/`
    * Permissões gerais da aplicação: `sudo chmod -R 750 /var/www/html/`
    * Permissões das pastas `/var/www/html/tmp/` e `/var/www/html/logs/`. Instale o utilitário setfacl `sudo apt install acl` e siga o capítulo [Permissions](https://book.cakephp.org/4/en/installation.html#permissions) da documentação do CakePHP.
10. No primeiro acesso, abra `https://<seu-dominio>/users/config-inicial?token=<CONFIG_INICIAL_TOKEN>` para seguir o tutorial inicial. Veja a seção 'Token da configuração inicial'.

## Token da configuração inicial

A configuração inicial cria o primeiro usuário, que é o administrador (root), e o segundo fator de autenticação dele. Ela fica acessível sem login enquanto o sistema não está configurado. Por isso, só abre com o token definido na variável de ambiente `CONFIG_INICIAL_TOKEN`: sem ele, quem acessasse primeiro uma instalação recém-feita viraria administrador.

1. Gere um token com no mínimo 32 caracteres (seção 'Gerando chaves de segurança') e defina-o em `CONFIG_INICIAL_TOKEN`, junto com as outras variáveis de ambiente.
2. Abra `https://<seu-dominio>/users/config-inicial?token=<CONFIG_INICIAL_TOKEN>`. O token só precisa ir na URL uma vez: depois de conferido, ele fica guardado na sessão do navegador e libera as duas etapas (criação do usuário e ativação do 2FA).
3. Sem o token, com um token errado ou com um token de menos de 32 caracteres, a página responde "A configuração inicial não foi autorizada" (erro 403).

Depois que a configuração inicial termina, o token não abre mais nada. Você pode removê-lo das variáveis de ambiente.
