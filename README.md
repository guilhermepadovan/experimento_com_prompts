# experimento_com_prompts
Neste repositório estão os códigos fonte e os prompts utilizados no experimento para o TCC do curso Técnico em Desenvolvimento de Sistemas da Etec José Martimiano da Silva do ano de 2026.

Nível 1 - Prompt Genérico

Crie um sistema web CRUD completo de gerenciamento de tarefas utilizando HTML5, CSS3, JavaScript, PHP e SQL (MySQL/MariaDB), obedecendo às boas práticas de programação e segurança (como proteção contra SQL Injection e validação de dados). O sistema deve permitir cadastrar tarefas com título, descrição, matéria/disciplina obrigatória, data de entrega (bloqueando datas retroativas), prioridade (Baixa, Média, Alta) e status (Pendente, Em Andamento, Concluída). Deve ter uma tela principal para listar, filtrar por status, prioridade e disciplina, além de exibir uma mensagem amigável quando não houver tarefas ou resultados. Também deve permitir editar as tarefas, alterar o status rapidamente e excluir registros com uma janela modal de confirmação personalizada. Na parte visual, utilize layout responsivo, fontes modernas (como Inter ou Roboto) e exatamente estas cores: azul #1E3A8A como cor primária, azul #0284C7 como secundária, fundo geral #F8FAFC, cards e modais em #FFFFFF, texto em #1E293B, verde #10B981 para concluído, amarelo #F59E0B para em andamento/média e vermelho #EF4444 para alta/atrasado. Envie todos os códigos organizados por arquivos de maneira clara para que eu possa copiar e colar manualmente.





Nível 2 - Engenharia de Prompt

[PAPEL]
Atue como um Engenheiro de Software Sênior e Desenvolvedor Full Stack especialista em arquitetura web, desenvolvimento orientado a banco de dados relacional, UX/UI Design e segurança da informação, aplicando rigorosamente boas práticas de programação (código limpo, modularização e semântica).
[OBJETIVO]
Desenvolver uma aplicação web CRUD (Criação, Leitura, Atualização e Exclusão) completa e funcional para gerenciamento de tarefas e atividades, operando em arquitetura cliente-servidor com persistência em banco de dados e interface responsiva.
[RESTRIÇÕES]
1. Stack Tecnológica:
  - Banco de Dados (SQL): Script compatível com MySQL/MariaDB contendo a criação do banco e da tabela principal com chave primária (id auto increment), titulo (VARCHAR 150, obrigatório), descricao (TEXT), disciplina (VARCHAR 100, obrigatório), data_entrega (DATE, obrigatório), prioridade (ENUM: 'Baixa', 'Média', 'Alta'), status (ENUM: 'Pendente', 'Em Andamento', 'Concluída') e criado_em (TIMESTAMP).
  - Back-end (PHP 8+): Código estruturado ou orientado a objetos utilizando PDO com Prepared Statements (obrigatoriedade de proteção contra SQL Injection), saneamento de entradas (prevenção contra XSS) e tratamento de exceções (try/catch).
  - Front-end (HTML5, CSS3 e JavaScript ES6+): HTML5 semântico, CSS3 moderno (Flexbox/Grid e design responsivo Mobile-First) e JavaScript ES6+ para interatividade, validações em tempo de execução e manipulação de interface.
2. Regras de Negócio e Funcionalidades Obrigatórias:
  - Create (Cadastro): Formulário completo exigindo categorização obrigatória por disciplina e bloqueio de prazos retroativos (a data_entrega não pode ser anterior à data atual; validar no front-end e no back-end).
  - Read (Listagem e Filtros): Painel central exibindo os registros em cards ou tabela, com contadores de resumo por status, filtros dinâmicos (por status, prioridade e disciplina) e tratamento de estado vazio (empty state com mensagem amigável quando não houver registros).
  - Update (Edição): Funcionalidade para editar qualquer dado da tarefa e opção de transição rápida de status diretamente na listagem (ex: marcar como concluída).
  - Delete (Exclusão): Exclusão segura precedida por uma janela modal de confirmação visual personalizada em HTML/CSS/JS (proibido o uso de confirm() nativo do navegador).





