# Nankim Art School — Plataforma EAD 🎨

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github)
![Status](https://img.shields.io/badge/Status-MVP-yellow?style=for-the-badge)

</div>

A **Nankim Art School** é uma plataforma web de ensino a distância voltada ao desenho, à ilustração e às artes visuais. Desenvolvida como um Produto Mínimo Viável (MVP), integra a apresentação institucional da escola, a jornada de matrícula, o ambiente de aprendizagem e a administração acadêmica em uma aplicação front-end multipáginas.

**[Acessar o site publicado](https://jonathan3703226.github.io/ead-web-app/)**

> Projeto acadêmico demonstrativo. Os processos de autenticação, pagamento e gestão de dados são simulados no navegador.

## Índice

- [Objetivo](#objetivo)
- [Funcionalidades](#funcionalidades)
- [Fluxos de utilização](#fluxos-de-utilização)
- [Tecnologias](#tecnologias)
- [Arquitetura e estrutura](#arquitetura-e-estrutura)
- [Execução local](#execução-local)
- [Roteiro de demonstração](#roteiro-de-demonstração)
- [Privacidade e limitações](#privacidade-e-limitações)
- [Próximas etapas](#próximas-etapas)

## Objetivo

Oferecer uma jornada de aprendizagem artística estruturada, reduzindo a fragmentação de conteúdos e permitindo ao estudante acompanhar sua evolução. A solução também demonstra como a tecnologia pode apoiar a organização de cursos, o atendimento aos alunos e a gestão de uma escola de arte.

## Funcionalidades

### Ambiente público

- **Home:** apresentação da escola, proposta pedagógica, galeria e jornada de formação.
- **Quem Somos:** identidade institucional e metodologia de ensino.
- **Cursos:** catálogo, módulos expansíveis, perguntas frequentes, degustação e seleção de planos.
- **Contato:** formulário com validação de campos e confirmação visual simulada.
- Navegação responsiva, componentes reutilizáveis, alternância de tema, modais, termos de uso e consentimento de cookies.

### Autenticação e matrícula

- Modal único de login com identificação do perfil de aluno ou administrador.
- Cadastro com validação de campos, requisitos de senha e confirmação de senha.
- Controle de sessão e redirecionamento conforme o perfil.
- Recuperação de senha demonstrativa, sem envio real de e-mail.
- Separação entre cadastro e matrícula: criar uma conta não equivale a contratar um curso.
- Checkout com planos mensal, semestral e anual; cartão e, no plano mensal, PIX e boleto.
- Confirmação de matrícula simulada, sem processamento financeiro.

### Área do aluno e sala de aula

- Painel com curso ativo, progresso e retomada da última aula.
- Organização das aulas por módulos, navegação entre conteúdos e marcação de conclusão.
- Exercícios, checklists e materiais complementares.
- Comentários e dúvidas públicas ou privadas, com edição e exclusão pelo autor.
- Reporte de problemas técnicos e notificações internas.
- Perfil com atualização cadastral e alteração de senha.
- Visualização e impressão de certificado demonstrativo após a conclusão da formação, conforme as regras locais da aplicação.

### Painel administrativo

| Módulo | Recursos |
| --- | --- |
| Visão geral | Indicadores (KPIs), dúvidas e reportes recentes |
| Gestão de alunos | Listagem, controle de matrícula, bloqueio e exclusão |
| Central de dúvidas | Consulta, resposta do instrutor, edição e exclusão |
| Suporte | Consulta de reportes técnicos e alteração de status |
| CMS | Criação, edição e exclusão de cursos, módulos e aulas, com validação e rascunhos |
| Comunicação | Notificações vinculadas a ações administrativas |

## Fluxos de utilização

```mermaid
flowchart TD
    A[Visitante] --> B[Site institucional]
    B --> C[Catálogo de cursos]
    B --> D[Login ou cadastro]
    D --> E{Perfil}
    E -->|Aluno| F[Área do aluno]
    F --> G{Matrícula ativa?}
    G -->|Não| H[Checkout demonstrativo]
    H --> G
    G -->|Sim| I[Sala de aula]
    I --> J[Progresso e exercícios]
    J --> K[Certificado demonstrativo]
    E -->|Administrador| L[Painel administrativo]
    L --> M[Alunos, CMS, dúvidas e reportes]
```

O diagrama representa a jornada geral; a degustação possui um fluxo próprio de acesso demonstrativo.

## Tecnologias

| Tecnologia | Aplicação |
| --- | --- |
| HTML5 | Estrutura das páginas e formulários |
| CSS3 | Estilos, variáveis, layouts responsivos e temas |
| JavaScript ES6+ (Vanilla JS) | DOM, eventos, validação, regras de negócio e componentes dinâmicos |
| Tailwind CSS via CDN | Classes utilitárias em interfaces específicas |
| Font Awesome e Google Fonts | Ícones e tipografia |
| Web Storage API | Persistência local e controle de sessão |
| Git e GitHub | Versionamento e publicação via GitHub Pages |

Não há necessidade de instalar Node.js ou executar um processo de build para abrir o MVP. Alguns recursos externos, incluindo fontes, ícones, Tailwind e geração de QR Code demonstrativo, dependem de conexão com a internet.

## Arquitetura e estrutura

A aplicação utiliza uma arquitetura front-end multipáginas, com separação entre marcação, estilos e comportamento. Componentes como menus, rodapés e modais são inseridos dinamicamente por JavaScript. Os scripts são organizados por responsabilidade funcional.

```text
ead-web-app/
├── index.html          # Home
├── quem-somos.html     # Institucional
├── cursos.html         # Catálogo e planos
├── contato.html        # Atendimento
├── area-aluno.html     # Painel do estudante
├── sala-de-aula.html   # Ambiente de aprendizagem
├── meu-perfil.html     # Perfil e certificados
├── admin.html          # Administração e CMS
├── css/                # Estilos globais e específicos
├── js/                 # Lógica da aplicação
│   ├── global.js       # Componentes globais e tema
│   ├── login.js        # Login e cadastro
│   ├── auth.js         # Verificação local de sessão
│   ├── checkout.js     # Planos e matrícula simulada
│   ├── area-aluno.js   # Painel e progresso
│   ├── sala-de-aula.js # Conteúdo e interações
│   ├── meu-perfil.js   # Perfil e certificados
│   ├── admin.js        # Administração e CMS
│   ├── menu-aluno.js   # Navegação e notificações
│   ├── reportar.js     # Reportes técnicos
│   ├── cookies.js      # Consentimento
│   ├── termos.js       # Termos de uso
│   ├── home.js
│   ├── cursos.js
│   ├── quem-somos.js
│   └── contato.js
├── assets/             # Imagens, vídeos, ícones e favicon
└── README.md
```

### Persistência de dados

- `localStorage`: cadastros, matrículas, progresso, conteúdo do CMS, comentários, notificações e preferências.
- `sessionStorage`: sessão de autenticação e estados temporários.
- `nankim_db`: chave de armazenamento da base local de usuários.
- `nankim_sessao`: chave de armazenamento da sessão.

A persistência é restrita ao navegador e à origem da aplicação. Não existe sincronização entre dispositivos ou usuários em navegadores distintos.

## Execução local

1. Clone o repositório:

   ```bash
   git clone https://github.com/jonathan3703226/ead-web-app.git
   cd ead-web-app
   ```

2. Abra a pasta no Visual Studio Code.
3. Instale a extensão **Live Server**, caso ainda não esteja instalada.
4. Abra `index.html` com a opção **Open with Live Server**.

Alternativamente, com Python 3 instalado:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000` no navegador.

## Roteiro de demonstração

1. Apresente a Home, a metodologia e o catálogo de cursos.
2. Abra o modal de login e crie uma conta de aluno com dados fictícios.
3. Selecione um plano e conclua a matrícula demonstrativa, sem efetuar pagamento real.
4. Acesse a Área do Aluno, abra uma aula, marque uma atividade e observe o progresso.
5. Envie uma dúvida ou um reporte técnico fictício.
6. Encerre a sessão e utilize o cartão **Acesso Administrativo (Demo)** no modal de login para preencher as credenciais de teste.
7. Apresente os indicadores, a gestão de alunos, as dúvidas, os reportes e o CMS.
8. Retorne à conta do aluno no mesmo navegador e observe os efeitos das alterações locais.

## Privacidade e limitações

**Este MVP não deve ser utilizado como plataforma comercial de produção.**

- Não possui backend, banco de dados remoto ou gateway de pagamento.
- As credenciais administrativas de demonstração estão disponíveis no código e no modal de login; senhas e dados locais não constituem armazenamento seguro.
- As verificações de acesso são realizadas no cliente e podem ser contornadas por manipulação do armazenamento do navegador.
- Não utilize dados pessoais reais, senhas reutilizadas, cartões reais ou códigos PIX/boleto para realizar pagamentos.
- O formulário de contato e a recuperação de senha exibem confirmações simuladas, sem envio efetivo de mensagens.
- O certificado é demonstrativo e não representa emissão acadêmica validada por um servidor.
- O consentimento de cookies e os termos de uso são recursos de interface; não comprovam conformidade integral com a LGPD.
- Há recursos de acessibilidade, como rótulos de formulário e controles de teclado em partes da interface, mas não foi realizada certificação de conformidade WCAG.

## Próximas etapas

Propostas de evolução para uma versão de produção:

- [ ] Implementar backend e banco de dados relacional.
- [ ] Adotar autenticação segura, hash de senhas e autorização no servidor.
- [ ] Integrar gateway de pagamento e confirmação por webhook.
- [ ] Implementar envio real de mensagens e recuperação de senha.
- [ ] Sincronizar progresso, conteúdo e notificações entre dispositivos.
- [ ] Realizar testes automatizados, auditorias de segurança, acessibilidade e privacidade.
- [ ] Implementar emissão e validação de certificados pelo servidor.

---

**Nankim Art School — Escola de Arte**

Projeto acadêmico de desenvolvimento web · MVP front-end

[Repositório GitHub](https://github.com/jonathan3703226/ead-web-app) · [LinkedIn — Jonathan Oliveira](https://www.linkedin.com/in/jonathan-oliveira-ads/)
