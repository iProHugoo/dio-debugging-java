# Debugging em Java

> Exercício de depuração em Java: uma calculadora de médias da turma.

| | |
|---|---|
| **Origem** | Curso: Java Debugging, da DIO |
| **Situação** | Concluído (2024) |
| **Tecnologias** | Java · Eclipse |

## Sobre o projeto

Depurar é rodar o programa passo a passo para ver o que acontece por dentro, em vez de adivinhar onde está o erro. Este repositório tem dois programas pequenos, feitos para treinar isso no Eclipse.

## Os programas

| Classe | O que faz | O que se aprende |
|---|---|---|
| `Main` | Chama três métodos em cadeia (`a`, `b` e `c`) e imprime a pilha de chamadas | Ler a pilha: quem chamou quem, e em que linha |
| `CalculadoraDeMedias` | Pede a nota de quatro alunos e mostra a média da turma | Usar pontos de parada e acompanhar as variáveis a cada volta da repetição |

```mermaid
flowchart LR
    A[main] --> B["a()"] --> C["b()"] --> D["c()"]
    D --> E[Thread.dumpStack<br>imprime o caminho até aqui]
```

## Como treinar

1. Importe a pasta `debugging` no Eclipse.
2. Abra a `CalculadoraDeMedias` e clique duas vezes na margem, ao lado de uma linha da repetição, para criar um ponto de parada.
3. Rode com **Debug As → Java Application**.
4. Avance com **F6** (linha a linha) ou **F5** (entra no método) e veja os valores mudarem na aba **Variables**.

## Como rodar

**Precisa de:** Java 11 ou mais novo.

```bash
javac -encoding UTF-8 -d bin $(find debugging/src -name '*.java')
java -cp bin debugging.CalculadoraDeMedias
java -cp bin debugging.Main
```

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
