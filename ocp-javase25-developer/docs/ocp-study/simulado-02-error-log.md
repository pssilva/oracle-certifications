# Error Log — Simulado 02 · OCP Java SE 25 (1Z0-831)

> Registro dos erros do `docs/questions-exam/simulado-02.md`, organizado por tópico do exame.
> Para cada erro: **o que marquei → gabarito → armadilha → regra para fixar → onde revisar**.
> Gabarito conferido contra os `RSP_GABARITO_CAPnn.md` de cada módulo.
> Uma questão só sai do log depois de ser acertada **duas vezes seguidas** em revisões espaçadas (D+3 e D+7).

---

## Resultado — 21/11/2026

**9 / 50 (18%)** · meta de aprovação 68% (34) · faltaram **25 acertos** · tempo 118 / 120 min

| Prioridade | Tópico | Acertos | % | Simulado 01 | Questões erradas |
|:--:|---|--:|--:|--:|---|
| 🔴 1 | T3 Princípios de orientação a objetos | 1 / 11 | 9% | 2 / 11 | 20, 29, 32, 34, 35, 36, 37, 48, 49, 50 |
| 🔴 2 | T1 Data, hora, texto, números e booleanos | 1 / 6 | 17% | 0 / 6 | 04, 21, 23, 30, 42 |
| 🔴 3 | T6 Streams e expressões lambda | 2 / 7 | 29% | 2 / 7 | 07, 14, 15, 17, 40 |
| 🔴 4 | T2 Controle de fluxo | 0 / 4 | 0% | 1 / 4 | 01, 13, 18, 45 |
| 🔴 5 | T7 Empacotamento e implantação | 0 / 4 | 0% | 2 / 4 | 25, 28, 43, 47 |
| 🔴 6 | T8 Concorrência | 0 / 4 | 0% | 3 / 4 | 03, 06, 39, 44 |
| 🔴 7 | T9 E/S (java.io e java.nio.file) | 0 / 3 | 0% | 0 / 3 | 05, 19, 27 |
| 🟠 8 | T4 Tratamento de exceções | 1 / 4 | 25% | 3 / 4 | 02, 16, 33 |
| 🟡 9 | T5 Arrays e coleções | 3 / 5 | 60% | 2 / 5 | 09, 31 |
| 🟡 10 | T10 Localização | 1 / 2 | 50% | 1 / 2 | 41 |

Acertos: 08, 10, 11, 12, 22, 24, 26, 38, 46.

> **Correções na folha de respostas** (`docs/questions-exam/simulado-02.md`):
> - **Resultado:** estava `10 / 50 (20%)`, mas há só 9 ✔ (a soma da tabela por tópico também dá 9). O correto é **9 / 50 (18%)**.
> - **Q06**: a coluna Gabarito dizia `C`, mas o oficial (`RSP_GABARITO_CAP13`) é **`F`**. `execute()` retorna `void`, então a linha n1 não compila. `C` só valeria com `submit()`.
> - **Q35**: a coluna Gabarito dizia `D`, mas o oficial (`RSP_GABARITO_CAP06`) é **`F`**. A linha 9 não compila (falta `super(int)`).
> - As duas trocas não mudam o placar: Q06 (marcou E) e Q35 (marcou C) continuam erradas.
>
> ⚠️ **Q44 (`QCAP13_19`): o gabarito do livro diverge do JDK real.** O livro dá `E, G` ("espera para sempre"), mas virtual threads são **sempre daemon**, então a JVM encerra quando o `main` termina, mesmo sem `close()`. Testado no OpenJDK 25.0.3: 5 execuções, todas com `exit=0` e a ordem da saída mudando. O comportamento real é só `E`. Veja a regra no T8.

### Comparação com o Simulado 01

- **Caiu de 16 para 9.** Os dois simulados não têm **nenhuma questão em comum** (cruzamento das folhas), então revisar as questões erradas do 01 não ajudou no 02. A revisão precisa fixar **regras**, não respostas.
- **Repetiu nos dois:** T9 com 0%, T3 abaixo de 20%, T1 abaixo de 20% e ordem de inicialização errada (Q29 e Q35 aqui; T3 no 01).
- **Piorou:** T8 (3 → 0), T7 (2 → 0) e T4 (3 → 1). São tópicos de **nomes de API e regras de sintaxe**, que se perdem sem revisão espaçada.
- As colunas R1 e R2 do log do simulado 01 ([`simulado-01-error-log.md`](simulado-01-error-log.md)) estão em branco. Se as revisões foram feitas, marque-as. Se não, essa é a primeira causa a corrigir.

### Diagnóstico transversal (vale mais que qualquer tópico)

