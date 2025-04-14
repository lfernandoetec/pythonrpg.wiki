
# 🧾 Aula 4: Encapsulamento em Python

## 🎯 Objetivo da Aula

Nesta aula, exploramos o conceito de **encapsulamento**, um dos pilares fundamentais da Programação Orientada a Objetos (POO). Aprendemos como aplicar o encapsulamento em Python respeitando sua filosofia minimalista, evitando práticas importadas de outras linguagens como Java, e utilizando ferramentas modernas como `@property` e `dataclasses`. Tudo foi contextualizado com exemplos do nosso sistema de RPG.

---

## 🔐 1. O que é Encapsulamento?

Encapsulamento é o princípio que **restringe o acesso direto aos dados internos de um objeto**. Ele visa proteger o estado interno do objeto contra alterações incorretas ou indesejadas, oferecendo métodos de acesso e alteração que garantam a consistência dos dados.

No nosso RPG, imagine se fosse possível definir a vida de um personagem como um número negativo. Isso não faz sentido e pode quebrar a lógica do jogo. Encapsular o atributo `vida` e controlar seu acesso evita esse problema.

---

## 🧱 2. Visibilidade em Python: Pública, Protegida e Privada

Em Python, **todos os atributos são públicos por padrão**. Ou seja, é possível acessá-los e alterá-los diretamente. Ainda assim, a comunidade adota **convenções** para indicar a visibilidade esperada:

| Prefixo     | Significado                         |
|-------------|--------------------------------------|
| `vida`      | Atributo público (uso livre)         |
| `_vida`     | Atributo protegido (interno à classe ou subclasses) |
| `__vida`    | Atributo privado (interno à classe, com name mangling) |

### Exemplo:

```python
class Guerreiro:
    def __init__(self):
        self.nome = "João Paulada"
        self._forca = 10
        self.__vida = 100
```

Acessando os atributos:

```python
g = Guerreiro()
print(g.nome)       # Acesso público
print(g._forca)     # Funciona, mas é uma convenção de uso interno
print(g.__vida)     # Erro: atributo privado
```

---

## 🧬 3. O que acontece internamente?

Python **não bloqueia** o acesso real a atributos iniciados com `_` ou `__`. No caso de `__`, ele aplica **name mangling**: reescreve o nome do atributo internamente.

```python
print(g._Guerreiro__vida)  # Acesso forçado ao atributo "privado"
```

> Isso mostra que o encapsulamento em Python **é uma convenção, não uma barreira técnica**. Confiamos no programador para respeitar as intenções do design da classe.

---

## 🚫 4. O que é "Javismo" e por que evitá-lo?

Em linguagens como Java, é comum usar métodos `get` e `set` para acessar qualquer atributo:

```java
public int getVida() { return vida; }
public void setVida(int v) { vida = v; }
```

Em Python, esse estilo **não é necessário**. Criar métodos `get_vida()` e `set_vida()` para tudo **fere a clareza** e a **filosofia Pythonica**.

### Exemplo de Javismo (evite!):

```python
class Jogador:
    def __init__(self):
        self._vida = 100

    def get_vida(self):
        return self._vida

    def set_vida(self, nova_vida):
        self._vida = nova_vida
```

---

## ✅ 5. Propriedades com `@property`: controle com clareza

A forma correta e elegante (Pythonica) de aplicar encapsulamento em Python é usar o **decorador `@property`**, que transforma um método em um **atributo calculado**. Isso nos permite:

- Fazer validações
- Executar lógica
- Sem mudar a forma como o atributo é acessado (com `obj.vida` em vez de `obj.get_vida()`)

### Exemplo com RPG:

```python
class Bruxa:
    def __init__(self):
        self._vida = 50

    @property
    def vida(self):
        return self._vida

    @vida.setter
    def vida(self, nova_vida):
        if nova_vida >= 0:
            self._vida = nova_vida
        else:
            print("Valor inválido: vida não pode ser negativa!")
```

### Uso:

```python
b = Bruxa()
print(b.vida)    # lê como um atributo
b.vida = -10     # erro! setter evita alteração inválida
```

> O código continua limpo (`b.vida`) mas com **validação embutida**, evitando bugs e mantendo a lógica de jogo íntegra.

---

## 💥 Exemplo clássico de erro por falta de encapsulamento

No jogo *Civilization*, uma civilização (Índia) se tornava a **mais agressiva** do jogo por erro de programação:

- A agressividade era inicialmente `100`.
- Um bônus de -2 foi aplicado para torná-la mais pacífica.
- Como não havia validação para impedir agressividade < 0, o valor virou `-2`.
- Internamente o valor foi armazenado como `uint`, ou seja, virou `254`.
- Resultado: Gandhi se tornou o líder mais violento da IA!

👉 Isso mostra por que **validar atributos é fundamental**.

---

## 📦 6. `dataclasses`: solução moderna

Para classes de dados, o Python 3.7+ introduziu o módulo `dataclasses`, que:

- Reduz código repetitivo
- Gera `__init__`, `__repr__`, `__eq__`, etc.
- Funciona com `@property`

### Exemplo:

```python
from dataclasses import dataclass

@dataclass
class Arqueiro:
    nome: str
    alcance: int
    dano: int
```

Podemos combiná-la com `@property`:

```python
@dataclass
class Guerreiro:
    nome: str
    _vida: int

    @property
    def vida(self):
        return self._vida

    @vida.setter
    def vida(self, nova_vida):
        if nova_vida >= 0:
            self._vida = nova_vida
        else:
            print("Erro: vida inválida")
```

---

## 🧪 Exercício Prático

Crie uma classe `Barbaro` com:

- Um atributo protegido `_raiva`
- Uma propriedade `raiva` com getter e setter
- O setter deve limitar o valor entre 0 e 100
- Teste com valores válidos e inválidos

---

## ✅ Conclusão

Nesta aula, aprendemos:

- Que em Python, a visibilidade é **orientada por convenção**;
- Que o uso de `@property` permite **validar e proteger dados sem comprometer a legibilidade**;
- Que **evitar o "javismo"** mantém nosso código mais claro e idiomático;
- Que erros clássicos de jogos nos mostram o impacto da **falta de validação**;
- E que `dataclasses` tornam o encapsulamento mais simples e moderno.

O encapsulamento é o **guardião do estado dos objetos**. Quando bem usado, ele mantém o jogo justo, coerente e funcional.

---
