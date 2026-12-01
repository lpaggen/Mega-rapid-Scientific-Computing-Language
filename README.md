<p align="center">
  <img src="logo.png" alt="MrSCL logo" width="600">
</p>

<h1 align="center">MrSCL</h1>

<p align="center">
  <strong>A scientific-computing language that makes matrix shapes part of the type system.</strong>
</p>

> [!IMPORTANT]
> MrSCL is an experimental work in progress. The tokenizer, parser, symbolic shape constraints, and parts of semantic analysis are implemented; the runtime and command-line experience are still under development.

## Why MrSCL?

Matrix code often fails far away from the line that introduced a bad dimension. MrSCL lets a program describe matrix shapes with constants, symbols, and arithmetic expressions, then uses an SMT solver to check that the resulting constraints agree.

```marcel
int batch;
int features;
int classes;

mat<float, batch@features> samples;
mat<float, features@classes> weights;

# Multiplication requires the inner dimensions to match.
# The result is inferred to have shape batch@classes.
mat<float, batch@classes> logits = samples * weights;
```

A shape is written as `rows@columns`. In `mat<float, batch@features>`, for example, `batch` is the number of rows and `features` is the number of columns.

If the constraints contradict one another, semantic analysis rejects the program:

```marcel
int batch;
int features;
int classes;

claim features = 64;

mat<float, batch@features> samples;
mat<float, 128@classes> weights;

# Rejected: multiplication would require features = 128,
# but the program already claims features = 64.
mat<float, batch@classes> logits = samples * weights;
```

## More examples

### Infer shapes from matrix literals

The analyzer derives a literal's shape and checks it against its annotation:

```marcel
mat<int, 2@3> transform = [
    [1, 0, 2],
    [0, 1, 3]
];
```

Ragged rows or an annotation such as `mat<int, 3@2>` are rejected.

### Track shapes through linear algebra

Built-in linear-algebra operations participate in shape checking:

```marcel
int n;
int m;

mat<float, n@m> observations;
mat<float, m@n> transposed = linalg::transpose(observations);

mat<float, n@n> system;
mat<float, n@n> system_inverse = linalg::inverse(system);
```

`transpose` swaps the two dimensions. `inverse` requires the input to be provably square.

### Express relationships between dimensions

Shape symbols are not limited to simple names. Annotations and `claim` statements can contain integer arithmetic:

```marcel
int batch;
int channels;
int width;

claim width = 2 * channels + 1;

mat<float, batch@width> padded;
mat<float, batch@(2 * channels + 1)> equivalent;
```

Claims can also use `<`, `<=`, `>`, and `>=` to add inequalities to the constraint set.

## What is implemented?

| Area | Current support |
| --- | --- |
| Front end | Tokenization, parsing, AST construction, and scoped symbol tables |
| Shape types | Known, symbolic, and arithmetic matrix dimensions using `rows@columns` |
| Shape checking | Matrix literals, multiplication, addition, subtraction, declarations, transpose, and inverse |
| Constraints | Equality and inequality claims solved with Z3 |
| Language syntax | Variables, functions, conditionals, loops, lists, matrices, graphs, and module imports are recognized by the parser |
| Runtime | Incomplete; the current entry point performs front-end and semantic-analysis passes |

## Getting started

### Requirements

- JDK 21
- Maven

The project uses Java 21 preview features and the Microsoft Z3 Java bindings. Maven resolves Z3 from the dependency declared in `pom.xml`.

### Build and run the analyzer

```bash
git clone https://github.com/lpaggen/Mega-rapid-Scientific-Computing-Language.git
cd Mega-rapid-Scientific-Computing-Language

mvn package dependency:copy-dependencies
java --enable-preview -cp "target/classes:target/dependency/*" Main
```

The current entry point reads [`src/example.marcel`](src/example.marcel). Edit that file to experiment with a program, then run the commands above again. At this stage the program is tokenized, parsed, and semantically analyzed; it is not fully executed.

> On Windows, replace `:` in the classpath with `;`.

## Project layout

```text
src/main/java/Lexer/       Tokenizer and token definitions
src/main/java/Parser/      Recursive-descent parser
src/main/java/AST/         Syntax tree, types, and intrinsic operations
src/main/java/Semantic/    Symbols, type checking, and Z3 constraints
src/main/java/Runtime/     In-progress runtime values
src/example.marcel         Program consumed by the current entry point
```

## Direction

The immediate goal is to turn the current semantic-analysis prototype into a usable scientific-computing interpreter while keeping shape errors early and understandable. Important next steps include a real CLI, broader runtime evaluation, stronger diagnostics, and automated tests.

## License

MrSCL is distributed under the [GNU Affero General Public License v3](LICENSE).
