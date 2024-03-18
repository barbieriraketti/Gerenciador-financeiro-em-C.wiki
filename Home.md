# Gerenciador Financeiro em C

Bem-vindo à wiki do Gerenciador Financeiro em C! Esta wiki serve como uma documentação para o projeto Gerenciador Financeiro desenvolvido em linguagem C.

## Introdução

O Gerenciador Financeiro em C é um aplicativo de linha de comando que permite aos usuários realizar operações básicas de gerenciamento financeiro, como fazer depósitos, verificar saldo, registrar gastos, e gerar relatórios históricos.

## Funcionalidades

O projeto oferece as seguintes funcionalidades principais:

1. **Depósito**: Permite ao usuário realizar depósitos em sua conta.
2. **Saldo Total**: Permite ao usuário verificar o saldo total de sua conta.
3. **Compras/Contas**: Permite ao usuário registrar seus gastos em diferentes categorias, como Moradia, Estudos, Alimentação, Trabalho e Transporte.
4. **Histórico**: Oferece opções para visualizar o histórico de gastos mensais por categoria e o histórico anual de todas as transações.
5. **Sair**: Encerra o programa.

## Estrutura do Código

O código-fonte do projeto está organizado da seguinte forma:

- `main.c`: Contém a função principal `main()` e o menu principal do programa.
- `funcoes.c`: Contém as implementações das funções utilizadas para operações financeiras, como fazer depósitos, registrar gastos e gerar relatórios.
- `extrato_arquivo.txt`: Arquivo para armazenar as transações financeiras.
- `saldo.txt`: Arquivo para armazenar o saldo da conta do usuário.
- Arquivos HTML: Arquivos gerados para relatórios históricos.

## Como Compilar e Executar

Para compilar o projeto, é necessário ter um compilador de C instalado no sistema. Você pode compilar o projeto executando o seguinte comando no terminal:

gcc main.c funcoes.c -o gerenciador_financeiro


Para executar o programa, basta digitar:

./gerenciador_financeiro
