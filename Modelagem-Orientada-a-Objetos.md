# 🧾 Aula 1: Modelagem com Orientação a Objetos

## 🎯 Objetivo da Aula

Nesta aula, nosso objetivo foi **compreender os conceitos fundamentais da Programação Orientada a Objetos (POO)** por meio da **modelagem de personagens de um jogo de RPG**. A prática da modelagem permitiu visualizar como representar entidades do mundo real (como personagens) dentro de um programa, com suas características e comportamentos.

---

## 🧱 1. O que é Programação Orientada a Objetos?

A **Programação Orientada a Objetos (POO)** é um paradigma de programação que organiza o código em torno de **objetos**, que são instâncias de **classes**. Esse modelo se inspira no mundo real, onde tudo pode ser representado como objetos que possuem características e que realizam ações.

Esse paradigma ajuda a:

- Organizar o código de maneira mais **modular** e **reutilizável**
- Facilitar o **desenvolvimento de jogos e simulações**, como RPGs
- Estimular o **pensamento abstrato e lógico** através da modelagem

---

## 🔍 2. Principais Conceitos da POO

### 🔸 Objeto

Um **objeto** é uma entidade que possui características e comportamentos.

> No RPG, cada personagem criado (como “Robertão PernaDura”) é um objeto com atributos como força, agilidade e vida, além de ações como ataque ou cura.

---

### 🔸 Classe

A **classe** é o molde ou modelo usado para criar objetos. Ela define **quais atributos** e **quais métodos** todos os objetos daquele tipo terão.

> Exemplo: a classe `Bruxa` define que todas as bruxas terão atributos como vida e magia, e ações como `bola_de_fogo()`.

---

### 🔸 Atributos

Atributos são as **características do objeto**. No RPG, representam os **valores numéricos e qualitativos** que definem cada personagem:

| Atributo      | Descrição                        |
|---------------|----------------------------------|
| jogador       | Nome do jogador controlador      |
| personagem    | Nome fictício do personagem      |
| classe        | Tipo de personagem (ex: Bruxa)   |
| level         | Nível do personagem              |
| vida          | Pontos de resistência            |
| magia         | Energia mágica                   |
| força         | Dano físico                      |
| inteligência  | Poder mágico e estratégia        |
| agilidade     | Velocidade de ação               |
| sorte         | Chances de eventos favoráveis    |

---

### 🔸 Métodos

Métodos são as **ações que o objeto pode realizar**. No RPG, cada personagem possui duas habilidades especiais, que futuramente serão implementadas como métodos:

| Personagem                   | Métodos (ações)                   |
|------------------------------|-----------------------------------|
| Robertão PernaDura (Bárbaro) | `ataque_suicida()`- `modo_berserk()` |
| Isa Beladona da Ametista (Bruxa) | `bola_de_fogo()`- `cura_iii()`     |
| João Paulada (Guerreiro)     | `espadada()` - `proteção()`           |

Esses métodos representam o **comportamento do objeto**, ou seja, o que ele pode fazer durante uma batalha ou aventura.

---

### 🔸 Instância

A **instância** é a concretização de uma classe. Quando criamos um personagem específico com seus próprios valores e ações, estamos instanciando a classe correspondente.

> Exemplo: `Isa Beladona da Ametista` é uma instância da classe `Bruxa`.

> Exemplo:  `Robertão PernaDura` é uma instância da classe `Barbaro`.

---

## 🧪 3. Atividade Prática Realizada

Durante a aula, os alunos criaram seus próprios personagens seguindo esta estrutura:

1. Nome do jogador
2. Nome do personagem
3. Classe
4. Nível
5. Atributos (vida, magia, força, inteligência, agilidade, sorte)
6. Duas ações ou habilidades únicas

Essa prática teve como objetivo **estimular o pensamento abstrato**, mostrando como os conceitos de POO podem ser aplicados à criação de elementos de um jogo.

---