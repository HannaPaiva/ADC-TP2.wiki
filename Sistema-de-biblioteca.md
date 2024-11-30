
## Wiki do Projeto - Sistema de Biblioteca

### 1. Visão Geral do Projeto
Este projeto é um sistema de gerenciamento de biblioteca. Ele permite o gerenciamento de livros, leitores, empréstimos e funcionários. O sistema realiza operações de CRUD (Criar, Ler, Atualizar, Deletar) para cada entidade e oferece um menu interativo para a interação do usuário.

### 2. Repositório
#### Clonando o Repositório
Para começar a trabalhar no projeto, clone o repositório utilizando o seguinte comando:
```bash
git clone (https://github.com/HannaPaiva/ADC-TP2.git)
```

#### Estrutura de Ramos
O repositório segue uma estrutura de ramificação padrão com:
- **main**: A branch principal, onde o código em produção deve estar.
- **feature/*:** Para cada nova funcionalidade que está sendo desenvolvida, cria-se uma branch `feature` correspondente (exemplo: `feature/livros`).

#### Política de Commit
- Sempre faça commits pequenos e frequentes.
- A mensagem de commit deve ser clara e descritiva, por exemplo:
  - "Adicionado menu de gerenciamento de livros."
  - "Corrigido bug ao listar empréstimos."
  
#### Fluxo de Desenvolvimento
1. Crie uma branch `feature` a partir da branch para desenvolver uma nova funcionalidade.
2. Faça commits frequentes e envie para o repositório remoto com `git push`.
3. Abra um Pull Request (PR) quando a funcionalidade estiver pronta para ser revisada e integrada na `main`.
4. Após aprovação, o PR será mesclado à branch `main`.

### 3. Estrutura de Pastas

O projeto é estruturado da seguinte forma:

```
/root
│
├── app.py                # Arquivo principal que executa o menu do sistema.
├── db_connector.py       # Funções de conexão e desconexão com a base de dados.
├── menu_emprestimos.py   # Menu para gerenciar empréstimos.
├── menu_funcionarios.py  # Menu para gerenciar funcionários.
├── menu_leitor.py        # Menu para gerenciar leitores.
├── menu_livro.py         # Menu para gerenciar livros.
├── Issues.txt            # Ficheiro com as issues por resolver.
├── database/             # Contém os ficheiros de database
│   ├── base_de_dados     # Ficheiro da base de dados SQlite
├── FilterData/           # Package usada para filtrar os dados das queries
│   ├── FilterInput.py    # Verificação de erros de input 
│   ├── FilterOutput.py   # Transformação de dados para serem apresentados
├── Controller/           # Contém os controladores de negócios, onde a lógica de CRUD é implementada.
│   ├── emprestimos.py    
│   ├── funcionarios.py   
│   ├── leitor.py        
│   ├── livros.py        
└── README.md             # Arquivo com instruções gerais sobre o projeto.
```

### 4. Estruturas de Dados Usadas

#### Banco de Dados
O sistema utiliza **SQLite** como banco de dados, com a seguinte estrutura:

- **Tabela: `funcionarios`**
  - `id_funcionario` (INT, PK)
  - `nome` (TEXT)
  - `morada` (TEXT)
  - `telefone` (TEXT)
  - `nif` (TEXT)
  - `email` (TEXT)

- **Tabela: `livros`**
  - `isbn` (TEXT, PK)
  - `titulo` (TEXT)
  - `autor` (TEXT)
  - `categoria` (TEXT)
  - `ano_publicacao` (INTEGER)

- **Tabela: `leitores`**
  - `numero_leitor` (INT, PK)
  - `nome` (TEXT)
  - `morada` (TEXT)
  - `telefone` (TEXT)
  - `nif` (TEXT)
  - `email` (TEXT)

- **Tabela: `emprestimos`**
  - `id_emprestimo` (INTEGER, PK)
  - `livro_isbn` (TEXT, FK)
  - `numero_leitor` (INTEGER, FK)
  - `id_funcionario` (INTEGER, FK)
  - `data_emprestimo` (DATE)
  - `data_devolucao` (DATE, opcional)

### 5. Funcionalidades Principais
#### Gerenciamento de Livros
O menu de gerenciamento de livros permite que o usuário:
- **Adicionar um livro**
- **Listar livros cadastrados**
- **Pesquisar um certo livro através do seu ISBN**
- **Atualizar as informações de um livro**
- **Deletar um livro**

#### Gerenciamento de Leitores
Permite o gerenciamento de leitores, com as opções de:
- **Adicionar um leitor**
- **Listar leitores cadastrados**
- **Atualizar informações de leitores**
- **Deletar leitores**

#### Gerenciamento de Funcionários
Inclui as funções para:
- **Adicionar um funcionário**
- **Listar funcionários cadastrados**
- **Atualizar dados de funcionários**
- **Deletar funcionários**
- **Filtrar funcionários por critérios como nome, morada, telefone, etc.**

#### Gerenciamento de Empréstimos
Gerencia os empréstimos com as opções:
- **Adicionar um novo empréstimo**
- **Listar empréstimos**
- **Atualizar empréstimos**
- **Deletar um empréstimo**

### 6. Banco de Dados
O banco de dados utilizado é o **SQLite**. As funções de conexão e desconexão são fornecidas pelo módulo `db_connector.py`. As operações de CRUD são realizadas nas tabelas usando comandos SQL simples, como:

- `SELECT` para listar dados.
- `INSERT` para adicionar dados.
- `UPDATE` para atualizar dados existentes.
- `DELETE` para remover dados.

### 7. Esquema do Banco de Dados

Abaixo está um esquema simplificado do banco de dados:

```
Tabela: funcionarios
---------------------------
id_funcionario | nome | morada | telefone | nif | email

Tabela: livros
---------------------------
isbn | titulo | autor | categoria | ano_publicacao

Tabela: leitores
---------------------------
numero_leitor | nome | morada | telefone | nif | email

Tabela: emprestimos
---------------------------
id_emprestimo | livro_isbn | numero_leitor | id_funcionario | data_emprestimo | data_devolucao
```

### 8. Parâmetros Importantes do Projeto
- **Conexão com o banco de dados**: Todos os módulos dependem de uma conexão com o banco de dados, estabelecida e finalizada pelas funções `criar_conexao()` e `fechar_conexao()` no arquivo `db_connector.py`.
- **Formatos de Data**: A data de empréstimo e devolução segue o formato `DD-MM-YYYY`.
- **Entrada de Dados**: Certifique-se de que os dados fornecidos pelos usuários estejam no formato correto para evitar erros.


#### Git
- **Comandos básicos**:
  - `git clone <repo_url>`: Clonar o repositório.
  - `git checkout -b <branch_name>`: Criar e mudar para uma nova branch.
  - `git commit -m "<mensagem>"`: Comitar mudanças locais.
  - `git push origin <branch_name>`: Enviar mudanças para o repositório remoto.

#### Gerador de Documentação
Se você precisar gerar a documentação automaticamente, utilize ferramentas como **Sphinx** ou **MkDocs**.

### 11. Considerações Finais
Este sistema de biblioteca pode ser expandido com funcionalidades adicionais, como o gerenciamento de multas para leitores que não devolvem livros dentro do prazo ou a integração com uma interface gráfica (GUI). Certifique-se de testar as funcionalidades antes de fazer o merge de novas mudanças.
