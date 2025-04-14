
# 📘 Aula 3: Herança em Programação Orientada a Objetos com Python

## 🎯 Objetivo da Aula

Nesta aula, aprendemos o conceito de **herança** na Programação Orientada a Objetos (POO) e como aplicá-lo na construção de um jogo de RPG em Python. A herança permite **especializar comportamentos** em classes filhas com base em uma **classe genérica pai**.
Aprendemos como especializar classes, reutilizar código e **redefinir métodos** para ajustar o comportamento de objetos em contextos diferentes, usando como exemplo personagens de um jogo de RPG.

---

## 🧠 O que é Herança?

Na Programação Orientada a Objetos, **herança** é o mecanismo que permite que uma classe (chamada de **classe filha**) herde atributos e métodos de outra classe (chamada de **classe pai**).

**Herança** é um dos pilares da POO. Ela permite criar uma nova classe (chamada **subclasse** ou **classe filha**) baseada em uma classe existente (chamada **superclasse** ou **classe pai**). Isso permite:

- **Evitar repetição de código**;
- **Especializar comportamentos** em subclasses;
- **Organizar melhor** os diferentes tipos de objetos que compartilham estrutura básica.

### Benefícios da Herança

- **Reutilização de código**: métodos e atributos da superclasse são herdados pela subclasse.
- **Organização hierárquica**: favorece um design modular e claro.
- **Especialização**: comportamentos podem ser alterados ou expandidos em subclasses.

---

## 🏹 Classes do Jogo de RPG

Durante a aula, discutimos como o conceito de herança pode representar diferentes **classes de personagens** no RPG.

| Classe    | Ataque Principal      | Habilidade Especial     |
|-----------|-----------------------|-------------------------|
| Mago      | Ataque mágico direto  | Suporte de dano         |
| Bruxa     | Ataque de status      | Suporte de cura         |
| Guerreiro | Ataque físico         | Suporte de bloqueio     |
| Bárbaro   | Ataque físico         | Dano em área            |
| Arqueiro  | Ataque à distância    | Múltiplos alvos         |

---

## 🔧 Código Inicial (sem herança)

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

Começamos com um código onde cada instância definia manualmente sua classe de RPG por meio de um atributo.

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
```

---

## 🧬 Introdução à Herança

Passamos a especializar a classe `Jogador`, criando classes específicas como `Barbaro` e `Bruxa`. Essas novas classes herdaram atributos e métodos de `Jogador`.

### Exemplo com Herança:

```python
class Barbaro(Jogador):
    def atacar(self):
        print(f"{self.personagem} marreta o inimigo")

    def especial(self):
        print(f"Enlouquecido pelo espirito de Berserk de seus ancestrais, {self.personagem} esmaga seus inimigos")
```

```python
class Bruxa(Jogador):
    def atacar(self):
        print(f"{self.personagem} amaldiçoa o inimigo ao sofrimento eterno")

    def especial(self):
        print(f"Pela piedade de {self.personagem} ela cura seus aliados")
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

## 🔁 Sobrescrita de Métodos

A **sobrescrita de métodos** (em inglês, *method overriding*) ocorre quando uma subclasse redefine um método herdado da superclasse.

### Tipos de sobrescrita:

- ✅ **Completa**: o método é totalmente reimplementado na subclasse.
- 🔁 **Parcial**: o método da superclasse é invocado (via `super()`) e complementado com nova lógica.

### Exemplo de sobrescrita completa:

```python
class Bruxa(Jogador):
    def especial(self):
        print(f"Pela piedade de {self.personagem} ela cura seus aliados")
```

### Exemplo de sobrescrita parcial (hipotética):

```python
class Mago(Jogador):
    def especial(self):
        super().especial()
        print(f"O feitiço de {self.personagem} causa dano mágico em área")
```

> Com a sobrescrita, podemos manter a estrutura da classe base e personalizar comportamentos conforme o tipo de personagem.

---

## 🧱 Reutilização com `super()` e Atributos de Classe

Avançamos para um modelo em que a **classe de RPG** virou um **atributo de classe** em vez de ser passado no construtor.

- Isso elimina repetição e facilita consistência.
- A função `super()` foi usada para reaproveitar o construtor da classe `Jogador`.

### Código com `super()`:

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
```

```python
class Barbaro(Jogador):
    classe = "Barbaro"

    def __init__(self, nome, personagem, vida):
        super().__init__(nome, personagem, vida, magia=10)

    def atacar(self):
        print(f"{self.personagem} marreta o inimigo")

    def especial(self):
        print(f"Enlouquecido pelo espirito de Berserk de seus ancestrais, {self.personagem} esmaga seus inimigos")
```

```python
class Bruxa(Jogador):
    classe = "Bruxa"

    def __init__(self, nome, personagem, vida):
        super().__init__(nome, personagem, vida, magia=50)

    def atacar(self):
        print(f"{self.personagem} amaldiçoa o inimigo ao sofrimento eterno")

    def especial(self):
        print(f"Pela piedade de {self.personagem} ela cura seus aliados")
```

---

## 🧪 Execução e Teste

```python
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

## 📘 Conceitos Reforçados na Aula

- **Herança**: reutilização de código via classes especializadas.
- **Atributos de classe**: valores compartilhados pela classe e suas instâncias.
- **Construtores com `super()`**: herança de inicialização com extensão.
- **Sobrescrita de métodos**: modificação do comportamento herdado.
- **Especialização de comportamento**: cada classe define sua forma de agir.

---

## 🎯 Desafio para os Alunos

Cada aluno foi desafiado a:

1. Criar pelo menos **4 novas subclasses** derivadas de `Jogador` (ex: `Guerreiro`, `Mago`, `Arqueiro`, `Assassino`);
2. Definir comportamentos específicos sobrescrevendo `atacar()` e `especial()`;
3. Instanciar objetos e testar seus métodos `apresentar()`, `atacar()` e `especial()`.

---

## ✅ Conclusão

Com a herança, conseguimos:

- **Organizar melhor as especializações de personagens**;
- **Reaproveitar código da classe base**;
- **Permitir personalização de comportamentos com facilidade**.

A herança é um recurso fundamental da orientação a objetos. Ela permite que possamos **organizar o código por hierarquia**, **reaproveitar lógica comum** e **expandir o comportamento de forma modular**.

O uso de `super()` e da sobrescrita de métodos nos possibilita criar sistemas mais expressivos e fáceis de manter.

Na próxima aula, seguiremos com os conceitos de **polimorfismo**, **encapsulamento** e **interações entre personagens**.

---

## Diagramas UML

### Diagrama de Classes
![Diagrama de Classes](https://raw.githubusercontent.com/lfernandoetec/pythonrpg/main/uml/aula3/class.png)

### Diagrama de Objetos
![Diagrama de Objetos](https://raw.githubusercontent.com/lfernandoetec/pythonrpg/main/uml/aula3/object.png)

---