| Padrão | Questões | Ação |
|---|---|---|
| **Múltipla escolha parcial**: acertou parte, mas marcou a mais ou deixou de fora (vale zero) | 01, 02, 03, 05, 07, 13, 17, 19, 21, 23, 28, 30, 31, 32, 33, 34, 36, 40, 41, 44, 48, 49 (**22 de 41 erros**) | Julgue **cada alternativa como V/F isoladamente**, com o motivo em 3 palavras, e só então marque. Em 7 delas (13, 23, 28, 30, 32, 33, 36) houve alternativa **a mais**: desconfie de "parece certo". Em 6 (17, 19, 28, 34, 48, 49) faltou alternativa: pergunte "e esta, por que **não** valeria?". |
| **Erro de compilação não visto**: o código não compila e você escolheu uma saída ou outra opção | 06, 16, 20, 25, 27, 35, 43 · e parcial em 34 | Faça a **varredura de compilação** (checklist abaixo) **antes** de executar mentalmente. Neste simulado, **12 das 41 erradas** (06, 16, 18, 20, 25, 27, 34, 35, 36, 37, 42, 45) tinham erro de compilação como resposta. |
| **Achou o erro, mas na linha errada**: percebeu que não compila e apontou a linha ou o motivo errado | 18, 37, 42, 45 | Achar um erro não basta: confira **a linha exata e o motivo**. A opção que dá o motivo errado é a isca (Q45, Q42). |
| **"Não compila" falso**: marcou erro em linha válida | 36 (linhas 5 e 7), 37 (linha 10), 50 (linha 8) | Sem uma regra concreta, assuma que compila. Sobrecarga (Q37 L10), `;` solto após método (Q36 L7) e `Outer.this.x` (Q50) são válidos. |
| **API inventada ou nome errado** | 03, 19, 28, 39, 43, 47 | O exame inventa nomes plausíveis (`ofPlatformThread`, `getStream`, `testLock`, `jdk.base`, `java.core`). Monte a lista "existe / não existe" (abaixo). |
| **Resposta única com duas letras** | 37 (marcou C, F) | Se o enunciado não diz *Choose all that apply*, **só uma** letra vale. Duas marcadas é erro garantido. |
| **Tempo**: 118 de 120 min | — | Faça uma 1ª passada de no máximo 1,5 min por questão, marque as dúvidas e revise só as marcadas. |

### Checklist de varredura de compilação (≈ 30 s por questão de código)

Use antes de calcular qualquer saída. Todos os itens vieram de erros reais dos simulados 01 e 02.

1. **Declarações**: `module` × `class` (Q25); `implements` × `extends` para interface (Q34); `case Tipo var when …`, já que padrão sem tipo não compila (Q18); `case 'B', 'C'` e nunca `case 'B': 'C':` (Q45).
2. **Visibilidade herdada**: método de interface implementado **sem `public`** não compila (Q20).
3. **Construtores**: superclasse sem construtor sem args exige `super(...)` explícito (Q35).
4. **Classe concreta**: implementa **todos** os abstratos herdados? Sobrecarga não conta (Q37).
5. **Nomes repetidos**: parâmetro do `catch`, do lambda ou do multi-catch colidindo com variável local ou parâmetro do método (Q02, Q15, Q16).
6. **Checked exceptions**: `throw new FileNotFoundException()` sem `throws` (Q16); `catch` de checked que o `try` não lança (Q02 A).
7. **Tipos de retorno de API**: `execute()` → `void` (Q06); `readAllLines()` → `List` (Q27); `ServiceLoader.stream()` → `Stream<Provider<T>>` (Q43); `LongStream.findFirst()` → `OptionalLong` (Q40); `collect(joining())` → `String` (Q07).
8. **Cast e promoção**: `(int)a + b` só converte `a` (Q42); `byte + short` → `int` (Q30); `return` de tipo maior que o declarado (Q42, Q49 E).
9. **Sintaxe de recursos**: `try (A a = …; B b = …)` usa `;` e um tipo por recurso (Q16).

### Lista "existe / não existe" (nomes que caíram)

| Existe ✅ | Não existe ❌ (isca do exame) |
|---|---|
| `Thread.ofPlatform()`, `Thread.ofVirtual()`, `new Thread()` | `Thread.ofPlatformThread()` |
| `Executors.newCachedThreadPool()` (plataforma), `newVirtualThreadPerTaskExecutor()` (virtual) | `Executors.newPlatformThreadPool()`, `newPlatformThreadPerTaskExecutor()` |
| `ReentrantLock.lock()`, `tryLock()`, `tryLock(tempo, unidade)`, `unlock()` | `testLock()`, `attemptLock()` |
| `ServiceLoader.load(X.class).stream()` | `getStream()` |
| `requires java.base mandated` (`java --describe-module` ou `-d`) | `java.core`, `java.lang` como módulo, `requires mandated …` |
| Módulos `java.base`, `java.desktop`, `java.logging`, `java.sql`, `jdk.compiler`, `jdk.jshell` | `jdk.base`, `java.util` (é pacote), `jdk.xerces` |
| `Locale.of("pt", "BR")`, `new Locale.Builder()….build()` | `Locale.create(...)` |
| `Files.walk()`, `Files.walkFileTree()`, `Files.isSymbolicLink()`, `LinkOption.NOFOLLOW_LINKS` | método para apagar uma árvore inteira (`Files.delete` só apaga diretório **vazio**) |