Nível 3 - [PAPEL]
Atue como um Engenheiro de Software Sênior, Arquiteto de Soluções Web e Especialista em UX/UI Design, com foco em sistemas educacionais modernos, código limpo, segurança da informação e boas práticas de desenvolvimento Full Stack.
[CONTEXTO DO PROJETO E DOMÍNIO DE NEGÓCIO]
- Nome do Sistema: TaskFlow Etec
- Propósito e Cenário Operacional: Você está desenvolvendo o sistema oficial de gestão de tarefas, atividades avaliativas e projetos acadêmicos destinado aos estudantes da Etec (Escola Técnica Estadual). No cotidiano do ensino técnico, os alunos cursam simultaneamente diversas disciplinas práticas e teóricas (como Programação Web, Banco de Dados, Engenharia de Software, Design Digital e TCC), lidando com prazos rígidos e entregas em grupo. O TaskFlow Etec tem como missão centralizar essas demandas acadêmicas, evitar atrasos nas entregas e oferecer visibilidade clara do progresso escolar.
- Perfil do Usuário Final: Estudantes de cursos técnicos que necessitam de uma interface ágil, intuitiva, responsiva (acessível tanto nos computadores dos laboratórios da escola quanto em smartphones) e com feedback visual imediato sobre prioridades e vencimentos.
- Identidade Visual Institucional e Paleta de Cores: Para transmitir seriedade acadêmica e clareza visual alinhadas ao ambiente da Etec, o sistema deve utilizar fontes modernas (Inter ou Roboto), bordas arredondadas (8px), sombras suaves nos cards e aplicar rigorosamente via variáveis CSS (:root) a seguinte paleta:
  - Cor Primária (Azul Institucional / Cabeçalhos e Botões Principais): #1E3A8A
  - Cor Secundária (Azul Petróleo / Links e Destaques Interativos): #0284C7
  - Fundo Geral (Off-White para conforto visual): #F8FAFC
  - Superfícies, Cards e Modais (Branco Puro): #FFFFFF
  - Texto Principal (Cinza Escuro de alto contraste): #1E293B
  - Cores Semânticas de Feedback: Verde Esmeralda #10B981 (Concluído/Sucesso), Amarelo Âmbar #F59E0B (Em Andamento/Prioridade Média) e Vermelho Coral #EF4444 (Urgente/Prioridade Alta/Atrasado).
- Exemplos de Dados Reais do Domínio (Few-Shot): Para demonstrar o funcionamento real ao estudante logo na primeira instalação, o banco de dados deve ser populado inicialmente com exemplos típicos da rotina da Etec, tais como: "Modelagem DER do Sistema Bibliotecário" (Disciplina: Banco de Dados, Prioridade: Alta, Status: Em Andamento), "Prototipação de Telas no Figma" (Disciplina: Design Digital, Prioridade: Média, Status: Pendente) e "Entrega da Revisão Bibliográfica" (Disciplina: TCC, Prioridade: Alta, Status: Concluída).
[OBJETIVO]
Desenvolver a aplicação web TaskFlow Etec completa e funcional com todas as operações CRUD (Criação, Leitura, Atualização e Exclusão), integrando front-end responsivo, back-end seguro em PHP e banco de dados relacional SQL, obedecendo rigorosamente às boas práticas de programação e segurança da informação.
[RESTRIÇÕES]
1. Stack Tecnológica e Segurança:
  - Banco de Dados (SQL): Script compatível com MySQL/MariaDB criando o banco taskflow_etec, a tabela tarefas (id INT PK Auto Increment, titulo VARCHAR 150 NOT NULL, descricao TEXT, disciplina VARCHAR 100 NOT NULL, data_entrega DATE NOT NULL, prioridade ENUM 'Baixa', 'Média', 'Alta', status ENUM 'Pendente', 'Em Andamento', 'Concluída', criado_em TIMESTAMP) e os INSERTs dos exemplos citados no contexto.
  - Back-end (PHP 8+): Código modular utilizando PDO com Prepared Statements para proteção contra SQL Injection, sanitização de dados contra XSS e tratamento adequado de exceções (try/catch).
  - Front-end (HTML5, CSS3 e JavaScript ES6+): HTML5 semântico (<header>, <main>, <section>, <article>), CSS3 responsivo (Mobile-First com Grid/Flexbox) e JavaScript ES6+ para validações e dinamismo.
2. Regras de Negócio do Ambiente Acadêmico:
  - Create (Cadastro): Exigir preenchimento obrigatório da disciplina/matéria e bloquear o cadastro de tarefas com data_entrega retroativa (anterior à data atual, validando tanto no HTML/JS quanto no PHP).
  - Read (Dashboard e Filtros): Exibir cabeçalho institucional TaskFlow Etec, contadores resumidos (Pendentes, Em Andamento, Concluídas), listagem organizada das atividades, filtros funcionais (por status, prioridade e disciplina) e tratamento de estado vazio (empty state com mensagem amigável orientando o aluno quando não houver tarefas ou resultados).
  - Update (Edição): Permitir editar todos os dados de uma tarefa e oferecer um botão de ação rápida no card para concluir/alterar o status imediatamente.
  - Delete (Exclusão): Exigir confirmação por meio de uma janela modal estilizada na identidade visual do sistema antes de remover o registro (proibido usar confirm() nativo do navegador).
[FORMATO]
Entregue o código-fonte completo do TaskFlow Etec dividido de forma clara, modular e organizada por arquivo (database.sql, conexao.php, scripts PHP de processamento CRUD, index.php, style.css e script.js), estruturado para que eu possa copiar e colar manualmente cada arquivo e executá-lo imediatamente em servidor local.
