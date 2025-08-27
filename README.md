# Sistema de Gerenciamento de Usuários - Django

Um sistema completo de autenticação e gerenciamento de usuários desenvolvido com Django Framework, apresentando interface moderna e funcionalidades robustas de segurança.

## Funcionalidades

- **Autenticação Completa**: Login, logout e registro de usuários
- **Gerenciamento de Senhas**: Alteração e redefinição segura de senhas
- **Reset por Email**: Sistema de recuperação de senha via email
- **Interface Moderna**: Design responsivo com gradientes e animações
- **Validações Robustas**: Validação de formulários server-side
- **Segurança**: Proteção CSRF, validadores de senha configuráveis
- **Experiência do Usuário**: Navegação intuitiva e mensagens claras

## Tecnologias Utilizadas

- **Backend**: Python 3.13+ / Django 5.2.5
- **Frontend**: HTML5, CSS3 (Design responsivo)
- **Banco de Dados**: SQLite (desenvolvimento) / PostgreSQL (produção)
- **Segurança**: CSRF Protection, Password Validation, Session Management
- **Email**: Sistema configurável (Console/SMTP)

## Instalação e Configuração

### Pré-requisitos

- Python 3.13 ou superior
- pip (gerenciador de pacotes Python)
- Git

### Passo a Passo

1. **Clone o repositório**

   ```bash
   git clone ...
   cd django-user-management
   ```

2. **Crie e ative o ambiente virtual**

   ```bash
   # Windows
   python -m venv .venv
   .venv\Scripts\activate

   # Linux/macOS
   python -m venv .venv
   source .venv/bin/activate
   ```

3. **Instale as dependências**

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure as variáveis de ambiente**

   # Edite o .env com suas configurações

   # Gere uma nova SECRET_KEY para produção

5. **Execute as migrações**

   ```bash
   cd awesome_website
   python manage.py migrate
   ```

6. **Crie um superusuário**

   ```bash
   python manage.py createsuperuser
   ```

7. **Inicie o servidor de desenvolvimento**

   ```bash
   python manage.py runserver
   ```

8. **Acesse a aplicação**
   - Dashboard: http://127.0.0.1:8000/dashboard/
   - Admin: http://127.0.0.1:8000/admin/
   - Login: http://127.0.0.1:8000/accounts/login/

## Configurações de Segurança

### Desenvolvimento vs Produção

**Desenvolvimento (.env):**

```bash
DEBUG=True
SECRET_KEY=sua-chave-de-desenvolvimento
ALLOWED_HOSTS=127.0.0.1,localhost
```

**Produção (.env):**

```bash
DEBUG=False
SECRET_KEY=chave-super-secreta-e-aleatoria
ALLOWED_HOSTS=seudominio.com,www.seudominio.com
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
```

### Variáveis de Ambiente Importantes

| Variável        | Descrição               | Valor Padrão           |
| --------------- | ----------------------- | ---------------------- |
| `SECRET_KEY`    | Chave secreta do Django | Deve ser alterada      |
| `DEBUG`         | Modo debug (True/False) | `True`                 |
| `ALLOWED_HOSTS` | Hosts permitidos        | `127.0.0.1,localhost`  |
| `EMAIL_BACKEND` | Backend de email        | `console.EmailBackend` |
| `LANGUAGE_CODE` | Idioma do sistema       | `pt-br`                |
| `TIME_ZONE`     | Fuso horário            | `America/Sao_Paulo`    |

## Estrutura do Projeto

```
django-user-management/
├── .env.example              # Template de configurações
├── .gitignore               # Arquivos ignorados pelo Git
├── requirements.txt         # Dependências Python
├── README.md               # Documentação
└── awesome_website/        # Projeto Django
    ├── manage.py          # Gerenciador Django
    ├── awesome_website/   # Configurações do projeto
    │   ├── settings.py   # Configurações principais
    │   ├── urls.py       # Roteamento principal
    │   └── wsgi.py       # WSGI para produção
    └── users/            # App de usuários
        ├── forms.py      # Formulários customizados
        ├── views.py      # Lógica de negócio
        ├── urls.py       # URLs do app
        ├── models.py     # Modelos de dados
        └── templates/    # Templates HTML
            ├── base.html
            ├── users/
            │   ├── dashboard.html
            │   └── register.html
            └── registration/
                ├── login.html
                ├── password_change_form.html
                ├── password_reset_form.html
                └── ...
```

## Funcionalidades Detalhadas

### Sistema de Autenticação

- Login seguro com validação server-side
- Logout com proteção CSRF (método POST)
- Redirecionamentos configuráveis

### Gerenciamento de Senhas

- Alteração de senha para usuários autenticados
- Reset de senha via email com tokens seguros
- Validadores de senha configuráveis

### Interface do Usuário

- Design moderno com gradientes e glassmorphism
- Responsivo (desktop e mobile)
- Animações suaves e feedback visual
- Mensagens de erro e sucesso claras

### Segurança

- Proteção CSRF em todos os formulários
- Validação de entrada rigorosa
- Tokens de reset com expiração
- Configurações de segurança para produção

## Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## Licença

Este projeto está licenciado sob a MIT License - veja o arquivo [LICENSE](LICENSE) para detalhes.

## Contato

Seu Nome - Davi R. Frausino

Link do Projeto: www.linkedin.com/in/davi-r-frausino

## Agradecimentos

- [Django Framework](https://djangoproject.com/) pela excelente framework
- [Python](https://python.org/) pela linguagem versátil
- Comunidade open source pela inspiração

---

⭐ Se este projeto te ajudou, considere dar uma estrela no repositório!