---

## T3 — Princípios de orientação a objetos (1/11) 🔴

Este é o tópico de maior peso (11 de 50, 22% da prova). Sozinho, ele explica 10 dos 25 acertos que faltaram.

| Q | Fonte | Marquei | Gabarito | Armadilha | Regra para fixar |
|--:|---|---|---|---|---|
| 20 | `01-beyond-classes/QCAP07_07` | B | **E** | Calculou a saída sem checar a visibilidade | Métodos abstratos de interface são **implicitamente `public`**. A implementação não pode reduzir o acesso, então `int getNumOfGills(int)` sem `public` (linha 6) não compila. A linha 5 é **sobrecarga** válida, com parâmetros diferentes. |
| 29 | `01-class-design/QCAP06_16` | B | **D** | Esqueceu o `static` da subclasse e a ordem super → sub | Ao carregar `Scorpion`: `static` da super (`u`) → `static` da sub (`q`), **uma vez só**. Em cada `new`: inicializadores de instância da super, em ordem (`c`, `r`) → construtor da super → instância da sub (`m`). `new Arachnid()` **não** roda nada de `Scorpion`. Saída: `uq uq uqcrcrm`. |
| 32 | `01-class-design/QCAP06_03` | B, E, F | **B, C** | "Mesmo tipo de retorno" pareceu obrigatório | **Assinatura = nome + parâmetros** (o retorno não entra). Sobrescrita (instância) e ocultação (`static`) exigem a **mesma assinatura**, mas o retorno pode ser **covariante**, então "mesmo retorno" é falso. Sobrecarga exige assinatura **diferente**. |
| 34 | `01-beyond-classes/QCAP07_06` | D | **D, E** | Não viu `class … extends Herbivore` | Classe **`implements`** interface; interface **`extends`** interface. `abstract interface` (linha 1) é legal e redundante. A linha 8 é sobrecarga, não sobrescrita inválida. Método `abstract` com corpo (linha 4) não compila. |
| 35 | `01-class-design/QCAP06_19` | C | **F** | Calculou a saída; não viu o `super()` implícito | Se a superclasse só declara `Reptile(int)`, o construtor `Lizard(int hatch) {}` recebe um `super()` implícito, que **não existe** → a linha 9 não compila. Corrigido com `super(hatch)`, imprimiria `BALizard`. |
| 36 | `01-beyond-classes/QCAP07_24` | B, D, E, F | **B, E** | Achou que `private` de instância não chama `static`, e que `;` após o método é erro | Em interface: **membro `static` só chama `static`** (linhas 3 e 6 erram). Membro de instância (`default`, `private`) chama **tudo**: abstrato, `default`, `private` e `static` (linha 5 ok). Um `;` sobrando após o método (linha 7) é uma declaração vazia, que é legal. |
| 37 | `01-beyond-classes/QCAP07_05` | C, F | **E** | Marcou duas letras em questão de resposta única; achou que a sobrecarga é erro | A **primeira classe concreta** (`Beetle`, linha 8) precisa implementar todos os abstratos herdados. `getNumberOfSections(int)` é **sobrecarga** (válida) e não implementa `getNumberOfSections()`. O erro é na **declaração da classe**. `double size = 2.0f` é *widening* ok. |
| 48 | `03-methods/QCAP05_04` | A, B | **A, B, C, E** | Não considerou o *widening* do literal | O literal `6` é `int`. Ele **amplia** para `long`/`float`/`double` e faz **autoboxing** só para `Integer`. Ampliar + encaixotar ao mesmo tempo **não**: `Long x = 6` e `Double x = 6` não compilam. |
| 49 | `03-methods/QCAP05_05` | C, D | **A, C, D** | Achou que `return;` em `void` é erro | `return;` (sem valor) é **permitido** em método `void`. `return null` em `int` não compila (primitivo); `return 9.0` em `int` também não; `return;` em `int` também não. |
| 50 | `01-beyond-classes/QCAP07_25` | D | **B** | Achou que `Zebra.this.x` é inválido dentro da classe local | `Externa.this.campo` é a forma de acessar a instância externa a partir de classe interna ou local. Uma classe local **abstrata** é permitida, e `new Stripes() {}` cria uma subclasse anônima concreta. `message` é efetivamente final. Imprime `x is 24`. |

**Revisar:**
- [Inicializadores de instância e static](../../01-class-design/docs/feynman/inicializadores-de-instancia-e-static/README.md) · [Construtores](../../01-class-design/docs/feynman/construtores/README.md) · [Herança](../../01-class-design/docs/feynman/heranca/README.md)
- [Sobrescrita e métodos de Object](../../01-class-design/docs/feynman/sobrescrita-e-metodos-de-object/README.md) · [Classes abstratas](../../01-class-design/docs/feynman/classes-abstratas/README.md)
- [Interfaces](../../01-beyond-classes/docs/feynman/interfaces/README.md) · [Métodos de interface default, static e private](../../01-beyond-classes/docs/feynman/metodos-de-interface-default-static-e-private/README.md) · [Classes aninhadas](../../01-beyond-classes/docs/feynman/classes-aninhadas/README.md)
- [Métodos](../../03-methods/docs/feynman/metodos/README.md) · [Sobrecarga e varargs](../../03-methods/docs/feynman/sobrecarga-varargs/README.md)

