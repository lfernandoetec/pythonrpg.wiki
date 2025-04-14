
# 🧾 Aula 5: Polimorfismo em Python

## 🎯 Objetivo da Aula

Nesta aula, aprendemos o conceito de **polimorfismo**, mais um pilar fundamental da Programação Orientada a Objetos (POO). Estudamos como Python, sendo uma linguagem de **tipagem dinâmica e objetos como cidadãos de primeira classe**, facilita o uso do polimorfismo e como isso se aplica na criação de personagens e ações em nosso jogo de RPG.

---

## 🧠 1. O que é Polimorfismo?

O termo **polimorfismo** vem do grego e significa “muitas formas”. Em POO, polimorfismo é a **capacidade de diferentes objetos responderem ao mesmo método de maneira diferente**.

### Exemplo do mundo real:

- Um jogador pode clicar em um botão “Atacar” no jogo.
- Esse botão executa `personagem.atacar()`.
- Para um Bárbaro, pode significar "marretar o inimigo".
- Para um Arqueiro, pode significar "atirar uma flecha".

Mesmo método, diferentes comportamentos: isso é **polimorfismo**.

---

## 🐍 2. Polimorfismo em Python: natureza dinâmica

Python é uma linguagem **dinamicamente tipada**, o que significa que:

- O tipo do objeto é verificado em tempo de execução.
- Métodos não precisam ser declarados em interfaces ou contratos formais.
- Qualquer objeto que tenha o método chamado será aceito (**duck typing**).

> *"Se anda como um pato e grasna como um pato, é um pato."*

---

## 🧱 3. Polimorfismo via Herança e Sobrescrita

Ao definirmos uma classe base com métodos que são sobrescritos nas subclasses, aplicamos **polimorfismo clássico**.

### Exemplo com RPG:

```python
class Jogador:
    def atacar(self):
        print("O personagem ataca.")

class Barbaro(Jogador):
    def atacar(self):
        print("O Bárbaro marreta o inimigo.")

class Arqueiro(Jogador):
    def atacar(self):
        print("O Arqueiro dispara uma flecha.")
```

### Uso polimórfico:

```python
def executar_ataque(personagem):
    personagem.atacar()

j1 = Barbaro()
j2 = Arqueiro()

executar_ataque(j1)
executar_ataque(j2)
```

Cada objeto responde ao método `atacar()` de forma diferente. Isso **não exige verificação de tipo**, nem uso de `if` para saber "qual classe é qual".

---

## 🔑 4. A importância da assinatura dos métodos

Como Python **não obriga tipagem explícita**, é **essencial manter a consistência nos nomes dos métodos** nas classes derivadas.

Se você quer usar polimorfismo com `personagem.atacar()` ou `personagem.especial()`, todas as subclasses devem:

- Implementar o mesmo método com o **mesmo nome**
- Mesmo número de **parâmetros obrigatórios**

### Correto:

```python
class Bruxa(Jogador):
    def especial(self):
        print("Cura os aliados com feitiço.")
```

### Incorreto (quebra o polimorfismo):

```python
class Mago(Jogador):
    def magia_especial(self):  # nome diferente
        print("Lança uma bola de fogo.")
```

> Mantenha a **assinatura consistente** para que seu código continue simples, limpo e aproveite o polimorfismo de forma segura.

---

## 🧬 5. Objetos como cidadãos de primeira classe

Em Python, **funções e objetos podem ser passados como argumentos**, armazenados em listas e manipulados dinamicamente.

### Exemplo com lista de personagens:

```python
personagens = [Barbaro(), Bruxa(), Arqueiro()]

for p in personagens:
    p.atacar()
```

Cada personagem irá executar sua própria versão do método `atacar()`.

---

## 💡 6. Benefícios do Polimorfismo

- Código mais **genérico e reutilizável**
- Facilita manutenção e expansão
- Elimina estruturas condicionais complexas
- Permite criar sistemas abertos para extensão (OCP - Princípio Aberto/Fechado)

---

## 🎮 Aplicando no RPG

No RPG, definimos os métodos:

- `apresentar()`
- `atacar()`
- `especial()`

Cada classe (`Barbaro`, `Bruxa`, `Arqueiro`) implementa esses métodos de forma **específica**, mas com a **mesma assinatura**.

Isso nos permite escrever lógicas como:

```python
def turno(personagem):
    personagem.apresentar()
    personagem.atacar()
    personagem.especial()
```

E esse código funciona para qualquer personagem que implemente esses métodos, sem precisar saber qual classe é.

---

## 🧪 Exercício Proposto

1. Crie uma nova classe derivada de `Jogador`, chamada `Assassino`, com seu próprio `atacar()` e `especial()`.
2. Crie uma função `turno(personagem)` que chama os três métodos em sequência.
3. Crie uma lista com 3 personagens diferentes e execute um turno para cada um deles.

---

## ✅ Conclusão

O polimorfismo é o **motor da flexibilidade** em sistemas orientados a objetos.

Em Python, ele é ainda mais poderoso por conta:

- Da **tipagem dinâmica**
- Do uso de **nomes consistentes** nos métodos
- Do suporte a **objetos como dados de primeira classe**

No RPG, o polimorfismo nos permite criar batalhas e interações entre personagens sem precisar reescrever lógica repetida, tornando nosso código **mais inteligente e elegante**.

---
