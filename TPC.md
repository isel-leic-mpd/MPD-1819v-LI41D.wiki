- [TPC 01](#tpc-01)

# TPC 01

- Alterar o código necessário para que `Request` e todos os métodos das classes do *package* `pt.isel.leic.mpd.v1819.li51n.queries` que recebem e/ou retornam `List<>` passem a receber ou retornar Iterable<> em substituição.
- Após essas alterações, verifique que os testes continuam a suceder. Aproveite ainda para criar mais testes para código ainda não coberto pelos testes unitários existentes, nomeadamente para o método `WeatherWebApi.pastWeather`.
