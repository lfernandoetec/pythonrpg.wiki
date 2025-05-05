# Tipos principais de relacionamentos entre classes

## 1. Associação (association)
> É o relacionamento mais geral: **uma classe usa ou conhece outra**.

```python
class Jogador:
    def __init__(self, nome):
        self.nome = nome

class Missao:
    def __init__(self, descricao):
        self.descricao = descricao

# O jogador pode participar de uma missão (associação)
missao = Missao("Derrotar o dragão")
jogador = Jogador("Luna")
jogador.missao_atual = missao
```

---

## 2. Composição (composition)
> Uma classe **possui** outra como parte essencial.  
> Se a "classe maior" for destruída, as partes também são.

```python
class Inventario:
    def __init__(self):
        self.itens = []

class Personagem:
    def __init__(self, nome):
        self.nome = nome
        self.inventario = Inventario()  # composição forte
```

---

## 3. Agregação (aggregation)
> Semelhante à composição, **mas a parte pode existir separadamente** da classe principal.

```python
class Item:
    def __init__(self, nome):
        self.nome = nome

class Loja:
    def __init__(self):
        self.itens_venda = []

espada = Item("Espada")
loja = Loja()
loja.itens_venda.append(espada)
```

---

## 4. Dependência (dependency)
> Uma classe **usa temporariamente** outra, sem guardar como atributo.

```python
class Calculadora:
    def somar(self, a, b):
        return a + b

class Jogo:
    def calcular_pontos(self, calc: Calculadora):
        return calc.somar(10, 5)
```

---

## Resumo visual

| Tipo         | “É parte de” | “Pertence” | “Sobrevive sozinho?” | Exemplo                       |
|--------------|--------------|------------|------------------------|-------------------------------|
| Associação   | ❌           | ❌         | ✅                     | Jogador e Missão              |
| Composição   | ✅           | ✅         | ❌                     | Personagem e Inventário       |
| Agregação    | ✅           | ✅         | ✅                     | Loja e Item                   |
| Dependência  | ❌           | ❌         | ✅                     | Jogo e Calculadora (temporário) |

## Diagramas UML

### Relacionamentos Entre Classes
![Relacionamentos Entre Classes](https://raw.githubusercontent.com/lfernandoetec/pythonrpg/main/uml/associacao/associacao.png)
