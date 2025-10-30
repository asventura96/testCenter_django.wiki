## 🧱 Arquitetura do Sistema

### 📁 Estrutura de Pastas (simplificada)
```
testCenter_django/
│
├── core/                # Configurações principais do projeto
├── apps/
│   ├── exames/          # Módulo de gerenciamento de exames
│   ├── usuarios/        # Módulo de autenticação e perfis
│   └── relatorios/      # Módulo de relatórios e dashboards
│
├── static/              # Arquivos estáticos
├── templates/           # Templates HTML
└── manage.py
```

### 🔗 Principais Dependências
- **Django 5**
- **django-bootstrap5**
- **pytest-django**
- **graphviz** (para diagramas)