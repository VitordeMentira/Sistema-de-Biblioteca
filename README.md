# Sistema-de-Biblioteca

Descrição da Aplicação

O Sistema de Gerenciamento de Biblioteca é uma aplicação desenvolvida em Java com interface de console interativa. O sistema permite o controle completo de acervo (livros físicos e digitais), cadastro de leitores, movimentação de empréstimos e devoluções com validação de estoque e geração de relatórios gerenciais.

Instruções para Compilação e Execução

Pré-requisitos

Java Development Kit (JDK) versão 11 ou superior instalado e configurado nas variáveis de ambiente (PATH).

1. Compilação

Abra o terminal na pasta raiz do projeto (onde se encontra o diretório src) e execute o comando abaixo para compilar todas as classes em um diretório bin:

javac -d bin -encoding UTF-8 src/model/*.java src/service/*.java src/app/*.java


2. Execução

Após a compilação sem erros, inicie o sistema executando a classe principal Main do pacote app:

java -cp bin app.Main


Principais Funcionalidades

Cadastro de Livros (RF01): Registro de livros físicos (com número de páginas e localização na estante) e livros digitais (com formato e tamanho em MB), impedindo códigos duplicados.

Cadastro de Usuários (RF02): Registro de usuários com código identificador único, nome, CPF e e-mail.

Consulta e Listagem de Livros (RF03): Busca por código identificador, busca parcial por título e listagem geral exibindo a quantidade disponível em estoque.

Empréstimo de Livros (RF04): Validação da existência do usuário e do livro, verificação de disponibilidade em estoque e baixa automática na quantidade disponível.

Devolução de Livros (RF05): Registro de devolução com atualização da data, encerramento do status do empréstimo e reposição automática do exemplar no estoque.

Consulta de Empréstimos (RF06): Listagem de empréstimos ativos e histórico de empréstimos por usuário específico (identificando ativos e devolvidos).

Relatórios Gerenciais (RF07): Exibição consolidada do total de títulos cadastrados, soma total de exemplares disponíveis, total de usuários, quantidade de empréstimos ativos e listagens detalhadas.

Estrutura de Pacotes e Recursos Java Utilizados

Organização em Pacotes (RI12)

model: Classes de domínio (Identificavel, Livro, LivroFisico, LivroDigital, Usuario, Emprestimo).

service: Regras de negócio e persistência em memória (RepositorioGenerico, Biblioteca).

app: Interface de console, menus e interação com o usuário (Main).

Recursos da Linguagem Aplicados

Entrada e Saída de Dados (RI01): Interação via console utilizando Scanner, System.out.print() e System.out.println(), com tratamento de exceções (NumberFormatException) para entradas inválidas.

Classes Wrapper (RI02) e Autoboxing/Unboxing (RI03): Utilização funcional de Integer, Double e Boolean nos atributos das entidades, com conversões automáticas nas operações aritméticas de atualização de estoque e verificações condicionais de status.

Laço for-each (RI04): Percorrimento de coleções nas operações de busca por código, filtro por título, listagens e cálculo de totais nos relatórios.

Herança, this, super e Polimorfismo (RI05 a RI08): Superclasse abstrata Livro estendida por LivroFisico e LivroDigital, utilizando this para atribuição de instância, super para invocação de construtores e reaproveitamento de métodos, além da sobrescrita (@Override) de getTipoLivro() e toString().

Classe Object (RI09): Sobrescrita de toString() para exibição formatada e de equals() / hashCode() para comparação lógica de entidades pelo código identificador.

Generics (RI10) e Coleções (RI11): Implementação da classe RepositorioGenerico<T extends Identificavel> encapsulando ArrayList<T>, garantindo reaproveitamento de código e segurança de tipos em tempo de compilação.
