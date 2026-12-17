<h1 align="center">Jogo da Vida de Conway</h1>

<p align="center">Simulação do autômato celular de John Conway, escrita em C e executada no terminal.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Linguagem-C-A8B9CC?style=flat-square&logo=c&logoColor=white" alt="Linguagem C">
  <img src="https://img.shields.io/badge/Interface-Terminal-black?style=flat-square" alt="Interface de terminal">
  <img src="https://img.shields.io/badge/Plataforma-Windows-0078D6?style=flat-square" alt="Windows">
  <img src="https://img.shields.io/badge/Licen%C3%A7a-MIT-green?style=flat-square" alt="Licença MIT">
</p>

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Regras](#regras)
- [Como executar](#como-executar)
- [Como jogar](#como-jogar)
- [Estrutura do código](#estrutura-do-código)
- [Limitações e próximos passos](#limitações-e-próximos-passos)
- [Autor](#autor)

## Sobre o projeto

O **Jogo da Vida**, criado pelo matemático John Horton Conway em 1970, mostra como regras simples podem gerar comportamentos complexos. Células vivas e mortas ocupam uma grade, e cada geração é calculada a partir da anterior.

Desenvolvi este projeto para praticar fundamentos de C: matrizes bidimensionais, funções, ponteiros, estruturas de controle e armazenamento de estados.

## Regras

O próximo estado de cada célula depende das suas oito vizinhas:

| Célula | Vizinhas vivas | Resultado |
|---|:---:|---|
| Viva | menos de 2 | Morre por isolamento |
| Viva | 2 ou 3 | Sobrevive |
| Viva | mais de 3 | Morre por superpopulação |
| Morta | exatamente 3 | Nasce |

Todas as células mudam ao mesmo tempo. As bordas não se conectam: posições fora do tabuleiro não contam como vizinhas.

## Como executar

**Requisitos:** Windows (o programa usa a biblioteca `conio.h`) e um compilador GCC, como o MinGW-w64.

```bash
git clone https://github.com/rsanguini/conway-game-of-life-c.git
cd conway-game-of-life-c
gcc src/main.c -o jogo.exe
.\jogo.exe
```

## Como jogar

1. Na tela inicial, digite `1` para começar. Outro número encerra o programa.
2. Informe quantas gerações deseja simular, de **1 a 99**.
3. Acompanhe a evolução do tabuleiro, atualizado a cada 2 segundos.
4. Pressione uma tecla para ver o histórico completo e o total de células vivas e mortas.
5. Escolha `1` para jogar novamente ou outro número para sair.

O tabuleiro tem **10 × 10 células** e começa preenchido aleatoriamente. `V` indica uma célula viva e `-` uma célula morta.

## Estrutura do código

```text
conway-game-of-life-c/
├── src/
│   └── main.c
├── .gitignore
├── LICENSE
└── README.md
```

| Função | Responsabilidade |
|---|---|
| `inicializarTabuleiro` | Sorteia o estado inicial das células |
| `contarVizinhos` | Conta as vizinhas vivas de uma célula |
| `simularGeracao` | Aplica as regras e calcula a próxima geração |
| `copiarTabuleiro` | Copia um estado, também usado no histórico |
| `imprimirTabuleiro` | Exibe o tabuleiro no terminal |
| `contarCelulas` | Totaliza células vivas e mortas |

## Limitações e próximos passos

- [ ] Separar o código em módulos.
- [ ] Funcionar também em Linux e macOS.
- [ ] Permitir escolher o tamanho do tabuleiro e o padrão inicial.
- [ ] Validar a entrada em todos os menus.
- [ ] Adicionar testes automatizados.

## Autor

**Rafael Sanguini Colagrossi**, estudante de Engenharia de Software na PUC-Campinas.

[GitHub](https://github.com/rsanguini) · [LinkedIn](https://www.linkedin.com/in/rafaelsanguini/) · [Portfólio](https://rafaelsanguini.vercel.app) · [E-mail](mailto:rafaelcolagrossi@gmail.com)

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
