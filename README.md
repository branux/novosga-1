# Novo SGA

Suporte ao sistema de gerenciamento de filas.


## Instalação

### Via Composer

Criar projeto:

    composer create-project "novosga/novosga:^2.1" novosga2

Execute o comando de instalação do aplicativo e siga as instruções:

    export APP_ENV=prod
    export LANGUAGE=pt_BR
    export DATABASE_URL="mysql://user:pass@localhost:5432/novosgadb"
    
    bin/console novosga:install


### Via Docker

Documentação no agente docker do Novo SGA oficial - docker repository:(https://github.com/novosga/docker/tree/master/novosga-2.1).

### Via Git

Operação clonada:

    git clone https://github.com/novosga/novosga.git novosga2

Em seguida, siga as instruções de instalação do Composer.


### Instalação

Para instalação, você precisa configurar as seguintes variáveis de ambiente antes de executar o `novosga:install` comando:

**Base de dados**

- DATABASE_URL

**Usuário padrão**

- NOVOSGA_ADMIN_USERNAME
- NOVOSGA_ADMIN_PASSWORD
- NOVOSGA_ADMIN_FIRSTNAME
- NOVOSGA_ADMIN_LASTNAME

**Unidade padrão**

- NOVOSGA_UNITY_NAME
- NOVOSGA_UNITY_CODE

**Prioridade padrão 0**

- NOVOSGA_NOPRIORITY_NAME
- NOVOSGA_NOPRIORITY_DESCRIPTION

**Prioridade padrão 0 1**

- NOVOSGA_PRIORITY_NAME
- NOVOSGA_PRIORITY_DESCRIPTION

**Local de atendimento padrão**

- NOVOSGA_PLACE_NAME

Mais detalhes me envie uma mensagem que ajudo a você instalar e a atender melhor este projeto: branux@gmail.com
