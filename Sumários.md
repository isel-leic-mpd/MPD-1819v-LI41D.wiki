- [Aula 01 - Apresentação](#aula-01---apresenta%C3%A7%C3%A3o)
- [Aula 02 - Desenho de uma aplicação que apresenta informação meteorológica](#aula-02---desenho-de-uma-aplica%C3%A7%C3%A3o-que-apresenta-informa%C3%A7%C3%A3o-meteorol%C3%B3gica)
- [Aula 03 - Testes Unitários. Eliminação de código repetido através da criação de novas abstrações](#aula-03---testes-unit%C3%A1rios-elimina%C3%A7%C3%A3o-de-c%C3%B3digo-repetido-atrav%C3%A9s-da-cria%C3%A7%C3%A3o-de-novas-abstra%C3%A7%C3%B5es)
- [Aula 04 - **try-with-resources**. Injeção de dependências via construtor. PD *Strategy* e *Template Method*](#aula-04---try-with-resources-inje%C3%A7%C3%A3o-de-depend%C3%AAncias-via-construtor-pd-strategy-e-template-method)
- [Aula 05 - Queries naif; _Behavior Parameterization_](#aula-05---queries-naif-behavior-parameterization)
- [Aula 06 - *Queries* sobre `Iterable` com implementação *eager*](#aula-06---queries-sobre-iterable-com-implementa%C3%A7%C3%A3o-eager)
- [Aula 07 - *Queries* sobre `Iterable` com implementação *lazy*](#aula-07---queries-sobre-iterable-com-implementa%C3%A7%C3%A3o-lazy)
- [Aula 08 - Notação Json. Biblioteca Gson](#aula-08---nota%C3%A7%C3%A3o-json-biblioteca-gson)
- [Aula 09 - Domain Model vs DTOs. Suporte do formato Json na aplicação `weather`](#aula-09---domain-model-vs-dtos-suporte-do-formato-json-na-aplica%C3%A7%C3%A3o-weather)
- [Aula 10 - Domain Model - tipos e operações](#aula-10---domain-model---tipos-e-opera%C3%A7%C3%B5es)
- [Aula 11 - Method References](#aula-11---method-references)
- [Aula 12 - Aula prática](#aula-12---aula-pr%C3%A1tica)
- [Aula 13 - Interfaces funcionais definidas no *package* `java.util.function`. Composição de funções](#aula-13---interfaces-funcionais-definidas-no-package-javautilfunction-composi%C3%A7%C3%A3o-de-fun%C3%A7%C3%B5es)
- [Aula 14 - Streams Java 8 (introdução)](#aula-14---streams-java-8-introdu%C3%A7%C3%A3o)
- [Aula 15 - Streams Java 8 - `Spliterator`](#aula-15---streams-java-8---spliterator)
- [Aula 16 - Aula prática](#aula-16---aula-pr%C3%A1tica)
- [Aula 17 - Aula prática](#aula-17---aula-pr%C3%A1tica)
- [Aula 18 - Método `Stream.collect` e interface `Collector`](#aula-18---m%C3%A9todo-streamcollect-e-interface-collector)
- [Aula 19 - Sequencial vs Paralelo](#aula-19---sequencial-vs-paralelo)
- [Aula 20 - Sequencial vs Paralelo (continuação)](#aula-20---sequencial-vs-paralelo-continua%C3%A7%C3%A3o)

---

# Aula 01 - Apresentação

_20-02-2019 (14:00/17h00 - C.0.01)_

**Sumário**

- Página no Github
- Regras de Avaliação
- Bibliografia recomendada
- Âmbito da disciplina de Modelação e Padrões de Desenho
- Vantagens do **Desenvolvimento de Sw por Componentes**:
  - Redução da complexidade;
  - Promover a **reutilização**.
- Atributos de qualidade de software:
  - Facilidade de manutenção
  - Legibilidade do código
  - Flexibilidade e Extensibilidade
  - Reutilização
- Paradigma funcional, construções como: **Funções de 1ª classe**, **Funções de Ordem Superior**, outras.
- Paradigma _Object Oriented_.
- Evolução das linguagens OO que passam a incluir construções do paradigma funcional (e.g. lambdas)

- Breve introdução ao conceito de **Padrão de Desenho** -- **desenho** de uma solução para um **problema recorrente**:
  - Descreve as características do problema;
  - Desenho da solução (NÃO código).
- Breve referência a alguns padrões de desenho object-oriented: 
  - _Composite_ – e.g. composição de componentes em Android `View` e `ViewGroup`
  - _Observer_ – e.g. eventos e subscritores em Android `class Example implements OnClickListener { ... button.setOnClickListener(this); ... }`
  - _Decorator_ – e.g. encadeamento de _streams_ de IO.
  - etc
- Existem 23 padrões de desenho OO catalogados no livro do **Eric Gamma** et al.
- Conceito de **aplicação empresarial** (referência a **Martin Fowler**)
- Padrões de Desenho para aplicações empresariais
- Relativizar a importância dos padrões de desenho OO em linguagens "híbridas" (linguagens OO com construções funcionais, tais como lambdas.
- Muitos padrões de desenho são simplificados pelo uso de funções de 1ª classe.
- Introdução à Programação Assíncrona.
- Atenção ao **Número crescente de bibliotecas com APIs assíncronas**.
- Promover a **concorrência** sem a programação explícita com _threads_ (aspectos internos tratados em Programação Concorrente)

# Aula 02 - Desenho de uma aplicação que apresenta informação meteorológica

_22-02-2019 (17:00/18h30 - G.2.07)_

**Sumário**

- Princípios **básicos** do desenvolvimento de *software*
  - Dividir um problema "grande" e difícil de lidar em vários sub-problemas de pequena complexidade.
  - Princípio da responsabilidade única
    - Qualquer construção no código (módulo, package, classe, campo, método, parâmetro, variável) deve ter 'apenas' uma responsabilidade que deve ser clara intuída pelo nomo que lhe atribuímos
- Aplicações com fonte de dados, e.g. Base de Dados, ficheiros, Web API, ou outra.
- Distinção entre Web APP (`->` GUI) e Web API (`->` dados em Json, XML, CSV, ou outro)

---

- Exemplo de utilização da [Weather Web API](https://www.worldweatheronline.com/developer/api/historical-weather-api.aspx)

- Desenho das classes `WeatherInfo` e `LocationInfo` para representarem os dados retornados pela API
- Desenho da classe `WeatherWebApi`
  - Definição do método `public List<WeatherInfo> pastWeather(double lat, double log, LocalDate from, LocalDate to)`
  - Definição e início da implementação do método `List<LocationInfo> search(String query)`

- Pedidos HTTP numa aplicação Java com classe `URL`.
- Ler o corpo da resposta HTTP com `InputStream`.
- Processamento do `InputStream` com: `new BufferedReader(new InputStreamReader(inputStream)))`
- Encadeamento baseado no padrão de desenho **Decorator**:
  - `BufferedReader` e `InputStreamReader` com o mesmo tipo base `Reader`
  - `BufferedReader` encapsula qualquer subtipo de `Reader`
  - `BufferedReader(Reader)` 
  - Semelhanças estruturais com o padrão de desenho **Composite**.

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/b205659fdea7b452161cc7c934e80a2b69424a2b)
- [Weather API](https://www.worldweatheronline.com/developer/api/docs/historical-weather-api.aspx)
- Princípios [SOLID](https://en.wikipedia.org/wiki/SOLID)

---

# Aula 03 - Testes Unitários. Eliminação de código repetido através da criação de novas abstrações

_27-02-2019 (14:00/17h30 - C.0.01)_

**Sumário**

- Apresentação e análise da implementação do métodos `pastWeather` e `search` de `WeatherWebApi` iniciados na aula anterior
- Desenho de testes unitários
  - Servem como especificação formal dos requisitos do código
  - Normalmente levam a um melhor "desenho" do código, uma vez que o código tem que ser testável isoladamente.
  - Se realizados antes do código podem servir para influenciar o próprio desenho do código a testar
  - Deve testar o código nas situações de utilização correta e incorreta
  - As verificações (asserções) devem ser mais específicas ou genéricas, consoante o código/dados a testar está totalmente no controlo de quem o testa ou não
  - O desenho dos testes deve respeitar os seguintes princípios para cada teste:
    - São automáticos (não requerem qualquer intervenção humana)
    - Podem correr isoladamente
    - É independente de outros testes
    - É independente da ordem com que os testes correm

- Implementação de testes unitários para a classe `WeatherWebApi` 

- Refactor da classe `WeatherWebApi` criando a interface com a abtração `Request`
  
**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/ae85fe3fed540b9e5a5706810161e8ade84737de)

---

# Aula 04 - **try-with-resources**. Injeção de dependências via construtor. PD *Strategy* e *Template Method*

_01-03-2019 (17:00/18h30 - G.2.07)_

**Sumário**

- Cuidados na libertação de recursos nativos -- `close()`
- _try-with-resources_ e interface `AutoCloseable` `<=>` `IDisposable` no .net

- Padrão de Desenho **Strategy** -- Cada estratégia concreta fornece uma implementação de `Request`.
- Interface `Request` como base de `MockRequest` e `HttpRequest`.
- Colocação em `HttpRequest` a concretização do pedido HTTP.
- Implementação de um `MockRequest` que simula o pedido HTTP lendo de um ficheiro.
  
- **Injeção de Dependência** via construtor.
- Divisão entre Domínio e código utilitário: `package pt.isel.leic.mpd.v1819.li51n.weatherapi` e `pt.isel.leic.mpd.v1819.li51n.utils`.

- Eliminação de código repetido entre os métodos `getLines()` de `HttpRequest` e `MockRequest`
- _Refactoring_ com aplicação do padrão de desenho **Template Method**:
  - Nova classe `BaseRequest` com método `getLines()` -- **método template** com o esqueleto do algoritmo comum a todas as políticas de obtenção de `InputStream`;
  - Duas especializações que implementam o método abstrato `openStream()` com a parte variável do algoritmo -- **método gancho** -- obtendo o `InputStream` a partir de um `URL` ou de um ficheiro.

---

**Recursos**

- Código da aula
  - [Commit 1](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/8c1352f3bfb6e65accdd0dca6f6c5b9822c5c155)
  - [Commit 2](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/8a81777c8c67155c30c75ef77b1775efe78a460d)

- PD [Template method](https://en.wikipedia.org/wiki/Template_method_pattern)
- PD [Strategy](https://en.wikipedia.org/wiki/Strategy_pattern)

---

# Aula 05 - Queries naif; _Behavior Parameterization_

_06-03-2019 (14:00/17h30 - C.0.01)_

- _Code Coverage_ - O que é e como é obtido.

- Execução de queries sobre o histórico do tempo em Fevereiro de 2019:
   1. Filtrar os dias em que esteve a temperatura máxima e mínima acima, abaixo e entre os valores passados como parâmetro:
      - `getWeatherInfoWithMaxTemperaturesAbove`
      - `getWeatherInfoWithMaxTemperaturesBetween`
      - `getWeatherInfoWithMinTemperaturesAbove`
      - `getWeatherInfoWithMinTemperaturesBetween`
   2. Abstração sobre o critério de pesquisa através de uma interface -- `Filter<T>`
- Distinção entre parametrização de **valor** vs **comportamento**
- Introdução à técnica de **Behavior Parameterization** (Cap 2 -- Modern Java in Action)
- **Comportamento** parametrizado através de uma função.
- Um **Tipo Função** = Interface com 1 método (_Interface Funcional_)
- Introdução às **Expressões Lambda** como representação de **métodos anónimos** (Cap 3 -- Modern Java in Action):
  - Tal como uma _inner classe anónima_ resulta na criação de uma nova classe com um nome atribuído pelo compilador.
  - Uma **expressão lambda** resulta na criação de um novo método com um nome atribuído pelo compilador (**método anónimo**)
- A utilização de **expressões lambda** evidencia a **parametrização de comportamento** onde é visível a passagem explícita de **código por parâmetro**.

- `Queries`  - eliminar a dependência do **Modelo de Domínio** com de métodos utilitários genéricos.
- Distinção entre **parâmetros formais** vs **parâmetros (argumentos) atuais**
- Noção de **parâmetro de tipo** e **tipo parametrizado** (genérico)
- **Métodos Genéricos**: Métodos com parâmetros de tipo
- **Inferência** dos parâmetros de tipo da Expressão Lambda
  
---

**Recursos**

- Código da aula
  - [Commit 1](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/8c1352f3bfb6e65accdd0dca6f6c5b9822c5c155)
  - [Commit 2](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/8a81777c8c67155c30c75ef77b1775efe78a460d)
  - [Commit 3](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/27a52f7f8f5a5e4309022446773b6c9152f417f1)
  - [Commit 4](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/4737fb2df7cd91105fa659145beca85c503e5783)
- [Modern Java in Action](https://www.manning.com/books/modern-java-in-action) - capítulo 2 e Capítulo 3
- [TPC 1](TPC#tpc-01)

---

# Aula 06 - *Queries* sobre `Iterable` com implementação *eager*

_08-03-2019 (17:00/18h30 - G.2.07)_

- Correção do [TPC1](TPC#tpc-01)
  
- Implementação de métodos utilitários **parametrizados**: `filter`, `map`, `skip` e `count`.
- **Operações Terminais** – produzem resultados que NÃO são sequências. E.g. `count()`.
- **Operações Intermédias** - produzem novas sequências. E.g. `map()` e `filter()`.
- Introdução das operações de `Queries` no parsing em `WeatherWebApi`

---

- Noção de **Sequência**
- Exemplos de tipos sequência: `Iterable`, `IEnumerable` (em .Net), `Sequence` (em Kotlin).
- Comparação entre [Sequencias versus Colecções](docs/collections-versus-sequences.pdf).

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/f7dec09e7e486ef4081ad66ba097b901b9ca79d7)
- [TPC 2](TPC#tpc-02)

---

# Aula 07 - *Queries* sobre `Iterable` com implementação *lazy*

_13-03-2019 (14:00/17h00 - G.2.10)_

- Correção do [TPC 2](TPC#tpc-02)

- `LazyQueries` - implementação _Lazy_.
- Noção de **Sequência**
- Exemplos de tipos sequência: `Iterable`, `IEnumerable` (em .Net), `Sequence` (em Kotlin).
- Implementação das operações _Lazy_ com `Iterable`.
- Implementação lazy de `map()`, `filter` e `limit` em `LazyQueries`: `return () -> new [Map|Filter|Limit]Iterator();`
- Características de uma **Sequência**:
  1. _Lazy_ – elementos computados _on demand_
  2. [Deforestation](https://en.wikipedia.org/wiki/Deforestation_(computer_science))
     – eliminar estruturas auxiliares (e.g. listas) em operações intermédias
     (e.g. `filter()`, `map()`, `limit()`, etc).
  3. Podem ser infinitas (e.g. `iterate()`)
- “_You can see a sequence as a set of values spread out in time. In contrast, a collection is a set of values spread out in space (here, computer memory)._” (cited in _Modern Java in Action_)

---
**Recursos**

- [Código da aula]
  - [Commit 1](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/cff027338b6ddf46c161dbf59852db8a1d5ef4e6)
  - [Commit 2](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/1866768cd1d1d565468f498e06d917f48d691119)
- [TPC 3](TPC#tpc-03)

---

# Aula 08 - Notação Json. Biblioteca Gson

_15-03-2019 (17:00/18h30 - G.2.07)_

- Correção do TPC3
- Introdução à notação [**JSON**](http://json.org/)
- Análise da estrutura da resposta JSON de `api.worldweatheronline.com` para `/search` e `/pastWeather`
- Implementação das classes DTO de suporte à API Rest de World Weather Online.
- Implementação de `WeatherRestApi` como implementação da interface `WeatherApi`

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/cff027338b6ddf46c161dbf59852db8a1d5ef4e6)
- Correção do TPC
  - [TPC 3-1](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/fbb0623d319c48cd853fbe2641c6d55adf722a90)
  - [TPC 3-2](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/600b671ea1b82e33d08470643d6ed255a9e9cb9f)
- [Biblioteca Gson](https://github.com/google/gson/blob/master/UserGuide.md)

---

# Aula 09 - Domain Model vs DTOs. Suporte do formato Json na aplicação `weather`

_20-03-2019 (14:00/17h00 - G.2.10)_

- Reestruturação da class `WeatherWebApi` de modo a suportar o formato CSV e JSON.
  - `WeatherWebApi` passa de classe para interface. Todos os métodos públicos da classe passam para a interface.
  - Clientes da classe `WeatherWebApi` passam apenas a conhecer a interface.
  - Duas implementações, uma para cada formato suportado
    - `WeatherWebApiCsv` - Suporta formato CSV
    - `WeatherWebApiJson` - Suporta formato Json
  - `BaseWeatherApi` - Código comum às implementações
    - Classe abstrata
    - Clientes não usam **nunca** esta classe diretamente
  
- **DTOs** definidos por: `WeatherInfo` e `LocationInfo`, etc. Todos os tipos dos packages `pt.isel.leic.mpd.v1819.li41d.weatherapi.dto` e `pt.isel.leic.mpd.v1819.li41d.weatherapi.jsonDto`
- **DTOs**:
  - imutáveis e **sem** relações entre entidades.
  - Instanciados pelo _Data Source_, e.g. `WeatherWebApi`
  - Conceito de **DTO**
- **Model**:
  - Associação entre **Entidades de Domínio**: e.g. `Location` `--->*` `Weather`
  - **Independente** do _Data Source_, e.g. `WeatherWebApi`
  - Instanciados por serviços, e.g. `WeatherService`
- `WeatherService` `------>` `WeatherWebApi` `------>` `Request`

---
**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/6c298bd1f2ecf811133ff2a2046b9af9680623a3)
- [Data transfer object](https://en.wikipedia.org/wiki/Data_transfer_object)
- [Domain Model](https://en.wikipedia.org/wiki/Domain_model)

---

# Aula 10 - Domain Model - tipos e operações

_22-03-2019 (17:00/18h30 - G.2.07)_

- Definição do Domain Model para a aplicação `weather`
  - Operações de domínio: `WeatherService`
  - Entidades de domínio: `Weather` e `Location`

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/4626dcc8a220f33dae7fca3925e2b869c5805e7a)

---

# Aula 11 - Method References

_27-03-2019 (14:00/17h00 - G.2.10)_

- Esclarecimento de dúvidas relativas ao 1º trabalho prático.

- Um **Tipo Função** = Interface com 1 método (_Interface Funcional_)
- **Descritor** de uma Função versus **Assinatura**
- **Descritor** de uma Função: `Tipos de Parâmetros` `=>` `Tipo de Retorno`
- Sintaxe de **Method References** e conceito de **target reference**
- As 3 formas de **target reference** em Java -- exemplos:
  - métodos estáticos e.g. `Math::random`;
  - métodos de instância para um objecto existente --e.g. `out::println`
  - método de instância para objecto, que corresponderá ao **primeiro argumento da lambda** -- e.g. `WeatherInfo::getTempC`
- Preferência pela utilização de **Method Reference** no lugar de lambda, sempre que a lamba apenas faça o reencaminhamento para um método => **Evita uma indireção adicional**

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/6f38f504c396a29756b3428ddac60156e17a8b00)
- [Modern Java in Action](https://www.manning.com/books/modern-java-in-action) - Secção 3.6

---

# Aula 12 - Aula prática

_29-03-2019 (17:00/18h30 - G.2.07)_

Aula prática de apoio à realização do 1º trabalho prático.

---

# Aula 13 - Interfaces funcionais definidas no *package* `java.util.function`. Composição de funções

_03-04-2019 (14:00/17h00 - G.2.10)_

- Papel da Anotação `@FunctionalInterface`
- Análise de funções do *package* `java.util.function` e respetivos **descritores de
  funções**: `Predicate<T>`, `Function<T,R>`,  `Supplier<T>` e `Consumer<T>`.

- Conceito de [_Higher-order function_](https://en.wikipedia.org/wiki/Higher-order_function)
- Métodos `default` e interfaces -- **Capítulo 13**
- Exemplos de métodos default na API de `Function`: `compose()` e `andThen()`
- Análise dos parâmetros genéricos de `Function.andThen()`
- Exemplo de utilização do `andThen()`: 

```java
Request r = new HttpRequest();
Function<String, String> counter = path -> { count[0]++; return path; };
Function<String, Iterable<String>> req = counter.andThen(r::getLines);
```

- Análise da utilização equivalente com `compose()`
- Implementação da função utilitária `max(Iterable<T> src, Comparator<T> cmp)`
- Análise da função de ordem superior `Comparator.Comparing(Function<T, Comparable<R>> prop)`
- Implementação de uma função utilitária `comparing`: `<T, R extends Comparable<R>> Comparator<T> comparing(Function<T, R> getter)`
- Análise da função de ordem superior `Comparator.andThen(Function<T, Comparable<U>> getter2)`
- Encadeamento de chamadas  sucessivas com `andThen()`

- **Versão 2**: Implementação de `Comparator<T, U> andThen(Function<T, U> getter2)`
- Evidenciar a aplicação do padrão de desenho _Decorator_ na implementação do `andThen`
- Simplificação do padrão de desenho _Decorator_ com recurso a métodos `default`
- **Versão 3**: Implementação de `Cmposable<T, U> andThen(Function<T, U> getter2)`
- Evidenciar o efeito numa [API
  Fluente](https://en.wikipedia.org/wiki/Fluent_interface) como por exemplo:

```java
Composable<WeatherInfo> cmp = comparing(WeatherInfo::getDesc)
                                .andThen(WeatherInfo::getTempC)
                                .andThen(WeatherInfo::getPrecipMM)
                                .andThen(WeatherInfo::getDate);
```

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/e8a2bec122601246a1d21900d02cafd088fa2980)
- [Modern Java in Action](https://www.manning.com/books/modern-java-in-action) - Secção 3.6

---

# Aula 14 - Streams Java 8 (introdução)

_05-04-2019 (17:00/18h30 - G.2.07)_

- Substituição de `LazyQueries` e `Iterable` no package `weather` por `java.util.stream`.
- **Streams API do Java 8** NÃO é só a disponibilização de um conjunto de
  funções (e.g. `map`, `filter`, `limit`, etc) utilitárias mas também:
   1. Linguagem fluente => Maior expressividade
   2. Processamento on demand/lazy (`<=>` `Queries` com `Iterable`)
   3. Internal vs. external iteration (`spliterator()` vs `iterator`)
   4. ~Capacidade de Processamento paralelo~ (**!!!! Cuidado !!!!**).
- Exemplo API fluente:

```java
Integer maxTemp = data
    .filter(s -> !s.startsWith("#")) // Filter comments
    .skip(1)                         // Skip line: Not Available
    .filter(isEvenLine)              // Filter even lines
    .map(WeatherInfoDto::valueOf)
    .map(WeatherInfoDto::getTempC)
    .max(Integer::compare)
    .get();
```

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/90b127fdd830306a318a0b8f46d4fb5f405f7ddb)
- [Interface Stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)
- [Modern Java in Action](https://www.manning.com/books/modern-java-in-action) - Capítulo 4

---

# Aula 15 - Streams Java 8 - `Spliterator`

_10-04-2019 (14:00/17h00 - G.2.10)_

- Formas de iterar sobre `Stream`: 
    - **Iterador Externo** – Obtém (**ASK**) os elementos do iterador: `iter = data.iterator(); T item = iter.next(); item.…` 
    - **Iterador Interno** – Diz (**TELL**) ao iterador o que fazer: `iter = data.spliterator(); iter.tryAdvance(item -> … )` 
- **Operações Terminais** – produzem resultados que NÃO são Streams. E.g. void, `List`, Array, etc.
- **Operações Intermédias** - produzem novos Streams.
- !!!! **Streams NÃO podem ser iterados mais que 1 vez**!!!! => Exceção: `stream has already been operated upon or closed”`
- "_you can see a stream as a set of values spread out
in time. In contrast, a collection is a set of values spread out in space (here, computer memory)_"
- Opções para iterar um `Stream` mais que 1x:
  - `Supplier<Stream<...>>` -- mas pode implicações em IO.
  - Guardar o resultado do `Stream` em memória e.g. `arr = str.toArray(...)` e posteriormente usar `Stream.of(arr)`.

- Como implementar uma operação sobre `Stream` que retorna um novo `Stream`?
   1. Implementar um iterador `=>` preferencialmente `Spliterator`
   2. Criar um stream a partir do iterador anterior com
      `StreamSupport.stream(…)`;
- Vantagens de `Spliterator`: 
   1. “_lower per-element access costs_”, Bryan Goetz
   2. `Stream` trabalha intrinsecamente com `Spliterator`, logo se usar
      `Iterator` implica ser convertido.
- **Exercício**: implementação de uma operação `collapse()` que junta elementos adjacentes iguais:
  - `static <T> Stream<T> collapse(Stream<T> src)`
- **versão 1** - Implementação de um iterador auxiliar `IteratorCollapse`.
- **versão 2** - Implementação de um iterador auxiliar `SpliteratorCollapse`.
- Overheads da conversão de `Iterator` em `Stream` (**versão 1**): 

```java
Iterable<T> srcIter = () -> src.iterator();
Iterable<T> res = () -> new IteratorCollapse(srcIter); // Overhead 1: () -> ...
return StreamSupport.stream(res.spliterator(), false); // Overhead 2: res.spliterator()
```

- `AbstractSpliterator` -- base para iteradores sem capacidade de processamento paralelo.
- Implementação de um `SpliteratorCollapse` `<=>` `CollapseIterator`:
  - ++ conciso
  - um único método ` boolean tryAdvance(Consumer< T> action)`
  - **sem** _overhead_ de conversão de `Iterator` `--->` `Spliterator`: `stream(new CollapseSpliterator<>(src.spliterator()), false)`

- Método `Stream.reduce()`
  - Redução imutável de uma Stream
  - Implementar em `Sequence` `reduce(T seed, BinaryOperator<T> acc)`
  - Implementar em `Sequence` `reduce(U seed, BiFunction<U, T, U> acc)`
  - Testar o `reduce()` para fazer `max` e um `sum`
  - Análise de um caso de um `reduce()` com estado mutável patilhado.
  - Realização de um `toList` através de um `reduce`:
    - através de `reduce(U, BiFunction<U, T, U>, BinaryOperator<U>)`
    - papel do `combiner`
    - `parallel().reduce(new LinkedList<Integer>(), (lst, curr) -> {...});`
  - **resultados inconsistentes** !!!!

---

**Recursos**

- Código da aula
  - [Commit 1](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/4eb870915d8a66bb23219799e88d9f0837e44ee5)
  - [Commit 2](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/e9143c8a4930234a1734bda73961feee87e408c9)
- [Interface Stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html)
- [Modern Java in Action](https://www.manning.com/books/modern-java-in-action) - Capítulo 4

---

# Aula 16 - Aula prática

_12-04-2019 (17:00/18h30 - G.2.07)_

Aula prática de apoio à realização do 1º trabalho prático.

---

# Aula 17 - Aula prática

_17-04-2019 (14:00/17h00 - G.2.10)_

Aula prática de apoio à realização do 1º trabalho prático.

---

# Aula 18 - Método `Stream.collect` e interface `Collector`

_26-04-2019 (17:00/18h30 - G.2.07)_

- `collect` -- _mutable reduction operation_
- Detalhe de `<R> R collect(Supplier<R>, BiConsumer<R,? super T>, BiConsumer<R,R>)`
- Evidenciar o facto de `collect` receber `Consumers` que retornam `void` e como tal pressupõem que actuam sobre os parâmetros recebidos.
- Utilização de `collect` com _method handles_ `.collect( ArrayList::new, List::add, List::addAll );`
- Método `<R,A> R collect(Collector<? super T,A,R> collector)`
- Interface `interface Collector<T, A, R>`
- Collectors de `java.util.stream.Collectors`: Disponibiliza um conjunto de métodos estáticos, em que cada um deles retorna um `Collector` com um determinado objetivo
  - `toList()`;
  - `counting()`
  - `maxBy()`
  - ` joining(CharSequence delimiter)`

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/1223c9531353c71e8b7966e36434230da1aecc79)

- Método Collect
  - [Overload sem `Collector`](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#collect-java.util.function.Supplier-java.util.function.BiConsumer-java.util.function.BiConsumer-)
  - [Overload com `Collector`](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#collect-java.util.stream.Collector-)
- [Interface `Collector`](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Collector.html)
- [Classe Collectors](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Collectors.html)

---

# Aula 19 - Sequencial vs Paralelo

_03-05-2019 (17:00/18h30 - G.2.07)_

- Distinção entre Concorrência `!=` Paralelismo
- Programação assíncrona `=>` objectivo: **NÃO Bloquear**
- **Partilha de estado mutável** => sincronização (FORA do âmbito de MPD)
- Evitar **Partilha de estado mutável**

---

- Exercício: contar o número de total de linhas de uma sequência de ficheiros.
- `java.io`
- `java.nio.Files` -- **Atenção** tem API bloqueante
- `Files.lines(path).count()` -- bloqueante
- Modelo de chamada síncrono
- Exercício: Contabilização do número de linhas de vários ficheiro
  - **Versão 0**: Execução sequencial
  - **Versão 1**: Utilização de uma `Stream` paralela.

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/469dbd6f106becd8b75528c3f1256166765e0dc3)

---

# Aula 20 - Sequencial vs Paralelo (continuação)

_08-05-2019 (14:00/17h00 - G.2.10)_

- Exercício: Contabilização do número de linhas de vários ficheiro (continuação);
  - **Versão 2**: paralelização através da criação explícita de instâncias de `Thread`
    - API de `Thread`: `Thread(Runnable)`, `start()` e `join()`.
    - !!! _Overhead_ na manipulação explícita de _Threads_ !!!
    - Esquematização num diagrama de sequência que evidencia a diferença entre o modelo de chamada **síncrono** versus **assíncrono**.

  - **Versão 3**: Utilização de um _Thread Pool_ (e.g. `ExecutorService`).
    - Distinção entre _Thread_ `!=` _Task_ (processamento `!=` trabalho)
    - API de `ExecutorService`: `Future<T> submit(Callable<T>)`; `T get()` de `Future<T>`

---
**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/9f03a33eb6988db17b1d8c9fab3111fbadd9e354)

---

