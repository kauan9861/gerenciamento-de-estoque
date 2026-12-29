# Gerenciamento de Estoque

Sistema de terminal (CLI) desenvolvido em Python para cadastro, listagem e busca de produtos, com persistência de dados em arquivo JSON.

Projeto pessoal criado para praticar lógica de programação, funções, estruturas de dados e manipulação de arquivos em Python.

## Funcionalidades

- Cadastrar produtos
- Listar os produtos cadastrados
- Buscar um produto pelo nome
- Salvar os dados localmente em `db.json`, para que permaneçam disponíveis ao fechar e reabrir o programa
- Tratar a ausência do arquivo de dados ou um JSON inválido, iniciando com uma lista vazia

## Tecnologias

- Python 3
- Biblioteca padrão `json`
- Nenhuma dependência externa

## Como executar

Com o Python instalado, clone o repositório e execute o programa na pasta do projeto:

```bash
git clone https://github.com/kauan9861/gerenciamento-de-estoque.git
cd gerenciamento-de-estoque
python main.py
```

Em alguns sistemas, o comando pode ser `python3 main.py`.

Ao iniciar, o programa exibe um menu no terminal:

```text
1 - Cadastrar produto
2 - Listar produtos
3 - Buscar produto
0 - Sair
```

## Estrutura do projeto

```text
gerenciamento-de-estoque/
├── main.py   # Menu e funções do sistema
└── db.json   # Dados dos produtos cadastrados
```

Os produtos são armazenados no `db.json` dentro da chave `dados`, como uma lista de registros com os campos `nome` e `idade`.

## O que aprendi com este projeto

- Organização do código em funções com responsabilidades separadas
- Uso de listas e dicionários para representar registros
- Leitura e escrita de arquivos JSON
- Tratamento de erros com `try/except`
- Construção de um menu interativo no terminal

## Próximos passos

- [ ] Renomear o campo `idade` para um campo de estoque, como `quantidade`, e adicionar preço e categoria
- [ ] Permitir editar e excluir produtos
- [ ] Validar as entradas do usuário para evitar erros ao digitar valores inválidos
- [ ] Melhorar a busca para aceitar parte do nome, sem diferenciar maiúsculas e minúsculas
- [ ] Formatar a listagem de produtos de forma mais amigável
- [ ] Migrar a persistência de JSON para SQLite ou PostgreSQL

## Autor

**Kauan Araújo Amaral**

Estudante de Análise e Desenvolvimento de Sistemas, com interesse em desenvolvimento em Python, automação e Inteligência Artificial.

- GitHub: https://github.com/kauan9861
- LinkedIn: https://www.linkedin.com/in/kauan-araújo-815457247
