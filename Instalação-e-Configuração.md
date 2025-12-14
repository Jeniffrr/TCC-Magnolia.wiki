# 🔧 Guia de Instalação e Configuração

## Pré-requisitos
Certifique-se de ter instalado:
* **PHP**: 8.2+
* **Node.js**: 18.0+
* **Composer**: 2.0+
* **XAMPP**: Para servidor Apache e banco MySQL.

---

## 📦 Passo a Passo

### 1. Clonar o Repositório
```bash
git clone https://github.com/Jeniffrr/TCC-Magnolia.git
cd tcc
```
### 2. Configuração do Banco de Dados
Inicie o Apache e MySQL no XAMPP.

Crie um banco chamado `hospital_db` via phpMyAdmin ou terminal.

### 3. Configurando o Backend (Laravel)
```bash
cd api
composer install
copy .env.example .env
php artisan key:generate
```
Edite o arquivo `.env` com suas credenciais:
```bash
DB_DATABASE=hospital_db
DB_USERNAME=root
DB_PASSWORD=
APP_URL=http://localhost:8000
FRONTEND_URL=http://localhost:5173
```
Rode as migrações e seeders:
```bash
php artisan migrate
php artisan db:seed
php artisan serve
```
### 4. Configurando o Frontend (React)

Em um novo terminal:
```bash
cd spa
npm install
npm run dev
```
## ⚙️ Acesso Inicial
Após rodar os seeders, utilize o administrador padrão:

* **Email**: `j@gmail.com`

* **Senha**: `12345678`

* **Nota**: Será necessário configurar o 2FA no primeiro login