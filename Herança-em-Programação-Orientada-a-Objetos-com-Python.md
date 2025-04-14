
# 📘 Aula 3: Herança em Programação Orientada a Objetos com Python

## 🎯 Objetivo da Aula

Nesta aula, aprendemos o conceito de **herança** na Programação Orientada a Objetos (POO) e como aplicá-lo na construção de um jogo de RPG em Python. A herança permite **especializar comportamentos** em classes filhas com base em uma **classe genérica pai**.

---

## 🧠 O que é Herança?

Na Programação Orientada a Objetos, **herança** é o mecanismo que permite que uma classe (chamada de **classe filha**) herde atributos e métodos de outra classe (chamada de **classe pai**). Isso permite:

- **Evitar repetição de código**;
- **Especializar comportamentos** em subclasses;
- **Organizar melhor** os diferentes tipos de objetos que compartilham estrutura básica.

---

## 🏹 Classes do Jogo de RPG

Durante a aula, definimos que a classe base `Jogador` pode ser especializada nas seguintes subclasses:

| Classe    | Tipo de Ataque       | Tipo de Especial     |
|-----------|----------------------|----------------------|
| Mago      | Ataque mágico direto | Suporte de dano      |
| Bruxa     | Ataque de status     | Suporte de cura      |
| Guerreiro | Ataque físico        | Suporte de bloqueio  |
| Bárbaro   | Ataque físico        | Dano em área         |
| Arqueiro  | Ataque à distância   | Múltiplos alvos      |

---

## 🔧 Código inicial sem herança

```python
class Jogador:
    def __init__(self, nome, personagem, classe):
        self.nome = nome
        self.personagem = personagem
        self.classe = classe
        self.level = 3

    def atacar(self):
        print(f"{self.personagem} ataca o inimigo")

    def especial(self):
        print(f"{self.personagem} utiliza sua habilidade especial")

    def apresentar(self):
        print(f"Eu sou {self.personagem} da classe {self.classe} e estou no nivel {self.level}")

    def provocar(self, inimigo):
        print(f"{inimigo} voce é o maior fracote que qualquer {self.classe} ja enfrentou")

bruno = Jogador("Bruno", "Robertão PernaDura", "Barbaro")
bruno.apresentar()
bruno.provocar("Zé Martelo")
bruno.atacar()
bruno.especial()

isabela = Jogador("Isabela", "Isa Beladona da Ametista", "Bruxa")
isabela.atacar()
isabela.especial()

ana_laura = Jogador("Ana Laura", "Ana da floresta dos Sabias", "Bruxa")
ana_laura.atacar()
ana_laura.especial()
```

---

## 🧬 Introduzindo Herança: Subclasses especializadas

Passamos a utilizar herança para especializar o comportamento de `atacar()` e `especial()` nas classes `Barbaro` e `Bruxa`.

```python
class Jogador:
    def __init__(self, nome, personagem, classe):
        self.nome = nome
        self.personagem = personagem
        self.classe = classe
        self.level = 3

    def atacar(self):
        print(f"{self.personagem} ataca o inimigo")

    def especial(self):
        print(f"{self.personagem} utiliza sua habilidade especial")

    def apresentar(self):
        print(f"Eu sou {self.personagem} da classe {self.classe} e estou no nivel {self.level}")

    def provocar(self, inimigo):
        print(f"{inimigo} voce é o maior fracote que qualquer {self.classe} ja enfrentou")

class Barbaro(Jogador):
    def atacar(self):
        print(f"{self.personagem} marreta o inimigo")

    def especial(self):
        print(f"Enlouquecido pelo espirito de Berserk de seus ancestrais, {self.personagem} esmaga seus inimigos")

class Bruxa(Jogador):
    def atacar(self):
        print(f"{self.personagem} amaldiçoa o inimigo ao sofrimento eterno")

    def especial(self):
        print(f"Pela piedade de {self.personagem} ela cura seus aliados")

bruno = Barbaro("Bruno", "Robertão PernaDura", "Barbaro")
bruno.atacar()
bruno.especial()

isabela = Bruxa("Isabela", "Isa Beladona da Ametista", "Bruxa")
isabela.atacar()
isabela.especial()

ana_laura = Bruxa("Ana Laura", "Ana da floresta dos Sabias", "Bruxa")
ana_laura.atacar()
ana_laura.especial()
```

---

## 📘 Aprofundando: `super()` e atributos de classe

Modificamos o código para tornar `classe` um **atributo de classe** e incluímos o uso do `super()` para aproveitar o construtor da classe pai (`Jogador`) e adicionar novos comportamentos.

```python
class Jogador:
    classe = "Jogador"

    def __init__(self, nome, personagem, vida, magia):
        self.nome = nome
        self.personagem = personagem
        self.level = 3
        self.vida = vida
        self.magia = magia

    def atacar(self):
        print(f"{self.personagem} ataca o inimigo")

    def especial(self):
        print(f"{self.personagem} utiliza sua habilidade especial")

    def apresentar(self):
        print(f"Eu sou {self.personagem} da classe {self.classe} e estou no nivel {self.level}")

    def provocar(self, inimigo):
        print(f"{inimigo} voce é o maior fracote que qualquer {self.classe} ja enfrentou")

class Barbaro(Jogador):
    classe = "Barbaro"

    def __init__(self, nome, personagem, vida):
        super().__init__(nome, personagem, vida, magia=10)

    def atacar(self):
        print(f"{self.personagem} marreta o inimigo")

    def especial(self):
        print(f"Enlouquecido pelo espirito de Berserk de seus ancestrais, {self.personagem} esmaga seus inimigos")

class Bruxa(Jogador):
    classe = "Bruxa"

    def __init__(self, nome, personagem, vida):
        super().__init__(nome, personagem, vida, magia=50)

    def atacar(self):
        print(f"{self.personagem} amaldiçoa o inimigo ao sofrimento eterno")

    def especial(self):
        print(f"Pela piedade de {self.personagem} ela cura seus aliados")

bruno = Barbaro("Bruno", "Robertão PernaDura", 200)
bruno.apresentar()
bruno.atacar()
bruno.especial()

isabela = Bruxa("Isabela", "Isa Beladona da Ametista", 50)
isabela.apresentar()
isabela.atacar()
isabela.especial()

ana_laura = Bruxa("Ana Laura", "Ana da floresta dos Sabias", 40)
ana_laura.apresentar()
ana_laura.atacar()
ana_laura.especial()

print(ana_laura.magia, ana_laura.vida)
```

---

## 🧩 Conceitos novos trabalhados

- **Herança**: uma classe pode herdar atributos e métodos de outra.
- **Sobrescrita de métodos**: redefinimos `atacar()` e `especial()` nas classes filhas.
- **`super()`**: reutilizamos o construtor da classe pai e personalizamos parte dos parâmetros.
- **Atributos de classe**: `classe = "Bruxa"` define um valor compartilhado entre todos os objetos da mesma classe.

---

## 🧪 Desafio para os alunos

> Cada aluno deve criar **4 novas subclasses** herdando de `Jogador` com ataques e habilidades próprios, instanciando personagens e testando os métodos `apresentar()`, `atacar()` e `especial()`.

---

## ✅ Conclusão

Com a herança, conseguimos:

- **Organizar melhor as especializações de personagens**;
- **Reaproveitar código da classe base**;
- **Permitir personalização de comportamentos com facilidade**.

Esse é um dos conceitos mais poderosos da POO e essencial em projetos de médio e grande porte.

Na próxima aula, exploraremos **polimorfismo** e **encapsulamento** com foco em interações entre personagens.

---
