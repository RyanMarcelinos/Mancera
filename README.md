# 📚 Mancera EduPlatform - Sistema de Gestão Educacional
[![Licença](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Ativo-brightgreen.svg)]()
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.0+-green.svg)](https://flask.palletsprojects.com/)
## 📋 Sobre o Projeto
O **Mancera EduPlatform** é uma plataforma educacional completa desenvolvida para gestão de cursos preparatórios. O sistema oferece uma solução integrada que permite aos alunos acessar videoaulas, materiais de estudo, realizar tarefas e acompanhar seu desempenho, enquanto oferece aos professores ferramentas eficientes para gerenciar conteúdo, corrigir atividades e monitorar o progresso dos estudantes.
## ✨ Funcionalidades Principais
### 👨‍🎓 **Para Alunos**
- 🔐 **Sistema de Login/Cadastro** - Autenticação segura com validação
- 🎬 **Videoaulas Organizadas** - Acesso a vídeos do YouTube por categorias e módulos
- 📄 **Materiais de Estudo** - Download de PDFs, apostilas e materiais complementares
- 📝 **Sistema de Tarefas** - Exercícios e redações com correção do professor
- 📊 **Acompanhamento de Notas** - Visualização de desempenho com gráficos
- 💬 **Chat com Professor** - Comunicação direta para tirar dúvidas
- 🔔 **Notificações** - Alertas sobre novas tarefas, correções e mensagens
- 👤 **Perfil Pessoal** - Gestão de dados e acompanhamento de progresso
### 👨‍🏫 **Para Professores**
- 📊 **Dashboard Completo** - Visão geral de alunos, tarefas e atividades
- 🎬 **Gestão de Vídeos** - Organização de videoaulas por módulos
- 📄 **Gestão de Materiais** - Upload e organização de arquivos de estudo
- 📝 **Criação de Tarefas** - Exercícios (0-10) e redações (0-1000)
- ✅ **Correção de Atividades** - Sistema de avaliação com feedback
- 👥 **Gestão de Alunos** - Controle de cadastros, ativação e progresso
- 💬 **Chat com Alunos** - Comunicação direta para suporte
- 📈 **Relatórios** - Análise de desempenho individual e geral
## 🛠️ Tecnologias Utilizadas
- **Backend**: [Python](https://python.org/) com [Flask](https://flask.palletsprojects.com/)
- **Banco de Dados**: [SQLite](https://sqlite.org/) - Banco de dados leve e eficiente
- **ORM**: [SQLAlchemy](https://www.sqlalchemy.org/) - Mapeamento objeto-relacional
- **Autenticação**: [Flask-Login](https://flask-login.readthedocs.io/) - Gerenciamento de sessões
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Ícones**: [Font Awesome](https://fontawesome.com/)
- **Gráficos**: [Chart.js](https://www.chartjs.org/)
- **Design**: Interface responsiva e moderna
## 🚀 Getting Started
### Pré-requisitos
Antes de começar, certifique-se de ter instalado:
- Python 3.8 ou superior
- pip (gerenciador de pacotes Python)
- Navegador web moderno
### Instalação e Configuração
1. **Clone o repositório**
   ```bash
   git clone https://github.com/seu-usuario/mancera-eduplatform.git
   cd mancera-eduplatform
   ```
2. **Configure o ambiente virtual**
   ```bash
   python -m venv venv
   source venv/bin/activate  # No Windows: venv\Scripts\activate
   ```
3. **Instale as dependências**
   ```bash
   pip install -r requirements.txt
   ```
4. **Configure o banco de dados com dados de exemplo**
   ```bash
   python mega_seed.py
   ```
5. **Execute a aplicação**
   ```bash
   python app.py
   ```
6. **Acesse o sistema**
   Abra seu navegador e acesse: `http://localhost:5000`
## 🎮 Contas de Teste
Para testar o sistema, utilize as credenciais abaixo:
### Professor
- **Email**: vitor@mancera.com
- **Senha**: professor123
### Aluno
- **Email**: patricia.fernandes@email.com
- **Senha**: aluno123
*Use estas credenciais para explorar todas as funcionalidades do sistema.*
## 📂 Estrutura do Projeto
```
mancera-eduplatform/
├── app.py               # Aplicação principal Flask
├── models.py            # Modelos de dados SQLAlchemy
├── mega_seed.py         # Script de população do banco
├── requirements.txt     # Dependências do projeto
├── instance/            # Banco de dados SQLite
│   └── mancera.db
├── static/              # Arquivos estáticos
│   ├── css/            # Estilos CSS
│   ├── js/             # Scripts JavaScript
│   └── uploads/        # Arquivos enviados
└── templates/           # Templates HTML (Jinja2)
    ├── base.html       # Template base
    ├── login.html      # Página de login
    ├── professor/      # Templates do professor
    └── student/        # Templates do aluno
```
## 🗄️ Modelo de Dados
O sistema utiliza SQLite com as seguintes tabelas principais:
| Tabela | Descrição |
|--------|-----------|
| **User** | Dados de alunos e professores |
| **Video** | Catálogo de videoaulas |
| **Material** | Materiais de estudo (PDFs, apostilas) |
| **Task** | Tarefas (exercícios e redações) |
| **TaskSubmission** | Submissões e notas dos alunos |
| **VideoComment** | Comentários nas videoaulas |
| **Message** | Mensagens do chat |
| **Notification** | Sistema de notificações |
## 📊 Sistema de Notas
O sistema suporta dois tipos de avaliação:
| Tipo | Escala | Classificação |
|------|--------|---------------|
| **Exercícios** | 0-10 | ≥7 Aprovado, ≥5 Recuperação, <5 Reprovado |
| **Redações** | 0-1000 | ≥900 Excelente, ≥700 Bom, ≥500 Regular, ≥300 Abaixo, <300 Insuficiente |
As notas são normalizadas para porcentagem (0-100%) para cálculo de médias e comparações.
## 🎯 Funcionalidades Avançadas
### Sistema de Notificações
- Novas tarefas disponíveis
- Correções de atividades
- Mensagens do professor/aluno
- Novos vídeos e materiais
### Chat em Tempo Real
- Comunicação direta professor-aluno
- Histórico de conversas
- Indicadores de mensagens não lidas
### Dashboard Inteligente
- Métricas de desempenho
- Gráficos de evolução
- Atividades recentes
- Lembretes de tarefas pendentes
### Segurança
- Senhas criptografadas com Werkzeug
- Proteção de rotas por tipo de usuário
- Validação de dados no backend
- Sessões seguras com Flask-Login
## 🔧 Comandos Úteis
### Resetar Banco de Dados
```bash
python mega_seed.py
```
### Executar em Modo Debug
```bash
flask run --debug
```
### Criar Apenas Estrutura (Banco Vazio)
```python
from app import app, db
with app.app_context():
    db.drop_all()
    db.create_all()
```
## 📈 Estatísticas do Seed
O script `mega_seed.py` popula o banco com:
| Entidade | Quantidade |
|----------|------------|
| Professor | 1 |
| Alunos | 35 (18 ativos, 17 inativos) |
| Vídeos | 40 (com links reais do YouTube) |
| Materiais | 25 |
| Tarefas | 23 (10 redações, 13 exercícios) |
| Submissões | 298 (202 corrigidas, 96 pendentes) |
| Comentários | 339 |
| Mensagens | 82 |
| Notificações | 249 |
## 🤝 Contribuição
Contribuições são sempre bem-vindas! Para contribuir:
1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/NovaFuncionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/NovaFuncionalidade`)
5. Abra um Pull Request
## 📞 Suporte e Contato
Para suporte técnico ou dúvidas sobre o projeto:
- **Desenvolvedor**: Ryan Marcelinos
- **GitHub**: [@RyanMarcelinos](https://github.com/RyanMarcelinos)
## 🏆 Demonstração
### Fluxo do Aluno
1. **Login** → **Dashboard** → **Assiste videoaulas** → **Baixa materiais** → **Realiza tarefas** → **Acompanha notas**
### Fluxo do Professor
1. **Login** → **Dashboard** → **Adiciona conteúdo** → **Cria tarefas** → **Corrige submissões** → **Acompanha alunos**
### Benefícios da Plataforma
- ✅ **Organização centralizada** de todo conteúdo educacional
- ✅ **Acompanhamento em tempo real** do progresso dos alunos
- ✅ **Comunicação direta** entre professor e alunos
- ✅ **Sistema de notas inteligente** com normalização automática
- ✅ **Interface moderna** e responsiva
- ✅ **Relatórios detalhados** para tomada de decisões
---
<div align="center">
**📚 Mancera EduPlatform - Educação de qualidade ao seu alcance! 📚**
*Desenvolvido com dedicacao para transformar a educacao*
[Star no GitHub](https://github.com/RyanMarcelinos) | [Reportar Bug](https://github.com/RyanMarcelinos/mancera-eduplatform/issues) | [Solicitar Feature](https://github.com/RyanMarcelinos/mancera-eduplatform/issues)
</div>
