# Java DSA Question Bank

**Status** · Retired learning project, preserved as a reference.

A topic-based collection of Java exercises for practicing data structures and algorithms. The questions progress from fundamentals to more involved problems, with many examples organized by difficulty.

## Browse the exercises

| Start with | What to find |
| --- | --- |
| [Basics](basics) and [maths](maths) | Control flow, number problems, and simple utilities |
| [Arrays](arrays) and [sorting](sorting) | Search, rotation, array problems, and sorting practice |
| [Recursion](recursion) and [patterns](patterns) | Recursive examples and basic pattern exercises |
| [Hashing](hashing) and [collections](collectionframework) | Lookup patterns and Java collection examples |

## Run one example

The [array ordering exercise](arrays/easy/CheckSorted.java) compares non-decreasing order with strictly increasing order. I verified this example with JDK 21.

```sh
out=$(mktemp -d)
javac -d "$out" arrays/easy/CheckSorted.java
java -cp "$out" arrays.easy.CheckSorted
```

```text
a non-decreasing? true
b non-decreasing? false
a strictly increasing? false
```

The examples are intended to be run individually.
