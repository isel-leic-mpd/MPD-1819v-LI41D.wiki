- [Aula 01 - Apresentação](#aula-01---apresenta%C3%A7%C3%A3o)
- [Aula 02 - Desenho de uma aplicação que apresenta informação meteorológica](#aula-02---desenho-de-uma-aplica%C3%A7%C3%A3o-que-apresenta-informa%C3%A7%C3%A3o-meteorol%C3%B3gica)
- [Aula 03 - PD Decorator, try-with-resources, AutoCloseable](#aula-03---pd-decorator-try-with-resources-autocloseable)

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

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/e4b69b12b1f56d9040494ca4eb17046920edaa07)
- [Weather API](https://www.worldweatheronline.com/developer/api/docs/historical-weather-api.aspx)
- Princípios [SOLID](https://en.wikipedia.org/wiki/SOLID)

---

# Aula 03 - PD Decorator, try-with-resources, AutoCloseable

_27-02-2019 (14:00/17h30 - C.0.01)_

**Sumário**

- Cuidados na libertação de recursos nativos -- `close()`
- _try-with-resources_ e interface `AutoCloseable` `<=>` `IDisposable` no .net
- Processamento do `InputStream` com: `new BufferedReader(new InputStreamReader(inputStream)))`

**Recursos**

- [Código da aula](https://github.com/isel-leic-mpd/MPD-1819v-LI41D/commit/e4b69b12b1f56d9040494ca4eb17046920edaa07)
- [Weather API](https://www.worldweatheronline.com/developer/api/docs/historical-weather-api.aspx)
- Princípios [SOLID](https://en.wikipedia.org/wiki/SOLID)