**Para consolidar:**
1. **Ordem de inicialização (reincidente):** escreva de memória a sequência *static super → static sub → [por `new`] instância super → construtor super → instância sub → construtor sub*. Depois crie 3 hierarquias com `print` em cada bloco e confira no `java`.
2. **Tabela de acesso em interface:** quem chama quem (`abstract`, `default`, `static`, `private`, `private static`), com 5 × 5 células de ✔/✘. Compile cada célula ✘ para ver o erro.
3. **Overload × override × hiding:** monte a tabela de assinatura, retorno, acesso, exceções e `static`.

---

## T1 — Data, hora, texto, números e booleanos (1/6) 🔴

Todos os erros foram de operadores e promoção numérica (módulo `14-operators`). Este bloco foi o 1º do plano do simulado 01 e continua fraco.

| Q | Fonte | Marquei | Gabarito | Armadilha | Regra para fixar |
|--:|---|---|---|---|---|
| 04 | `14-operators/QCAP02_11` | C | **D** | `3 * 2 % -3` avaliado como `3 * (2 % -3)` | `*`, `/` e `%` têm **a mesma precedência**, avaliada da esquerda para a direita: `(3*2) % -3 = 6 % -3 = 0`. O **sinal do resto segue o dividendo**. |
| 21 | `14-operators/QCAP02_20` | A, C, E | **A, D, E** | Trocou pré e pós | **Pré** (`++x`) devolve o valor **novo**; **pós** (`x--`) devolve o valor **antigo**. `!` só com `boolean`, `-` só com números. |
| 23 | `14-operators/QCAP02_14` | C, D, E | **B, E, G** | Achou que `&` e `\|` fazem curto-circuito e que `boolean == número` compila | `&` e `\|` **sempre avaliam os dois lados**; só `&&` e `\|\|` fazem curto-circuito. `true == 3` não compila. `==` e `!=` funcionam com objetos (comparam referências). A atribuição retorna o valor atribuído. |
| 30 | `14-operators/QCAP02_02` | A, E | **A, B, D** | Achou que `short` recebe `byte + short` | Promoção binária: operandos menores que `int` viram **`int`**. O destino precisa ser `int` ou mais largo (`long`, `float`, `double`). `short`/`byte` só com cast. |
| 42 | `14-operators/QCAP02_06` | E | **F** | Viu um problema na linha 9 e não viu a linha 3 | O cast tem precedência **maior** que `+`: `(int)fruit + vegetables` → `int + float` = **`float`**, e `float` → `long` no `return` exige cast, então a **linha 3** não compila. A linha 9 é válida: `long` amplia para o parâmetro `double`. |

**Revisar:**
- [Precedência de operadores](../../14-operators/docs/feynman/precedencia-operadores/README.md) · [Operações](../../14-operators/docs/feynman/operacoes/README.md) · [Atribuição, comparação e ternário](../../14-operators/docs/feynman/atribuicao-comparacao-ternario/README.md)
- [Operações e casting](../../01-building-blocks/docs/feynman/operacoes-casting/README.md) · [Primitivos e wrappers](../../01-building-blocks/docs/feynman/primitivos-wrappers/README.md)

**Para consolidar:** no `jshell`, digite e **preveja antes de dar Enter**: `6 % -3`, `-7 % 3`, `7 % -3`, `3 * 2 % 4`, `(int)1.9 + 2.4f`, `byte b = 1; short s = 2; var r = b + s;` (e depois `/vars`), `int x = 5; x++ + ++x`. Anote quantos acertou de primeira e repita até acertar todos.

---

## T6 — Streams e expressões lambda (2/7) 🔴

