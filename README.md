# 🎓 Universidade Dot net

Sistema desenvolvido em **C# com .NET** com o objetivo de praticar o desenvolvimento de aplicações integradas ao **SQL Server**, utilizando uma estrutura organizada em diferentes camadas.

## 📋 Sobre o projeto

O Universidade Dot net é um projeto de aprendizado voltado ao desenvolvimento de aplicações desktop e à integração entre aplicações .NET e bancos de dados relacionais.

O projeto busca aplicar conceitos de organização de código, separação de responsabilidades, manipulação de dados e comunicação com o banco de dados utilizando C#.

## 🛠️ Tecnologias utilizadas

- **C#** – Linguagem de programação.
- **.NET** – Plataforma de desenvolvimento.
- **SQL Server** – Sistema gerenciador de banco de dados.
- **Visual Studio Community** – Ambiente de desenvolvimento.

## 🏗️ Estrutura do projeto

A solução está organizada em quatro projetos principais:

| Projeto | Responsabilidade |
|---|---|
| `UniveridadeDotnet.View` | Camada responsável pela interface e interação com o usuário. |
| `UniversidadeDotnet.Data` | Camada responsável pelo acesso e comunicação com o banco de dados. |
| `UniversidadeDotnet.Models` | Contém as classes que representam as entidades e os dados do sistema. |
| `UniversidadeDotnet.Repository` | Responsável pela organização das operações de acesso e manipulação dos dados. |

Essa divisão permite separar as responsabilidades da aplicação, facilitando a manutenção, a organização e a evolução do código.

## ⚙️ Pré-requisitos

Para executar o projeto, é necessário ter instalado:

- Visual Studio.
- .NET SDK compatível com a solução.
- SQL Server.
- SQL Server Management Studio (SSMS), recomendado para gerenciamento do banco de dados.

## 🚀 Como executar

1. Clone este repositório:

   ```bash
   git clone https://github.com/Hannover22/UniveridadeDotnet.git
   ```

2. Abra a solução `UniveridadeDotnet.slnx` no Visual Studio.

3. Certifique-se de que o SQL Server esteja instalado e em execução.

4. Configure a conexão com o banco de dados de acordo com o ambiente local.

5. Verifique se o banco de dados e as tabelas necessários estão disponíveis.

6. Compile a solução e execute o projeto `UniveridadeDotnet.View`.

## 🎯 Objetivos de aprendizado

- Desenvolver aplicações utilizando C# e .NET.
- Aprender a realizar conexões entre .NET e SQL Server.
- Trabalhar com operações de banco de dados.
- Aplicar separação de responsabilidades.
- Organizar projetos utilizando uma arquitetura em camadas.
- Praticar conceitos de desenvolvimento de software.

## 👨‍💻 Autor

Desenvolvido por [Hannover22](https://github.com/Hannover22).

----

*Projeto desenvolvido com finalidade educacional e de aprendizado em desenvolvimento de software.*
