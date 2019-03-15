- [TPC 01](#tpc-01)
- [TPC 02](#tpc-02)
- [TPC 03](#tpc-03)

# TPC 01

- Alterar o código necessário para que `Request` e todos os métodos das classes do *package* `pt.isel.leic.mpd.v1819.li51n.queries` que recebem e/ou retornam `List<>` passem a receber ou retornar Iterable<> em substituição.
- Após essas alterações, verifique que os testes continuam a suceder. Aproveite ainda para criar mais testes para código ainda não coberto pelos testes unitários existentes, nomeadamente para o método `WeatherWebApi.pastWeather`.

---

# TPC 02

1. Realize as alterações necessárias ao código da aula 6, de modo a que a escrita de queries seja fluente, ou seja, a ordem da escrita operações seja a mesma com que são executadas, contrariamente à implementação atual onde a ordem é inversa e que deve deixar de ser suportada (caso seja usada, ocorre um erro de compilação).
Exº

Utilização atual

```java
final Iterable<Integer> filteredNumbers = Queries.filter(Queries.map(strings, s -> s.length()), i -> i % 2 == 0);

```

Utilização pretendida

```java
Queries.of(strings).map(s -> s.length()).filter(i -> i % 2 == 0)

```

---

2. Crie a classe `LazyQueries`, no mesmo *package* que a classe `Queries`, com os mesmos métodos, mas em que todos os métodos não terminais, têm uma implementação *lazy*.

# TPC 03

1. Implemente a classe `MapIteraror`, tendo como base a classe `BaseIterator`.
2. Faça refactoring ao código de `BaseIterator` de modo a que o método de gancho `tryAdvance()` retorne um `boolean` indicando se há próximo elemento ou não e mantendo um comportamento semelhante à implementada anteriormente .  

---