| Q | Fonte | Marquei | Gabarito | Armadilha | Regra para fixar |
|--:|---|---|---|---|---|
| 07 | `07-streams/QCAP10_11` | B, D, E | **B, C, E** | Não viu que `x -> x++` devolve sempre 1; achou que `String` tem `forEach` | `x -> x++` retorna o valor **antigo**, então o stream fica `1, 1, 1, …` e precisa de `++x`. `joining()` só aceita `CharSequence` (daí `"" + x`). `collect` devolve `String`, que **não** tem `forEach`. Para imprimir, envolva tudo em `System.out.print`. |
| 14 | `06-lambdas-functional-interfaces/QCAP08_12` | B | **A** | Leu `s.compose(t)` como "s depois t" | `f.compose(g)` = **f(g(x))**, ou seja, `g` primeiro: `1*3 + 4 = 7`. `f.andThen(g)` = **g(f(x))**, ou seja, `f` primeiro. |
| 15 | `06-lambdas-functional-interfaces/QCAP08_19` | A | **F** | `Consumer` com zero parâmetros | `Consumer<T>` recebe **1** argumento. O parâmetro do lambda **não pode** ter o nome de uma variável local que já existe (`s`). Method reference é `System.out::println` (`System::out::println` não existe). |
| 17 | `06-lambdas-functional-interfaces/QCAP08_10` | C, D | **A, B, C** | Achou que as variáveis do lambda "vazam"; achou que dá para reatribuir `end` depois | Variáveis **declaradas dentro** do lambda (`start`) e o **parâmetro** (`c`) só existem lá dentro, então podem ser redeclaradas depois. Variável **capturada** (`end`) precisa ser efetivamente final no **método inteiro**, inclusive depois do lambda. `chars` não é capturado, então pode ser reatribuído. |
| 40 | `07-streams/QCAP10_09` | A, D | **B, D** | Usou `get()` em `OptionalLong` | Streams primitivos devolvem `OptionalInt`/`OptionalLong`/`OptionalDouble`, que usam `getAsInt()`/`getAsLong()`/`getAsDouble()` e **não têm `get()`**. `ifPresent(System.out.println)` sem `::` não compila. |

**Revisar:**
- [Interfaces funcionais built-in](../../06-lambdas-functional-interfaces/docs/feynman/interfaces-funcionais-built-in/README.md): `compose` × `andThen`
- [Variáveis em lambdas](../../06-lambdas-functional-interfaces/docs/feynman/variaveis-em-lambdas/README.md) · [Lambda](../../06-lambdas-functional-interfaces/docs/feynman/lambda/README.md) · [Method references](../../06-lambdas-functional-interfaces/docs/feynman/method-references/README.md)
- [Streams primitivos](../../07-streams/docs/feynman/streams-primitivos/README.md) · [Optional](../../07-streams/docs/feynman/optional/README.md) · [Streams](../../07-streams/docs/feynman/streams/README.md)

**Para consolidar:** monte a tabela *stream primitivo → Optional → método get → `sum`/`average` (tipo de retorno)*. No `jshell`: `Function<Integer,Integer> f = a -> a + 4, g = a -> a * 3;` e preveja `f.compose(g).apply(1)` e `f.andThen(g).apply(1)`.

---

## T2 — Controle de fluxo (0/4) 🔴

| Q | Fonte | Marquei | Gabarito | Armadilha | Regra para fixar |
|--:|---|---|---|---|---|
| 01 | `02-making-decisions/QCAP03_07` | A, B, D | **B, D** | Não testou os limites da opção A | Teste sempre o **primeiro e o último índice**: `i = weather.length` → `weather[length]` → `ArrayIndexOutOfBoundsException`. `int i=0, int j=3` não compila (o tipo aparece uma vez só: `int i=0, j=3`). |
| 13 | `02-making-decisions/QCAP03_04` | A, C, D, E, F | **A, D, F** | Achou que `Map` e `String` são iteráveis | for-each aceita **array** ou **`Iterable`**. `Map` **não** é `Iterable` (use `entrySet()`/`keySet()`/`values()`); `String` também não (use `toCharArray()`). |
| 18 | `02-making-decisions/QCAP03_01` | E | **F** | Contou um erro só | Padrão no `case` exige **tipo + variável**: `case Integer a when a < 10`. As linhas 34 **e** 35 não têm tipo, então são 2 erros. `case null` e `default` são válidos. |
| 45 | `02-making-decisions/QCAP03_16` | E | **F** | Caiu na opção com o motivo errado | `final char a = 'A'` é **constante de tempo de compilação**, então serve como rótulo de `case`. O erro é de **sintaxe**: `case 'B': 'C':`. O certo é `case 'B', 'C':` ou `case 'B': case 'C':`. |

**Revisar:**
- [Laços while, for e for-each](../../02-making-decisions/docs/feynman/lacos-while-for-foreach/README.md)
- [Switch: statements e expressions](../../02-making-decisions/docs/feynman/switch-statements-expressions/README.md) · [if/else e pattern matching](../../02-making-decisions/docs/feynman/if-else-pattern-matching/README.md)

**Para consolidar:** escreva 6 `switch` com padrões (`case Integer i when …`, `case null, default`, rótulos com constante `final` e com variável não-`final`) e compile cada um. Anote a mensagem do `javac` dos que falharem.

---

## T7 — Empacotamento e implantação (0/4) 🔴

