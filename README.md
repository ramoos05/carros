# Carros

Catálogo de veículos com cadastro, login, páginas de detalhes e painel administrativo. Desenvolvi a aplicação durante um curso de Django e configurei a publicação em um servidor Linux na AWS EC2. Esse ambiente está desativado.

`Python` `Django` `PostgreSQL` `HTML` `CSS` `AWS EC2`

## Interface

<img width="1917" height="866" alt="Captura de tela 2026-10-13 221549" src="https://github.com/user-attachments/assets/238b6e8d-d71a-47ad-8bf9-fc772040389f" />
<img width="1917" height="863" alt="Captura de tela 2026-10-13 222825" src="https://github.com/user-attachments/assets/b3220a10-0d2b-4a0e-9cb4-c44bd4e4b13b" />
<img width="1917" height="861" alt="Captura de tela 2026-10-13 222847" src="https://github.com/user-attachments/assets/c4fb8c52-bcb8-48dc-bc70-7b86056c9201" />
<img width="1917" height="863" alt="Captura de tela 2026-10-13 222905" src="https://github.com/user-attachments/assets/b4b08e9b-02be-418f-a07d-f5e09a7f12d8" />

## Execução local no Windows

```powershell
git clone https://github.com/ramoos05/carros.git
cd carros

python -m venv venv
.\venv\Scripts\Activate.ps1

pip install -r requirements.txt

python manage.py migrate
python manage.py runserver

```

## Estrutura

| Diretório | Responsabilidade |
| --- | --- |
| `accounts/` | Cadastro e autenticação de usuários |
| `app/` | Configurações do Django |
| `cars/` | Catálogo e detalhes dos veículos |

## Autor

[Patrick Ramos](https://github.com/ramoos05) · [LinkedIn](https://www.linkedin.com/in/ramos-dev/)
