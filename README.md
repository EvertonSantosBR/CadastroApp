# CadastroApp — Cadastro de Usuários em Console (C# / .NET)

Aplicação de console em C# para cadastrar e listar usuários, com validação das entradas digitadas.

> **Status:** concluído · projeto de estudo de fundamentos de C# e .NET

## Objetivo

Praticar a base de qualquer sistema de cadastro: fluxo de menu, leitura e validação de entrada, armazenamento em memória e listagem dos registros, escrito em C# com o SDK do .NET.

## Funcionalidades

- Identificação do usuário no início (o programa não segue sem um nome)
- Menu com cadastro, listagem e saída
- Cadastro de pessoa com validação numérica da idade (`int.TryParse`), repetindo a pergunta até o valor ser válido
- Listagem dos usuários cadastrados, com aviso quando a lista está vazia
- Tratamento de opção inválida no menu

## Tecnologias

- C#
- .NET 9 (`net9.0`)
- Aplicação de console

## Estrutura

```
CadastroApp/
├── CadastroApp.csproj
├── CadastroApp.sln
└── src/
    └── CadastroEconsultas.cs   # menu, cadastro e listagem
```

## Como executar

Pré-requisito: [.NET SDK 9](https://dotnet.microsoft.com/pt-br/download).

```bash
git clone https://github.com/EvertonSantosBR/CadastroApp.git
cd CadastroApp
dotnet run
```

## Demonstração

<!-- Substitua por um print ou GIF do terminal -->
![Execução no terminal](docs/demo.png)

## Próximos passos

- Edição e remoção de cadastros
- Persistência em arquivo JSON ou banco SQLite
- Testes unitários com xUnit

## Autor

**Everton Ferreira dos Santos** — [LinkedIn](https://www.linkedin.com/in/evertonferreira7/) · [GitHub](https://github.com/EvertonSantosBR)