| Q | Fonte | Marquei | Gabarito | Armadilha | Regra para fixar |
|--:|---|---|---|---|---|
| 25 | `11-modules/QCAP12_19` | D | **E** | Não leu a 1ª palavra | Declaração de módulo usa **`module`**, não `class`. Se fosse `module`, valeriam A e D. **Leia a 1ª linha antes do resto.** |
| 28 | `11-modules/QCAP12_12` | E, F | **A, B, C, F** | Inventou `jdk.base` e esqueceu os `java.*` | Módulos padrão Java SE: **`java.*`** (`java.base`, `java.desktop`, `java.logging`, `java.sql` …). Módulos específicos do JDK: **`jdk.*`** (`jdk.compiler`, `jdk.jshell` …). `java.util` é **pacote**. |
| 43 | `11-modules/QCAP12_13` | B | **D** | Achou que `stream()` já devolve `Unicorn` | `ServiceLoader.stream()` devolve **`Stream<ServiceLoader.Provider<T>>`**, então precisa de `.map(Provider::get)`. Iterar o `ServiceLoader` direto (for-each) já devolve `T`. `getStream()` não existe. |
| 47 | `11-modules/QCAP12_20` | G | **A** | Não lembrou o formato do `--describe-module` | Todo módulo mostra **`requires java.base mandated`**, com o modificador **no final**. `java.lang` é pacote importado por padrão, não módulo. |

**Revisar:**
- [Módulos](../../11-modules/docs/feynman/modulos/README.md) · [Diretivas do module-info e reflexão](../../11-modules/docs/feynman/diretivas-module-info-reflexao/README.md)
- [Serviços, provedores e consumidores](../../11-modules/docs/feynman/servicos-provedores-consumidores/README.md) · [Tipos de módulos e migração](../../11-modules/docs/feynman/tipos-modulos-migracao/README.md)
- [JARs modulares e não modulares](../../12-packaging-deployment/docs/feynman/jars-modulares-nao-modulares/README.md) · [Imagens runtime com jlink](../../12-packaging-deployment/docs/feynman/imagens-runtime-jlink/README.md)

**Para consolidar:** rode `java --list-modules | head -40` e `java --describe-module java.sql` e copie a saída para o seu Feynman de módulos. Depois escreva de memória a cadeia de serviços (interface → provider com `provides … with` → consumer com `uses` + `ServiceLoader`).

---

## T8 — Concorrência (0/4) 🔴

| Q | Fonte | Marquei | Gabarito | Armadilha | Regra para fixar |
|--:|---|---|---|---|---|
| 03 | `13-concurrency/QCAP13_16` | D, E, F | **A, D, E** | Inventou `ofPlatformThread`; não sabia que `newCachedThreadPool` é de plataforma | **Todos** os `Executors.new*` usam threads de plataforma, **exceto** `newVirtualThreadPerTaskExecutor()`. Os builders são `Thread.ofPlatform()` e `Thread.ofVirtual()`. |
| 06 | `13-concurrency/QCAP13_20` | E | **F** | Não viu que `execute` devolve `void` | `execute(Runnable)` → **`void`**, então `r.add(service.execute(...))` não compila. `submit(Runnable)` → `Future<?>`, cujo `get()` devolve `null`. |
| 39 | `13-concurrency/QCAP13_17` | E | **F** | Esqueceu a reentrância | `lock()` espera indefinidamente; o método certo é `tryLock()` (sem `testLock`/`attemptLock`). *Fairness* é **`false` por padrão** (use `new ReentrantLock(true)`). É preciso **um `unlock()` para cada `lock()`/`tryLock()` bem-sucedido**, então um único `unlock()` pode não liberar. |
| 44 | `13-concurrency/QCAP13_19` | A | **E, G** (livro) | Assumiu ordem determinística | Tarefas submetidas a um executor terminam **em qualquer ordem**, então a saída não é previsível (E). ⚠️ **G (trava) só vale para executor de plataforma não fechado.** Virtual threads são **daemon**, e a JVM sai ao fim do `main`: testado no JDK 25, termina com `exit=0` e pode até não imprimir tudo. Na prova, procure `close()`/`shutdown()` e **o tipo de thread**. |

**Revisar:**
- [Threads de plataforma e virtuais](../../13-concurrency/docs/feynman/threads-plataforma-virtuais/README.md)
- [ExecutorService, Runnable e Callable](../../13-concurrency/docs/feynman/executor-service-runnable-callable/README.md): `execute` × `submit` × `invokeAll` × `invokeAny`
- [Thread safety, locks e atômicos](../../13-concurrency/docs/feynman/thread-safety-locks-atomicos/README.md)

**Para consolidar:** tabela de métodos do `ExecutorService` (parâmetro → retorno → bloqueia?). Escreva um teste com `ReentrantLock` que chama `lock()` duas vezes e `unlock()` uma vez, e mostre que outra thread não consegue o `tryLock()`. Rode também o Q44 trocando `newVirtualThreadPerTaskExecutor()` por `newSingleThreadExecutor()` para ver a diferença (sem `close()`, este trava).

---

## T9 — E/S (java.io e java.nio.file) (0/3) 🔴 (reincidente: 0/3 no simulado 01)

