## BNF Grammar

- `'literal'` - literals
- `<rule>` - non-literals
- `?` - optional
- `*` - 0 or more
- `+` - 1 or more
- `|` - or
- `(...)` - group

### 1 Top

```bnf
<source-file>     ::= <mod-decl>? <top-decl>*

<mod-path>        ::= <identifier> ('::' <identifier>)*

<top-decl>        ::= <use-decl>
                    | <type-decl>
                    | <type-alias>
                    | <trait-decl>
                    | <impl-decl>
                    | <fn-decl>
                    | <const-decl>
                    | <static-decl>
                    | <effect-alias>
                    | <effect-decl>

<use-decl>        ::= 'use' <mod-path> <use-list>? ';'

<use-list>        ::= '::' '{' <use-item> (',' <use-item>)* ','? '}'

<use-item>        ::= <identifier> ('as' <identifier>)?
                    | <type-name> ('as' <type-name>)?
```

### 2 Types

```bnf
<type-decl>       ::= <attribute>* <ownership-attr>? 'pub'? 'type' <type-name> <generic-params>?
                      '=' <type-body>

<type-body>       ::= <record-body>
                    | <variant-body>

<record-body>     ::= '{' <record-field> (',' <record-field>)* ','? '}'

<record-field>    ::= 'pub'? <identifier> ':' <type>

<variant-body>    ::= '|'? <variant-case> ('|' <variant-case>)*

<variant-case>    ::= <type-name>
                    | <type-name> '(' <type> (',' <type>)* ')'
                    | <type-name> <record-body>

<type-alias>      ::= 'pub'? 'type' 'alias' <type-name> <generic-params>? '=' <type>

<generic-params>  ::= '<' <generic-param> (',' <generic-param>)* '>'

<generic-param>   ::= <type-name>
                    | <identifier>

<ownership-attr>  ::= '@copy' | '@move' | '@share'
```

### 3 Type Expressions

```bnf
<type>            ::= <function-type>
                    | <non-fn-type>

<function-type>   ::= '(' <type-list>? ')' '->' <effect-set>? <type>

<non-fn-type>     ::= <base-type>
                    | <tuple-type>
                    | <array-type>
                    | <reference-type>
                    | <generic-instance>

<base-type>       ::= <qualified-name>

<tuple-type>      ::= '(' ')'
                    | '(' <type> ',' ')'
                    | '(' <type> (',' <type>)+ ','? ')'

<array-type>      ::= '[' <type> ';' <int-literal> ']'

<reference-type>  ::= '&' <type> ('in' <identifier>)?
                    | '&' 'mut' <type> ('in' <identifier>)?

<generic-instance>::= <qualified-name> '<' <type-arg-list> '>'

<type-arg-list>   ::= <type> (',' <type>)*

<type-list>       ::= <type> (',' <type>)*

<qualified-name>  ::= <identifier> ('.' <identifier>)* ('.' <type-name>)?
                    | <type-name>
```

### 4 Effect

```bnf
<effect-set>      ::= '<' <effect-item> (',' <effect-item>)* '>'

<effect-item>     ::= <effect-name>
                    | <effect-name> '<' <type> '>'
                    | <qualified-name>
                    | <identifier>

<effect-alias>    ::= 'pub'? 'effect' 'alias' <identifier> '=' <effect-set>

<effect-decl>     ::= 'pub'? 'effect' <identifier> '{' <effect-op>* '}'

<effect-op>       ::= 'op' <identifier> '(' <param-list>? ')' '->' <type>
```

### 5 Functions

```bnf
<fn-decl>         ::= <attribute>* 'pub'? 'fn' <identifier> <generic-params>?
                      '(' <param-list>? ')'
                      ('->' <effect-set>? <type>)?
                      <where-clause>?
                      <block>

<param-list>      ::= <param> (',' <param>)*

<param>           ::= <pattern> ':' <type>
                    | 'self' ':' <self-type>
                    | 'self'
                    | '&' 'self'
                    | '&' 'mut' 'self'

<self-type>       ::= 'Self' | '&' 'Self' | '&' 'mut' 'Self'

<where-clause>    ::= 'where' <where-bound> (',' <where-bound>)*

<where-bound>     ::= <type> ':' <trait-bound>

<trait-bound>     ::= <qualified-name> ('+' <qualified-name>)*

<const-decl>      ::= 'pub'? 'const' ('fn')? <identifier>
                      <generic-params>? ('(' <param-list>? ')')?
                      ':' <type>
                      ('->' <effect-set>? <type>)?
                      '=' <expr> ';'

<static-decl>     ::= 'pub'? 'static' 'mut'? <identifier>
                      ':' <type> '=' <expr> ';'
```

### 6 Trait & Impl

