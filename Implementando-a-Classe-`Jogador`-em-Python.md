
# 🧾 Aula 2: Implementando a Classe `Jogador` em Python

## 🎯 Objetivo da Aula

Nesta segunda aula, passamos da modelagem dos personagens para a implementação prática em Python, utilizando os fundamentos da **Programação Orientada a Objetos (POO)**. Criamos uma classe chamada `Jogador`, que representa os personagens do RPG modelado na aula anterior, e instanciamos objetos com valores reais.

---

## 🧱 1. O que é uma Classe em Python?

Uma **classe** em Python é como um **molde** ou **modelo** para a criação de objetos. Ela define:

- Quais **atributos** (características) os objetos terão;
- Quais **métodos** (ações) esses objetos poderão executar.

Criar uma classe permite organizar melhor o código, representando de forma mais realista os elementos de um jogo, como jogadores, inimigos, armas, etc.

---

## 🧠 2. Criando a Classe `Jogador`

Abaixo está a implementação completa da nossa classe `Jogador`:

```python
class Jogador:
    def __init__(self, nome, personagem, classe):
        self.nome = nome
        self.personagem = personagem
        self.classe = classe
        self.level = 3
        self.vida = 0
        self.magia = 0
        self.forca = 0
        self.inteligencia = 0
        self.agilidade = 0
        self.sorte = 0

    def ataque(self):
        print("o personagem atacou")

    def especial(self):
        print("o personagem deu um especial")

    def apresentar(self):
        print(f"Eu sou {self.personagem} da classe {self.classe} e estou no nivel {self.level}")

    def provocar(self, inimigo):
        print(f"{inimigo} voce é o maior fracote que qualquer {self.classe} ja enfrentou")
```

---

## 🔧 3. O Método `__init__`: o Construtor

O método `__init__` é um método especial chamado automaticamente sempre que um novo objeto da classe é criado.

Ele é conhecido como **método construtor** porque serve para construir e inicializar os atributos do objeto.

### Exemplo:

```python
def __init__(self, nome, personagem, classe):
    self.nome = nome
    self.personagem = personagem
    self.classe = classe
    self.level = 3
    self.vida = 0
    self.magia = 0
    self.forca = 0
    self.inteligencia = 0
    self.agilidade = 0
    self.sorte = 0
```

O método recebe os parâmetros `nome`, `personagem` e `classe` ao criar um objeto.  
Dentro do método, os valores recebidos são armazenados como atributos do objeto.  
Outros atributos (`level`, `vida`, `magia`, `forca`, `inteligencia`, `agilidade`, `sorte`) são inicializados com valores padrão.

---

## 🧷 4. O que é `self`?

A palavra-chave `self` é utilizada para referir-se ao **próprio objeto** dentro da classe.

Quando escrevemos `self.nome = nome`, estamos dizendo que o atributo `nome` do objeto será igual ao valor recebido pelo parâmetro `nome`.

### Exemplo:

```python
self.nome = nome
```

- O `self.nome` pertence ao objeto.
- O `nome` à direita do `=` é o valor que veio da chamada do método.

> O uso de `self` é obrigatório em métodos de instância, pois ele permite que cada objeto manipule seus próprios dados de forma isolada.

---

## 🧬 5. Atributos e Identidade dos Objetos

Atributos são as informações que definem o estado de um objeto. No exemplo da classe `Jogador`, os atributos são:

- `nome`
- `personagem`
- `classe`
- `level`
- `vida`
- `magia`
- `forca`
- `inteligencia`
- `agilidade`
- `sorte`

Cada objeto criado com essa classe pode ter valores diferentes nesses atributos. Esses **valores únicos** compõem a **identidade** do objeto.

> Mesmo que dois objetos sejam da mesma classe, suas identidades podem ser diferentes se seus atributos forem distintos.

---

## ⚙️ 6. Métodos: Ações dos Objetos

Métodos são as funções que definimos dentro de uma classe. Elas representam as **ações** que os objetos daquela classe podem realizar.

### Métodos da classe `Jogador`:

```python
def ataque(self):
    print("o personagem atacou")
```

```python
def especial(self):
    print("o personagem deu um especial")
```

```python
def apresentar(self):
    print(f"Eu sou {self.personagem} da classe {self.classe} e estou no nivel {self.level}")
```

Esses métodos acessam os atributos do próprio objeto através do `self`.

---

## 📣 7. O Método `provocar(inimigo)`

O método `provocar` utiliza um **parâmetro externo** chamado `inimigo`. Esse parâmetro permite customizar a mensagem de provocação.

```python
def provocar(self, inimigo):
    print(f"{inimigo} voce é o maior fracote que qualquer {self.classe} ja enfrentou")
```

### Exemplo de uso:

```python
bruno.provocar("Zé Martelo")
```

**Saída:**

```
Zé Martelo voce é o maior fracote que qualquer Barbaro ja enfrentou
```

---

## 🧱 8. Criando Objetos com a Classe `Jogador`

Para criar um objeto, utilizamos o nome da classe com os parâmetros esperados pelo `__init__`:

```python
bruno = Jogador("Bruno", "Robertão PernaDura", "Barbaro")
isabela = Jogador("Isabela", "Isa Beladona da Ametista", "Bruxa")
```

Cada um desses objetos possui sua própria **identidade** (valores únicos nos atributos).

---

## 🔁 9. Chamando os Métodos

Uma vez que o objeto foi criado, podemos chamar os métodos definidos na classe usando `objeto.metodo()`.

### Exemplo:

```python
bruno.apresentar()
isabela.apresentar()

bruno.provocar("Zé Martelo")
isabela.provocar("Pedro Machado")
```

**Saída esperada:**

```
Eu sou Robertão PernaDura da classe Barbaro e estou no nivel 3
Eu sou Isa Beladona da Ametista da classe Bruxa e estou no nivel 3
Zé Martelo voce é o maior fracote que qualquer Barbaro ja enfrentou
Pedro Machado voce é o maior fracote que qualquer Bruxa ja enfrentou
```

---

## ✍️ 10. Desafio Proposto

Crie um novo personagem com seu próprio nome e personagem fictício. Escolha uma classe diferente das anteriores e chame todos os métodos:

- `apresentar()`
- `provocar()`
- `ataque()`
- `especial()`

### Exemplo:

```python
vitor = Jogador("Vitor", "João Paulada", "Guerreiro")
vitor.apresentar()
vitor.provocar("Goblin")
vitor.ataque()
vitor.especial()
```

---

## ✅ Conclusão

Nesta aula, você aprendeu:

- Como criar uma **classe** e o **método construtor `__init__`**;
- A função do `self` como ponte entre os métodos e os atributos do objeto;
- A diferença entre objetos e sua **identidade única**;
- Como definir métodos com ou sem parâmetros;
- Como **instanciar objetos** e **chamar seus métodos**.

Esses conceitos são fundamentais para construir sistemas mais completos e jogos interativos usando Python e Programação Orientada a Objetos.

---

## Diagramas UML

### Diagrama de Classes
![Diagrama de Classes](https://raw.githubusercontent.com/lfernandoetec/pythonrpg/main/uml/aula2/class.png)

### Diagrama de Objetos
![Diagrama de Objetos](https://raw.githubusercontent.com/lfernandoetec/pythonrpg/main/uml/aula2/object.png)

---