| Q | Fonte | Marquei | Gabarito | Armadilha | Regra para fixar |
|--:|---|---|---|---|---|
| 05 | `09-io-api/QCAP14_09` | C, F, H | **D, F, H** | Ignorou o retorno de `read(buffer)` | `read(char[])` devolve **quantos** caracteres leu. Na 2ª leitura só o `F` entra e o buffer fica `FBCDE`; `write(buffer)` grava os 5, e o arquivo vira `ABCDEFBCDE`. O certo é `write(buffer, 0, n)`. O `reader` fora do `try` causa vazamento de recurso (H). Sem `flush()`, o arquivo pode estar vazio (F). |
| 19 | `09-io-api/QCAP14_17` | A, E | **B, C, E** | Achou que existe "apagar árvore" | NIO.2 **percorre** árvores (`Files.walk`, `walkFileTree`, `find`) e **conhece links simbólicos** (`isSymbolicLink`, `NOFOLLOW_LINKS`), mas **não** apaga árvore: `Files.delete` só remove diretório vazio. `readAttributes` com *views* (`PosixFileAttributes` …) lê atributos dependentes do sistema e recebe `Path`, não `File`. |
| 27 | `09-io-api/QCAP14_08` | F | **B** | Achou que `readAllLines` devolve stream | `Files.readAllLines(path)` → **`List<String>`** (sem `flatMap`). `Files.lines(path)` → **`Stream<String>`**, preguiçoso e que deve ser fechado. |

**Revisar:**
- [I/O streams: leitura e escrita](../../09-io-api/docs/feynman/io-streams-leitura-escrita/README.md): o laço `while ((n = in.read(buf)) != -1) out.write(buf, 0, n);`
- [NIO.2](../../09-io-api/docs/feynman/io-api-nio2/README.md) · [Path, Files e atributos](../../09-io-api/docs/feynman/path-files-atributos/README.md)

**Para consolidar:** tabela `Files.*` com método → retorno → lança o quê → segue link? (`readAllLines`, `lines`, `readString`, `list`, `walk`, `find`, `delete`, `deleteIfExists`, `copy`, `move`, `readAttributes`). Rode o Q05 com um arquivo de 6 caracteres e veja o `ABCDEFBCDE`.

---

## T4 — Tratamento de exceções (1/4) 🟠

| Q | Fonte | Marquei | Gabarito | Armadilha | Regra para fixar |
|--:|---|---|---|---|---|
| 02 | `04-exceptions-localization/QCAP11_26` | C, F | **B, F** | Não viu o nome `c` repetido; descartou `Error` | No multi-catch: (1) os tipos **não podem ter relação de herança** entre si (D e E saem); (2) a variável **não pode colidir** com o parâmetro `c`; (3) checked que o `try` não lança não compila (A). `Error` **pode** ser capturado. |
| 16 | `04-exceptions-localization/QCAP11_07` | A | **E** | Calculou a saída sem varrer a compilação | 3 erros: (L12) recursos separados por **`;`** e **cada um com seu tipo**; (L15) `catch (Exception s)` colide com o parâmetro `s`; (L17) `FileNotFoundException` é checked e não foi declarada. |
| 33 | `04-exceptions-localization/QCAP11_13` | A, B, C, E, F | **A, B** | Achou que chaves são opcionais e que try-with-resources exige catch | `try` tradicional exige `catch` **ou** `finally`. **try-with-resources não exige nenhum dos dois.** As chaves `{}` são **sempre** obrigatórias. |

**Revisar:**
- [Multi-catch e finally](../../04-exceptions-localization/docs/feynman/multi-catch-finally/README.md) · [Recursos: try-catch](../../04-exceptions-localization/docs/feynman/recursos-try-catch/README.md) · [Exceptions](../../04-exceptions-localization/docs/feynman/exceptions/README.md)

**Para consolidar:** escreva a hierarquia `Throwable → Error / Exception → RuntimeException` com 4 filhas de cada e marque checked ou unchecked. Teste 3 multi-catch inválidos no `javac`.

---

## T5 — Arrays e coleções (3/5) 🟡

| Q | Fonte | Marquei | Gabarito | Armadilha | Regra para fixar |
|--:|---|---|---|---|---|
| 09 | `05-collections-generics/QCAP09_03` | A | **B** | Achou que `peek()` remove | `offerFirst`/`push` inserem no início, `offerLast` no fim. `pop()` = `removeFirst()`. **`peek()` só consulta.** `[ola, hello, hi]` → `pop` → `[hello, hi]` → imprime `hellohi`. |
| 31 | `05-collections-generics/QCAP09_07` | A, B, E | **B, F** | Achou que `Object` é retorno covariante e que `List<CharSequence>` sobrescreve | O parâmetro genérico precisa ser **idêntico** (`List<String>`). `List<CharSequence>` tem a mesma *erasure*, o que dá **conflito de nomes**, não sobrescrita. O retorno pode ser **subtipo** (`ArrayList<String>`), nunca supertipo (`Object`), e `List<CharSequence>` não é subtipo de `List<String>`. |