```bnf
<trait-decl>      ::= 'pub'? 'trait' <type-name> <generic-params>?
                      <where-clause>?
                      '{' <trait-item>* '}'

<trait-item>      ::= <fn-decl>
                    | <fn-signature>

<fn-signature>    ::= 'fn' <identifier> <generic-params>?
                      '(' <param-list>? ')'
                      ('->' <effect-set>? <type>)?
                      <where-clause>?

<impl-decl>       ::= 'impl' <generic-params>? <qualified-name> ('for' <type>)?
                      <where-clause>?
                      '{' <fn-decl>* '}'
```

### 7 Statement & Block

```bnf
<block>           ::= '{' <stmt>* <expr>? '}'

<stmt>            ::= <let-stmt> ';'
                    | <expr> ';'
                    | <expr-with-block>
                    | ';'

<let-stmt>        ::= 'let' 'mut'? <pattern> (':' <type>)? '=' <expr>

<expr-with-block> ::= <if-expr>
                    | <match-expr>
                    | <for-expr>
                    | <while-expr>
                    | <loop-expr>
                    | <region-expr>
                    | <handle-expr>
                    | <block>
```

p.s. `<expr-with-block>` doesn't need `;`, because it ends with `}` already.

### 8 Expressions

```bnf
<expr>            ::= <assign-expr>

<assign-expr>     ::= <or-expr> (<assign-op> <or-expr>)?

<assign-op>       ::= '=' | '+=' | '-=' | '*=' | '/=' | '%='

<or-expr>         ::= <and-expr> ('||' <and-expr>)*

<and-expr>        ::= <bitor-expr> ('&&' <bitor-expr>)*

<bitor-expr>      ::= <bitxor-expr> ('|' <bitxor-expr>)*
<bitxor-expr>     ::= <bitand-expr> ('^' <bitand-expr>)*
<bitand-expr>     ::= <compare-expr> ('&' <compare-expr>)*

<compare-expr>    ::= <range-expr> (<compare-op> <range-expr>)?

<compare-op>      ::= '==' | '!=' | '<' | '>' | '<=' | '>='

<range-expr>      ::= <shift-expr> (('..' | '..=') <shift-expr>?)?
                    | ('..' | '..=') <shift-expr>?

<shift-expr>      ::= <add-expr> (('<<' | '>>') <add-expr>)*
<add-expr>        ::= <mul-expr> (('+' | '-') <mul-expr>)*
<mul-expr>        ::= <unary-expr> (('*' | '/' | '%') <unary-expr>)*

<unary-expr>      ::= ('!' | '-' | '&' | '&' 'mut' | '*') <unary-expr>
                    | <postfix-expr>

<postfix-expr>    ::= <primary-expr> <postfix-op>*

<postfix-op>      ::= '.' <identifier>                      /* field / method */
                    | '.' <int-literal>                     /* tuple index */
                    | '(' <arg-list>? ')'                   /* function call */
                    | '[' <expr> ']'                        /* index */
                    | '?'                                   /* error propagation */

<arg-list>        ::= <expr> (',' <expr>)*

<primary-expr>    ::= <literal>
                    | <qualified-name>
                    | <tuple-expr>
                    | <array-expr>
                    | <record-expr>
                    | <variant-expr>
                    | <closure-expr>
                    | <if-expr>
                    | <match-expr>
                    | <block>
                    | <return-expr>
                    | <break-expr>
                    | <continue-expr>
                    | <throw-expr>
                    | <resume-expr>
                    | <region-expr>
                    | <handle-expr>
                    | <for-expr>
                    | <while-expr>
                    | <loop-expr>
                    | '(' <expr> ')'

<tuple-expr>      ::= '(' ')'
                    | '(' <expr> ',' ')'
                    | '(' <expr> (',' <expr>)+ ','? ')'

<array-expr>      ::= '[' <expr-list>? ']'
                    | '[' <expr> ';' <expr> ']'

<expr-list>       ::= <expr> (',' <expr>)*

<record-expr>     ::= <qualified-name> '{' <field-init> (',' <field-init>)* ','? '}'

<field-init>      ::= <identifier> ':' <expr>
                    | <identifier>

<variant-expr>    ::= <qualified-name> ('(' <expr-list>? ')')?

<closure-expr>    ::= 'move'? <closure-head>
                      ('->' <effect-set>? <type>)?
                      <closure-body>

<closure-head>    ::= '||'
                    | '|' <closure-params>? '|'

<closure-params>  ::= <closure-param> (',' <closure-param>)*

<closure-param>   ::= <pattern> (':' <type>)?

<closure-body>    ::= <expr>
                    | <block>
```

### 9 Control Flow

```bnf
<if-expr>         ::= 'if' <expr> <block> ('else' (<if-expr> | <block>))?

<match-expr>      ::= 'match' <expr> '{' (<match-arm> ','?)* '}'

<match-arm>       ::= <pattern> ('if' <expr>)? '=>' <match-body>

<match-body>      ::= <expr>
                    | <block>

<for-expr>        ::= 'for' <pattern> 'in' <expr> <block>

<while-expr>      ::= 'while' <expr> <block>

<loop-expr>       ::= 'loop' <block>

<return-expr>     ::= 'return' <expr>?

<break-expr>      ::= 'break' <expr>?

<continue-expr>   ::= 'continue'

<throw-expr>      ::= 'throw' <expr>
```

