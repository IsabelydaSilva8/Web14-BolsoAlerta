# BolsoAlerta

O **BolsoAlerta** é uma aplicação web desenvolvida em Laravel para auxiliar no registro e na organização de chamadas de emergência e ocorrências.

## Funcionalidades

- Tela de login
- Listagem de ocorrências
- Registro de chamadas de emergência
- Área de chat
- Interface construída com Blade, Bootstrap e SASS

## Tecnologias utilizadas

- PHP 8.1+
- Laravel 10
- MySQL
- Blade
- Bootstrap
- Vite
- Composer
- npm

## Pré-requisitos

Certifique-se de possuir instalado em sua máquina:

- PHP 8.1 ou superior
- Composer
- Node.js e npm
- MySQL ou MariaDB
- Git

## Instalação

1. Clone o projeto:

```bash
git clone https://github.com
cd BolsoAlerta
```

2. Instale as dependências do PHP e do Node.js:

```bash
composer install
npm install
```

3. Crie o arquivo de ambiente:

```bash
cp .env.example .env
```

*(No Windows CMD, caso `cp` não esteja disponível, utilize: `copy .env.example .env`)*

4. Gere a chave da aplicação e crie o link simbólico de armazenamento (para exibir imagens):

```bash
php artisan key:generate
php artisan storage:link
```

## Configuração do banco de dados

1. Crie um banco de dados no MySQL (ex.: `bolsoalerta`) e configure as credenciais no arquivo `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=bolsoalerta
DB_USERNAME=root
DB_PASSWORD=
```

2. Execute as migrações:

```bash
php artisan migrate
```

Para recriar todas as tabelas em um banco novo:

```bash
php artisan migrate:fresh
```

> **Atenção:** o comando `migrate:fresh` apaga todas as tabelas e dados existentes no banco configurado.

## Executando o projeto

Em um terminal, inicie o servidor do Laravel:

```bash
php artisan serve
```

Em outro terminal, inicie o servidor de compilação do Vite:

```bash
npm run dev
```

### Rotas principais

- **Tela inicial:** `http://127.0.0.1:8000`
- **Listagem:** `http://127.0.0`
- **Emergência:** `http://127.0.0`
- **Chat:** `http://127.0.0`

## Estrutura principal

```text
app/                  Código da aplicação (Controllers, Models)
database/migrations/  Estrutura do banco de dados
resources/views/      Telas Blade
resources/js/         JavaScript
resources/sass/       Estilos SASS
routes/web.php        Rotas web
public/               Arquivos públicos
```

## Atualização do projeto

```bash
git pull origin main
composer install
npm install
php artisan migrate
php artisan optimize:clear
```

## Problemas comuns

### A chave da aplicação não está definida (`No APP_KEY variable was found`)
Verifique se o arquivo `.env` possui a linha `APP_KEY=` e execute:
```bash
php artisan key:generate
```

### Erro com Vite / Manifesto não encontrado
Certifique-se de que o servidor do Vite está em execução (`npm run dev`) ou gere os arquivos estáticos com:
```bash
npm run build
```

### Erro de conexão com o banco
Verifique as variáveis `DB_*` no arquivo `.env` e confirme que o serviço do MySQL está em execução.

### Página ou estilos não atualizam
```bash
php artisan optimize:clear
npm run dev
```

## Segurança

Nunca envie o arquivo `.env`, senhas, credenciais ou chaves privadas para o repositório. O arquivo `.env` deve permanecer listado no `.gitignore`.

## Licença

Este projeto utiliza o framework Laravel, distribuído sob a licença [MIT](https://opensource.org).

