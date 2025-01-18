# Introduction à Scala

Scala est un langage de programmation polyvalent qui combine les paradigmes orienté objet et fonctionnel. Il est le langage principal pour le développement d'applications Spark grâce à sa compatibilité native avec la JVM et ses outils de programmation avancés.

---

## Syntaxe de Base

### Variables et Types

Scala utilise deux mots-clés pour déclarer des variables :

- **`val`** : Immuable (constante).
- **`var`** : Muable (modifiable).

#### Exemple :

```scala
val x: Int = 10  // Immuable
var y: Int = 20  // Muable
y = 30           // Modification possible
```

#### Types courants :

- `Int`, `Double`, `String`, `Boolean`, `List`, `Map`, etc.

---

### Fonctions

Les fonctions sont des éléments de première classe en Scala et peuvent être déclarées de plusieurs manières.

#### Fonction Basique :

```scala
def add(a: Int, b: Int): Int = {
  a + b
}
println(add(5, 3))  // 8
```

#### Fonction Anonyme (lambda) :

```scala
val multiply = (a: Int, b: Int) => a * b
println(multiply(4, 5))  // 20
```

---

### Collections

Scala offre une API puissante pour manipuler des collections immuables et muables.

#### List (Immutable) :

```scala
val numbers = List(1, 2, 3, 4, 5)
println(numbers.map(_ * 2))  // [2, 4, 6, 8, 10]
```

#### Map :

```scala
val capitals = Map("France" -> "Paris", "Italy" -> "Rome")
println(capitals("France"))  // Paris
```

#### Array (Mutable) :

```scala
val array = Array(1, 2, 3)
array(0) = 10
println(array.mkString(","))  // 10,2,3
```

---

### Classes et Objets

Scala permet de définir des classes comme en Java, mais avec une syntaxe plus concise.

#### Classe de Base :

```scala
class Person(name: String, age: Int) {
  def greet(): String = s"Hello, my name is $name and I am $age years old."
}

val person = new Person("Alice", 25)
println(person.greet())  // Hello, my name is Alice and I am 25 years old.
```

#### Classes avec Paramètres Immuables :

```scala
case class Point(x: Int, y: Int)
val point1 = Point(1, 2)
println(point1.x)  // 1
```

---

## Concepts Fonctionnels

### Immutabilité

- Les structures de données immuables sont préférées pour la concurrence et la sécurité des threads.

#### Exemple :

```scala
val list = List(1, 2, 3)
val newList = list.map(_ + 1)
println(newList)  // [2, 3, 4]
```

### Fonctions d’ordre supérieur (Higher-Order Functions)

Les fonctions d'ordre supérieur acceptent d'autres fonctions comme arguments ou renvoient des fonctions.

#### Exemple :

```scala
def applyOperation(a: Int, b: Int, op: (Int, Int) => Int): Int = {
  op(a, b)
}

val result = applyOperation(10, 5, _ + _)
println(result)  // 15
```

---

## Lab : Créer une Classe avec des Fonctions

### Objectif

Vous devez créer une classe Scala avec des fonctions pour manipuler une liste d'entiers.

### Instructions

1. Créez une classe `ListProcessor` qui contient :

   - Une méthode pour ajouter un élément à une liste.
   - Une méthode pour calculer la somme des éléments.
   - Une méthode pour filtrer les éléments pairs.

2. Implémentez ces méthodes dans un objet principal.

### Exemple de Solution

```scala
class ListProcessor(var numbers: List[Int]) {

  def addElement(elem: Int): List[Int] = {
    numbers = numbers :+ elem
    numbers
  }

  def sumElements(): Int = {
    numbers.sum
  }

  def filterEven(): List[Int] = {
    numbers.filter(_ % 2 == 0)
  }
}

object Main extends App {
  val processor = new ListProcessor(List(1, 2, 3, 4))

  println(processor.addElement(5))  // [1, 2, 3, 4, 5]
  println(processor.sumElements())  // 15
  println(processor.filterEven())  // [2, 4]
}
```

---

## Conclusion

Cette introduction à Scala offre une base solide pour comprendre les concepts clés du langage, notamment sa syntaxe simple et ses paradigmes fonctionnels.