### 10 Region & Handle

```bnf
<region-expr>     ::= 'region' <identifier>? <block>

<handle-expr>     ::= 'handle' <expr> '{' <handle-arm> (',' <handle-arm>)* ','? '}'

<handle-arm>      ::= 'return' <pattern> '=>' <match-body>
                    | 'exn' <pattern> '=>' <match-body>
                    | <qualified-name> <pattern>? '=>' <match-body>

<resume-expr>     ::= 'resume' '(' <expr>? ')'
```

#### Semantic constraints (not enforced by grammar)

- `<break-expr>` and `<continue-expr>` are only valid inside the body of a `<for-expr>`, `<while-expr>`, or `<loop-expr>`. Using them elsewhere — including a handler arm body — is a type error.
- A non-return `<handle-arm>` body (effect arm) must terminate with `<resume-expr>`, `<return-expr>`, or `<throw-expr>` on every control-flow path. Falling through leaks the captured continuation.
- `<resume-expr>` is only valid inside a non-return handler arm body.
- `<throw-expr>` requires the enclosing function to declare an `exn<T>` effect whose `T` matches the thrown value's type.

### 11 Pattern

```bnf
<pattern>         ::= <pattern-alt>

<pattern-alt>     ::= <pattern-primary> ('|' <pattern-primary>)*

<pattern-primary> ::= '_'
                    | <literal-pattern>
                    | <range-pattern>
                    | <identifier>
                    | <wildcard-pattern>
                    | <tuple-pattern>
                    | <array-pattern>
                    | <record-pattern>
                    | <variant-pattern>
                    | '&' <pattern>
                    | '(' <pattern> ')'

<literal-pattern> ::= <literal>

<range-pattern>   ::= <literal> '..' <literal>
                    | <literal> '..=' <literal>
                    | <literal> '..'
                    | '..=' <literal>

<wildcard-pattern>::= '_'

<rest-pattern>    ::= '..'

<tuple-pattern>   ::= '(' <tuple-elem>* ','? ')'

<tuple-elem>      ::= <pattern>
                    | <rest-pattern>

<array-pattern>   ::= '[' <array-elem>* ','? ']'

<array-elem>      ::= <pattern>
                    | <rest-pattern>

<record-pattern>  ::= <qualified-name> '{' <record-elem>* ','? '}'

<record-elem>     ::= <field-pattern>
                    | <rest-pattern>

<field-pattern>   ::= <identifier> ':' <pattern>
                    | <identifier>

<variant-pattern> ::= <qualified-name> ('(' <pattern> (',' <pattern>)* ')')?
                    | <qualified-name> <record-body>
```

### 12 Literals

```bnf
<literal>         ::= <int-literal>
                    | <float-literal>
                    | <bool-literal>
                    | <char-literal>
                    | <string-literal>
                    | <unit-literal>

<int-literal>     ::= <dec-int> | <hex-int> | <bin-int>

<dec-int>         ::= <digit> ('_'? <digit>)*

<hex-int>         ::= '0' ('x' | 'X') <hex-digit> ('_'? <hex-digit>)*

<bin-int>         ::= '0' ('b' | 'B') <bin-digit> ('_'? <bin-digit>)*

<bin-digit>       ::= '0' | '1'

<float-literal>   ::= <digit>+ '.' <digit>+ <exponent>?
                    | <digit>+ <exponent>

<exponent>        ::= ('e' | 'E') ('+' | '-')? <digit>+

<bool-literal>    ::= 'true' | 'false'

<char-literal>    ::= "'" <char-content> "'"

<string-literal>  ::= '"' <string-content>* '"'

<unit-literal>    ::= '(' ')'

<digit>           ::= '0' | '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9'

<char-content>    ::= <printable-char-except-quote-backslash>
                    | <escape-sequence>

<string-content>  ::= <printable-char-except-quote-backslash>
                    | <escape-sequence>
                    | <interpolation>

<interpolation>   ::= '{' <identifier> ('.' <identifier>)* '}'

<escape-sequence> ::= '\\' ('n' | 't' | 'r' | '\\' | '"' | "'" | '0'
                            | 'u' '{' <hex-digit>+ '}')

<hex-digit>       ::= <digit> | 'a'..'f' | 'A'..'F'
```

### 13 Attributes

```bnf
<attribute>       ::= '@' <identifier> ('(' <attr-args>? ')')?

<attr-args>       ::= <attr-arg> (',' <attr-arg>)*

<attr-arg>        ::= <identifier>
                    | <literal>
                    | <identifier> '=' <literal>
```

Built-in attributes:

```
@derive(Eq, Ord, Show, Clone)   -- auto-implement traits
@cart                           -- persistent-main frame loop (main only); see 04-Effect-System
```