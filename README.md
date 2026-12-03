# Lista 7 — modelagem de classes (País)
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Modelando classes e utilizando conceitos recém-aprendidos 

LISTA DE EXERCÍCIOS 007 - Entregar
____________________________________

1) Escreva uma classe que represente um pais. Um pais é representado através dos atributos: código ISO 3166-1 (ex.: BRA), nome (ex.: Brasil), população (ex.: 193.946.886) e a sua dimensão em Km2 (ex.: 8.515.767,049). Além disso, cada pais mantém uma lista de outros países com os quais ele faz fronteira. 


   Escreva a classe em Java e forneça os seus membros a seguir:
   a) Construtor que inicialize o código ISO, o nome e a dimensão do pais;

   b) Métodos de acesso (getter/setter) para as propriedades código ISSO, nome, população e dimensão do pais;

   d) Um método que informe se outro pais é vizinho do pais que recebeu a mensagem;

   e) Um método que retorne a densidade populacional do pais;

------------------------------------------------------------------------------------------------------------
   BÔNUS) Crie um método que receba um pais como parâmetro e retorne a lista de vizinhos comuns aos dois países.
_______________________________________________________________________________________________________________

## O que pratiquei aqui
- Classe `Pais` (código ISO, nome, população, dimensão) com lista de países vizinhos
- Construtores, getters/setters e métodos sobre a lista de fronteiras
- `PaisMain` para executar

## Stack
- Java · projeto IntelliJ (sem Maven/Gradle)

## Como rodar
Sem build: abra a pasta no IntelliJ e rode `src/pais/PaisMain.java`.

## Por onde começar a ler
- [`src/pais/Pais.java`](src/pais/Pais.java) — modelo
- [`src/pais/PaisMain.java`](src/pais/PaisMain.java) — exemplo executável

## O que eu faria diferente hoje
- Sobrescrever `equals`/`hashCode` e testar com JUnit 5.
- Usar `record` e `Set` para os vizinhos.
