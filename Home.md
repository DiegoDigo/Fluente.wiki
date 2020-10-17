# O que é Fluente?

Cada aplicativo tem regras de negócios e validações, e você provavelmente precisará manter todos os erros e notificações que aconteceram e enviá-los para algum lugar, talvez para sua IU.

Fluente implementa o padrão de notificação e ajuda você a rastrear tudo o que acontece, consolidando suas notificações e facilitando o acesso e a manipulação.

# Notificações
Você quer acompanhar tudo o que aconteceu em suas aulas? Simples! Basta herdar da classe Notificável e você poderá AdicionarNotificações e verificar se sua classe é válida.

# Design by Contracts
Cada vez que você adiciona uma condição (IF) ao seu código, você aumenta sua complexidade, e se dermos uma olhada, existem algumas condições que podemos evitar, condições que verificam se a string está vazia, por exemplo. Então, por que não movemos para uma função, testamos e reutilizamos? Foi isso que fizemos!

Você pode usar a classe Contrato para especificar que alguma propriedade é necessária, tem um comprimento máximo ou mesmo para comparar valores. Se alguma especificação do seu contrato falhar, ele adicionará automaticamente uma notificação à sua classe.


# Fail Fast Validations

Não quer que nada de ruim chegue ao seu domínio? Fail Fast Validations é uma forma de validar as entradas à medida que seus dados chegam, falhando imediatamente.

Você pode usar o contrato validável para garantir que sua aula seja validada.