**Revisar:**
- [Queue e Deque](../../05-collections-generics/docs/feynman/queue-deque/README.md) · [Generics](../../05-collections-generics/docs/feynman/generics/README.md) · [Sobrescrita e métodos de Object](../../01-class-design/docs/feynman/sobrescrita-e-metodos-de-object/README.md)

**Para consolidar:** tabela do `Deque` (fila × pilha; lança exceção × devolve `null`/`false`): `add/offer`, `remove/poll`, `element/peek`, `push/pop`.

---

## T10 — Localização (1/2) 🟡

| Q | Fonte | Marquei | Gabarito | Armadilha | Regra para fixar |
|--:|---|---|---|---|---|
| 41 | `04-exceptions-localization/QCAP11_15` | A, C | **C, D** | Não conferiu maiúsculas e minúsculas | Formato: **idioma em minúsculas** (obrigatório, vem primeiro) + **PAÍS em maiúsculas** (opcional): `Locale.of("wp", "VW")`. `"xM"` e `("MQ","ks")` fogem do padrão. `Locale.create` não existe. `Locale.Builder` precisa de `.build()`. (O `Locale.of` normaliza as letras em runtime; a questão cobra o formato convencional.) |

**Revisar:** [Internacionalização e localização](../../04-exceptions-localization/docs/feynman/internacionalizacao-localizacao/README.md) · [Resource bundles](../../04-exceptions-localization/docs/feynman/resource-bundles/README.md)

---

## Plano de revisão espaçada

| Data | Bloco | Conteúdo |
|---|---|---|
| 28/11/2026 | 🔴 T3 | Ordem de inicialização, construtores e `super()`, tabela de acesso em interface, overload × override × hiding, classes locais e anônimas |
| 29/11/2026 | 🔴 T1 + T2 | Sessão de `jshell` (precedência, `%`, promoção, cast) + 6 `switch` com padrões + for-each × `Iterable` |
| 30/11/2026 (D+3) | 🔁 R1 | Refaça as **41 erradas sem olhar o log**. Marque ✔ na coluna R1 de cada acerto. |
| 01/12/2026 | 🔴 T6 + T5 | `compose` × `andThen`, efetivamente final, `Optional*` primitivos; tabela do `Deque`; sobrescrita com genéricos |
| 02/12/2026 | 🔴 T7 + T8 | `--list-modules` e `--describe-module`; `ServiceLoader.stream()`; `Executors` e tipos de thread; `execute` × `submit`; `ReentrantLock` |
| 03/12/2026 | 🔴 T9 + T4 + T10 | Laço de `read(buffer)`, tabela `Files.*`; regras do multi-catch e do `try`; formato de `Locale` |
| 04/12/2026 (D+7) | 🔁 R2 | 2ª rodada. Ficam no log só as que você errou de novo. Inclua as do simulado 01 que não têm R2 ✔. |
| 05/12/2026 | 📝 Simulado 03 | Cronometrado, com o **checklist de varredura** e a regra V/F por alternativa. Meta: **≥ 20/50 (40%)**. Depois, `simulado-03-error-log.md`. |

### Controle de revisão

| Q | Tópico | Padrão do erro | R1 (30/11) | R2 (04/12) |
|--:|---|---|:--:|:--:|
| 01 | T2 | parcial | | |
| 02 | T4 | parcial | | |
| 03 | T8 | API inventada | | |
| 04 | T1 | precedência | | |
| 05 | T9 | parcial | | |
| 06 | T8 | não compila não visto | | |
| 07 | T6 | parcial | | |
| 09 | T5 | regra de API | | |
| 13 | T2 | parcial (a mais) | | |
| 14 | T6 | regra de API | | |
| 15 | T6 | regra de lambda | | |
| 16 | T4 | não compila não visto | | |
| 17 | T6 | parcial (faltou) | | |
| 18 | T2 | linha errada | | |
| 19 | T9 | API inventada | | |
| 20 | T3 | não compila não visto | | |
| 21 | T1 | parcial | | |
| 23 | T1 | parcial (a mais) | | |
| 25 | T7 | não compila não visto | | |
| 27 | T9 | não compila não visto | | |
| 28 | T7 | API inventada | | |
| 29 | T3 | ordem de inicialização | | |
| 30 | T1 | parcial (a mais) | | |
| 31 | T5 | parcial | | |
| 32 | T3 | parcial (a mais) | | |
| 33 | T4 | parcial (a mais) | | |
| 34 | T3 | parcial (faltou) | | |
| 35 | T3 | não compila não visto | | |
| 36 | T3 | "não compila" falso | | |
| 37 | T3 | linha errada · 2 letras | | |
| 39 | T8 | API inventada | | |
| 40 | T6 | parcial | | |
| 41 | T10 | parcial | | |
| 42 | T1 | linha errada | | |
| 43 | T7 | não compila não visto | | |
| 44 | T8 | parcial | | |
| 45 | T2 | linha errada | | |
| 47 | T7 | API inventada | | |
| 48 | T3 | parcial (faltou) | | |
| 49 | T3 | parcial (faltou) | | |
| 50 | T3 | "não compila" falso | | |
