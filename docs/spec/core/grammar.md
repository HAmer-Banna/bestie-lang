# Bestie Core — Grammar

This page holds the complete syntax of Bestie in one place. It says which texts are Bestie programs. What a construct **means** is in the page named beside it.

* The other core pages explain the rules and give the reasons. If this page and one of them disagree, one of the two has a mistake, and it must be fixed.
* Some spots are not settled by the other pages. The grammar has to choose a reading there, and marks it with **(O1)**, **(O2)**, and so on. They are listed in §12 and are open for a decision. Until then the reading here is provisional.

---

## 1. Notation

| Written | Means |
| ------- | ----- |
| `Name = …` | A rule |
| `'fun'` | This exact text |
| `IDENT` | A token of §2 |
| `a b` | `a`, then `b` |
| `a \| b` | One of the two |
| `[ a ]` | `a` or nothing |
| `{ a }` | `a` any number of times, also none |
| `( a )` | A group |
| `List(a)` | `[ a { ',' a } [ ',' ] ]`: items separated by commas. A comma after the last one is allowed **(O13)** |
| `List1(a)` | The same, with at least one item |
| `Names(a)` | `a { ',' a }`: at least one item, and no comma after the last one |

---

## 2. Tokens

The rules for source files, comments, and names are in `lang.md` §3.1. The compiler always takes the **longest** token that fits, so `a..=b` contains `..=` and not `..` and `=`. The exceptions are in §10.

```
IDENT       = ( letter | '_' ) { letter | digit | '_' }       a Unicode letter; not a reserved word; not '_' alone

INT         = DEC | '0x' HEX { HEX | '_' } | '0b' BIN { BIN | '_' } | '0o' OCT { OCT | '_' }
DEC         = digit { digit | '_' }
FLOAT       = DEC '.' DEC [ EXP ] | DEC EXP
EXP         = ( 'e' | 'E' ) [ '+' | '-' ] DEC

CHAR        = "'" ( one Unicode scalar | ESCAPE ) "'"
STRING      = '"' { character | ESCAPE | '${' Expr '}' } '"'  on one line
RAW_STRING  = '"""' any text without '"""' '"""'
ESCAPE      = '\n' | '\r' | '\t' | '\0' | '\\' | '\"' | '\'' | '\$' | '\u{' 1 to 6 HEX '}'
```

* `0X` is the same as `0x`.
* A `FLOAT` has a digit on both sides of the point. So `0..10` is a range, and `5.abs()` is a call.
* `\$` is for `STRING` only. An `Expr` inside `${ }` may contain strings of its own, but no line end **(O20)**.

**Reserved words** (`lang.md` §3.1.4) are never an `IDENT`:

```
and as break case catch class const continue defer deinit else enum errdefer ext
false for fun if impl import in init is move not or own package permits private
protected public protocol ref return sealed super switch this threadlocal true try
val var when while _
```

**Contextual words** are an `IDENT` everywhere except in the one position where a rule below names them:

```
absent abstract annotation asm at bitfield data errors export fn foreign get immutable
internal open override processor set stored type union value virtual
```

`absent` is an ordinary `IDENT` for the grammar. Inside `asm( )`, `out`, `inout`, `clobber`, and `options` are also contextual. `annotation` is missing in the table of `lang.md` §3.1.4 **(O18)**.

**Operators and punctuation:**

```
+  -  *  /  %     +% -% *%     +| -| *|     +! -! *!
&  |  ^  ~  << >>
== != <  <= >  >=
=  += -= *= /= %= &= |= ^= <<= >>=
.  ?. ?: :: .. ..= .[ ...
-> => ?  !  @  ,  ;  :
(  )  [  ]  {  }
```

---

## 3. Line Ends

A statement, a declaration, or a member ends at a line end or at `;` (`lang.md` §3.1.5). The grammar writes this as `END`:

```
END = one or more line ends or ';'
```

No `END` is needed before a `}` or at the end of the file.

**A line end is not an `END`, and is skipped, when:**

1. It is inside `( )` or `[ ]`, or inside the `{ }` of a collection literal. A block inside them, such as the body of a lambda, starts again with ordinary line ends **(O12)**.
2. The line ends with `(`, `[`, `{`, a comma, or a binary operator.
3. The line ends with `=`, `=>`, `->`, `:`, or the closing `|` of `catch |e|` **(O12)**.
4. The next line starts with `.`, `?.`, `?:`, `catch`, `else`, `and`, or `or`.
5. The line contains only annotations, and the declaration follows.

Two consequences:

* The `{` that opens a body is on the same line as the end of what comes before it.
* The value of a `return`, and the label of a `break` or `continue`, start on the same line.

---

## 4. A File

```
File        = [ 'package' Path END ] { Import END } { TopLevel END }      (O19)

Import      = 'import' Path [ 'as' IDENT ]
Path        = IDENT { '.' IDENT }

TopLevel    = { Annotation } [ Visibility ] Declaration
            | WhenTop
            | ModuleAsm

WhenTop     = 'when' '(' Expr ')' TopBody [ 'else' ( WhenTop | TopBody ) ]
TopBody     = '{' { TopLevel END } '}'
ModuleAsm   = 'asm' '(' ( STRING | RAW_STRING ) ')'

Visibility  = 'public' | 'internal' | 'protected' | 'private'

Declaration = Function | Class | Protocol | Sealed | Enum | ErrorSet | Newtype
            | Union | Bitfield | AnnotationType | ModuleValue | Foreign | Export
```

**Read more:** `modules-and-packaging.md` §5 and §8, `oop.md` §7, `lang.md` §25, `freestanding.md` §4.3.

---

## 5. Declarations

### 5.1 Annotations

```
Annotation     = '@' IDENT [ '(' List( AnnotationArg ) ')' ]              (O17)
AnnotationArg  = [ IDENT '=' ] Expr                                       (O16)

AnnotationType = 'annotation' IDENT [ '(' List( Param ) ')' ]             (O21)
```

**Read more:** `annotations.md`, `metaprogramming.md` §2.3.

### 5.2 Functions

```
Function    = { FunctionWord } 'fun' [ TypeParams ] [ Receiver '.' ] IDENT
              '(' List( Param ) ')' [ ':' Type ] [ Body ]
FunctionWord = 'virtual' | 'abstract' | 'override' | 'processor'
Receiver    = NamedType
Body        = Block | '=' Expr

Param       = { Annotation } [ 'val' | 'var' ] [ 'own' ] IDENT ':' Type [ RangeLimit ] [ '=' Expr ]
            | [ 'val' | 'var' ] IDENT ':' Type '...'
            | 'own' 'this'

RangeLimit  = 'in' Additive ( '..' | '..=' ) Additive
```

* The type parameters stand **before** the name of a function and **after** the name of a type.
* The last name before `(` is the name of the function. Everything before it is the `Receiver` of an extension function: `fun List<T>.linked.head()`.
* A function without a `Body` is a method of a protocol or an `abstract` method.
* `own this` is the first parameter of a method. A parameter with `...` is the last one.

**Read more:** `fp.md` §2, §9, §11, `memory.md` §6, `oop.md` §9.1.1, `lang.md` §6.2.

### 5.3 Type parameters

```
TypeParams  = '<' Names( TypeParam ) '>'
TypeParam   = [ 'stored' ] IDENT { Constraint } [ '=' Type ]
            | 'const' IDENT ':' Type [ RangeLimit ]
Constraint  = ( 'ext' | 'impl' ) Names( Type )                            (O1)
```

**Read more:** `lang.md` §7.

### 5.4 Classes and protocols

```
Class       = { ClassWord } 'class' IDENT [ TypeParams ]
              [ 'ext' Type ] [ 'impl' Names( Type ) ] [ ClassBody ]
ClassWord   = 'data' | 'value' | 'open' | 'abstract' | 'immutable'

ClassBody   = '{' { Member MEMBER_END } '}'
MEMBER_END  = END | ','                                                   (O14)

Member      = { Annotation } [ Visibility ]
              ( Field | Property | Constant | Init | Deinit | Function | Class )
            | WhenMember
WhenMember  = 'when' '(' Expr ')' ClassBody [ 'else' ( WhenMember | ClassBody ) ]

Field       = FieldWords IDENT ':' Type [ RangeLimit ] [ '=' Expr ]
              [ '=>' '{' SetWord 'set' '}' ]
FieldWords  = [ 'val' | 'var' ] [ 'own' | 'ref' ]
            | ( 'own' | 'ref' ) ( 'val' | 'var' )                         (O15)
SetWord     = 'private' | 'protected'

Property    = ( 'val' | 'var' ) IDENT ':' Type '=>' '{' { Accessor END } '}'
Accessor    = 'get' Block
            | [ SetWord ] 'set' '(' IDENT ')' Block

Init        = 'init' [ IDENT ] [ TypeParams ] '(' List( Param ) ')'
              [ ':' '!' [ ErrorType ] ] [ Block ]
Deinit      = 'deinit' '(' ')' Block

Protocol    = [ 'sealed' ] 'protocol' IDENT [ TypeParams ]
              [ 'ext' Names( Type ) ] [ 'permits' Names( Path ) ] [ ProtocolBody ]
ProtocolBody = '{' { { Annotation } ( Function | Init | Constant ) END } '}'

Sealed      = 'sealed' Path 'permits' Names( Path )                       (O22)
```

* An `Init` without a `Block` is one that a protocol requires, or the `private init` of a type that only foreign code creates.
* Which words fit together, and which members a kind of class may have, is in `oop.md` §3. The grammar does not repeat it.

**Read more:** `oop.md` §3–§4, §10–§12, `immutability.md` §2, `memory.md` §10.

### 5.5 Enums, error sets, and newtypes

```
Enum        = 'enum' IDENT [ TypeParams ] [ 'as' Type ] [ 'impl' Names( Type ) ]
              '{' { ( Variant | EnumMember ) MEMBER_END } '}'
Variant     = IDENT [ '(' List1( Type ) ')' ] [ '=' Expr ]
EnumMember  = { Annotation } [ Visibility ] ( Constant | Function )

ErrorSet    = 'errors' IDENT ( '{' List1( IDENT ) '}' | '=' Path { '|' Path } )

Newtype     = 'type' IDENT [ TypeParams ] 'as' Type [ RangeLimit ]        (O21)
```

**Read more:** `oop.md` §3.3, `exceptions.md` §2.1 and §3.1, `lang.md` §6.1.

### 5.6 Values

```
Constant    = 'const' IDENT [ ':' Type ] '=' Expr
ModuleValue = Constant
            | 'val' [ 'own' ] IDENT [ ':' Type ] '=' Expr
            | 'threadlocal' 'var' IDENT ':' Type '=' Expr
```

**Read more:** `lang.md` §4, `concurrency.md` §7.

### 5.7 Low-level declarations

```
Union       = 'union' IDENT [ TypeParams ] '{' { IDENT ':' Type MEMBER_END } '}'
Bitfield    = 'bitfield' IDENT 'as' Type '{' { BitField END } '}'
BitField    = IDENT ':' Type [ RangeLimit ] 'at' INT [ '..=' INT ]

Foreign     = 'foreign' [ Abi ] ( 'fun' IDENT '(' ForeignParams ')' [ ':' Type ]
                                | ( 'val' | 'var' ) IDENT ':' Type
                                | 'class' IDENT )
ForeignParams = List( Param ) | Names( Param ) ',' '...'

Export      = 'export' Abi ( Function | 'val' IDENT [ ':' Type ] '=' Expr )     (O19)

Abi         = '(' AbiName [ ',' STRING ] ')'
AbiName     = IDENT { ( '.' | '-' ) IDENT }
```

**Read more:** `freestanding.md` §5–§7, `api/foreign.md` §4.

---

## 6. Types

```
Type        = [ 'own' ] PlainType { '?' } [ '!' [ ErrorType ] ]
ErrorType   = NamedType | '(' Path { '|' Path } ')'

PlainType   = NamedType | ArrayType | TupleType | FnType

NamedType   = IDENT [ TypeArgs ] { '.' IDENT [ TypeArgs ] }
TypeArgs    = '<' Names( TypeArg ) '>'
TypeArg     = [ 'const' | 'var' ] Type
            | Additive

ArrayType   = ( 'array' | 'simd' ) TypeArgs '[' [ Expr ] ']' { '[' [ Expr ] ']' }

TupleType   = '(' Type ',' List1( Type ) ')'

FnType      = [ 'foreign' [ Abi ] ] 'fn' [ '[' ']' ] '(' List( FnParam ) ')' '->' Type      (O2)
FnParam     = { Annotation } [ IDENT ':' ] Type
```

* `?` comes before `!`. `T ? ! E` is a type, and `T ! E ?` is not.
* A `!` without an `ErrorType` stands at the end of a function's type: `fun run(): void ! {`.
* `const` and `var` in a `TypeArg` are for `ptr<const T>`, `slice<var T>`, and types built on them.
* `Additive` in a `TypeArg` is the value of a `const` parameter: `Vec<float32, 3>`, `Vec<T, N * 2>`. Whether a single name is a type or a value is decided when names are looked up.
* A variation is part of a `NamedType`: `List<int>.linked`.

**Read more:** `types.md`, `absence.md` §2, `exceptions.md` §2.2, `fp.md` §6.

---

## 7. Statements

```
Block       = '{' { Statement END } '}'

Statement   = Block
            | { Annotation } Binding
            | Constant
            | { Annotation } Function
            | If | Switch | When | Loop
            | Defer
            | SimpleStatement

SimpleStatement = { Annotation } Assignment
                | Expr
                | Jump
Assignment  = Postfix AssignOp Expr
AssignOp    = '=' | '+=' | '-=' | '*=' | '/=' | '%='
            | '&=' | '|=' | '^=' | '<<=' | '>>='
Jump        = 'return' [ Expr ]
            | 'break' [ IDENT ]
            | 'continue' [ IDENT ]

Binding     = ( 'val' | 'var' ) [ 'own' ] IDENT [ ':' Type ] [ '=' Expr ]
            | ( 'val' | 'var' ) TupleTarget '=' Expr
TupleTarget = '(' TargetItem ',' List1( TargetItem ) ')'
TargetItem  = [ 'own' ] IDENT | '_' | TupleTarget                               (O24)

If          = 'if' '(' Condition ')' Block [ 'else' ( If | Block ) ]             (O23)
Condition   = Expr
            | ( 'val' | 'var' ) [ 'own' ] IDENT '=' Expr

Switch      = 'switch' '(' Expr ')' '{' { Case END } '}'
Case        = 'case' Pattern { ',' Pattern } [ 'if' Expr ] '=>' Arm
Arm         = Block | If | Switch | SimpleStatement                             (O5, O6)

When        = 'when' '(' Expr ')' Block [ 'else' ( When | Block ) ]

Loop        = [ IDENT ':' ] ( While | CountingFor | ForIn )
While       = 'while' '(' Condition ')' Block
CountingFor = 'for' '(' IDENT [ ':' Type ] '=' Expr ';' Expr ';' SimpleStatement ')' Block
ForIn       = [ 'try' ] 'for' '(' [ 'const' ] ( IDENT | TupleTarget ) 'in' Expr ')' Block

Defer       = ( 'defer' | 'errdefer' ) ( Block | SimpleStatement )
```

* A `Binding` has a type, a value, or both.
* An `Expr` that is a statement of its own should do something, such as a call. The grammar does not check it.

**Read more:** `lang.md` §4, §12–§13, §23–§25, `absence.md` §3, `metaprogramming.md` §2.2.

---

## 8. Patterns

```
Pattern     = '_'
            | PatternValue [ ( '..' | '..=' ) PatternValue ]
            | ( 'val' | 'var' ) [ 'own' ] IDENT
            | '(' Pattern ',' List1( Pattern ) ')'
            | NamedType [ '(' List1( FieldPattern ) ')' ]
            | NamedType 'as' IDENT
FieldPattern = [ IDENT ':' ] Pattern

PatternValue = [ '-' ] ( INT | FLOAT ) | CHAR | STRING | RAW_STRING | 'true' | 'false' | Path
```

* A single name is a `const`, a type, or an enum variant. Which one is decided when names are looked up. A name in a pattern never creates a variable; only `val` and `var` do.
* After `is`, only `NamedType` and what may follow it are allowed.

**Read more:** `lang.md` §24, `oop.md` §5.5.

---

## 9. Expressions

Each rule binds tighter than the one above it. This is the table of `lang.md` §15.2, written as rules.

```
Expr        = OrElse

OrElse      = Or { '?:' Fallback }                                        (O8)
            | Or { 'catch' [ '|' IDENT '|' ] Fallback }
Fallback    = Or | Jump | Block                                           (O3, O4, O5)

Or          = And { 'or' And }
And         = Not { 'and' Not }
Not         = 'not' Not | Equality
Equality    = Compare [ ( '==' | '!=' ) Compare ]
Compare     = Range [ ( '<' | '<=' | '>' | '>=' ) Range | 'is' Pattern ]
Range       = BitOr [ ( '..' | '..=' ) BitOr ]
BitOr       = BitXor { '|' BitXor }
BitXor      = BitAnd { '^' BitAnd }
BitAnd      = Shift { '&' Shift }
Shift       = Additive { ( '<<' | '>>' ) Additive }
Additive    = Product { ( '+' | '-' | '+%' | '-%' | '+|' | '-|' | '+!' | '-!' ) Product }
Product     = Prefix { ( '*' | '/' | '%' | '*%' | '*|' | '*!' ) Prefix }

Prefix      = ( '-' | '~' | 'try' | 'move' ) Prefix                       (O7)
            | Annotation Prefix
            | Cast
Cast        = Postfix { 'as' PlainType { '?' } }

Postfix     = Primary { PostfixPart }
PostfixPart = '.' ( IDENT | 'val' | 'init' )                              (O18)
            | '.' INT
            | '.[' Expr ']'
            | '?.' ( IDENT | 'val' )
            | '::' IDENT
            | '[' Index ']'
            | '(' List( Argument ) ')'
            | TypeArgs                                                    (O10)

Index       = Expr | [ BitOr ] ( '..' | '..=' ) [ BitOr ]
Argument    = [ IDENT ':' ] ( Expr | Type )
```

* `==`, `<`, `is`, and `..` cannot be repeated without parentheses: `a < b < c` is an error.
* `'.' INT` is a field of a tuple: `pair.0`.
* `'.[' Expr ']'` reads the field that a constant describes (`metaprogramming.md` §2.2).
* A range with an open end is an `Index` only: `xs[..n]`, `xs[2..]`, `xs[..]`.
* An `Argument` is a `Type` only for the functions that ask about a type, such as `sizeOf(ptr<T>)` (`lang.md` §15.5).
* A `-` directly before a number, where a value may begin, belongs to the number. So `-5.abs()` is `(-5).abs()` (`lang.md` §8.3).

### 9.1 Primary expressions

```
Primary     = INT | FLOAT | CHAR | STRING | RAW_STRING | 'true' | 'false'
            | IDENT | 'this' | 'super'
            | '(' Expr ')'
            | '(' Expr ',' List1( Expr ) ')'
            | ArrayType | FnType
            | Collection | Lambda
            | IfExpr | Switch | WhenExpr
            | Asm

Collection  = '{' List( Expr ) '}'
            | '{' List1( Expr ':' Expr ) '}'

IfExpr      = 'if' '(' Condition ')' Branch 'else' ( IfExpr | Branch )
Branch      = Block | Expr                                                (O4, O9)
WhenExpr    = 'when' '(' Expr ')' Block 'else' ( WhenExpr | Block )

Lambda      = [ Captures ] LambdaParams '=>' LambdaBody
LambdaParams = IDENT
            | '(' List( LambdaParam ) ')' [ ':' Type ]
LambdaParam = [ 'own' ] IDENT [ ':' Type ]
LambdaBody  = Block | SimpleStatement                                     (O6, O9)
Captures    = '[' List( Capture ) ']'
Capture     = [ 'var' ] [ 'move' ] IDENT [ '=' Expr ]

Asm         = 'asm' '(' ( STRING | RAW_STRING ) { ',' AsmOperand } ')'
AsmOperand  = ( 'in' | 'inout' ) '(' Location ')' Expr
            | 'out' '(' Location ')' Type
            | 'clobber' '(' Location ')'
            | 'options' '(' List1( IDENT ) ')'
Location    = STRING | IDENT
```

**Read more:** `lang.md` §5.4 and §12, `fp.md` §7, `freestanding.md` §4.

---

## 10. Where the Same Text Could Be Two Things

| Text | Rule |
| ---- | ---- |
| `{` | At the start of a statement, and after a header, `=>`, `catch`, `catch \|e\|`, or `?:`, it is a `Block`. Anywhere else in an expression it is a `Collection`. To give back a literal, use parentheses: `x => ({x: 1})` **(O3)** |
| `<` after a name | It opens `TypeArgs` if a complete list of types and its `>` follow, and the next token is one of `(` `)` `[` `{` `}` `.` `,` `::` or a line end. Otherwise it is "less than" **(O10)** |
| `>>`, `>=`, `>>=` | Where `TypeArgs` can end, the first `>` closes them, and the rest is a token of its own. So `List<List<int>>` needs no space |
| `(` | It starts a `Lambda` if the matching `)` is followed by `=>`, or by `:`, a type, and `=>`. Otherwise it is a group or a tuple |
| `[` | At the start of a value it opens `Captures`. After a value, on the same line, it opens an `Index` |
| `(` or `[` on a new line | It starts a new statement. It is never a call or an index of the line before |
| `IDENT :` at the start of a statement | A label, when a loop follows. Inside `( )` it names an argument, and inside a `Collection` it ends a key |
| `if` after a `Pattern` | The guard of the case |
| `=>` after a guard | It ends the guard. A lambda in a guard needs parentheses |
| `as` after `is T` | It gives the object a name (`lang.md` §15.2) |
| `?` after a type | Part of the type. `?:` and `?.` are always one token, and never a `?` with something after it |
| `!` after a type | The next name on the same line, or `(`, is the `ErrorType`. With nothing there, the error set is inferred. `fun f(): int ! = g()` needs the space, because `!=` is one token |
| `.` followed by digits | After a value, only the digits are read, so `t.0.1` is `(t.0).1` **(O11)** |

A parser needs no table of names, with one exception: **(O1)**.

---

## 11. What the Grammar Does Not Check

A text can fit the grammar and still be an error. These are checked later, by the rules of the other pages:

* Which modifiers, members, and qualifiers fit a kind of class (`oop.md` §3), and where `own` may stand (`memory.md` §6 and §10).
* That a required value, `return`, `else`, or `case` is there (`lang.md` §4.7, §12, §24).
* That `try` and `catch` are not used on one call, and that the body of a `defer` does not leave it (`lang.md` §15.2, §23.4).
* That the left side of an `Assignment` is a place that can be written.
* That a label is used, and that `break` and `continue` are in a loop (`lang.md` §13).
* Types, ownership, and visibility.

In the examples of the documentation, `…` and `...` also stand for code that is left out. That is not part of the grammar.

---

## 12. Open Points

The other pages do not settle these spots, or say two different things. **None of the suggestions is a rule yet.**

### 12.1 Real conflicts

| # | Spot | Read here as | Suggestion |
| - | ---- | ------------ | ---------- |
| **O1** | `<S impl Reader, Writer>` and `<K impl Hashable, V>` look the same. In the first the name after the comma is a second constraint, in the second it is a new parameter (`lang.md` §7.1) | Both. Only looking up the name can tell, so a typing mistake changes the meaning | Join constraints with `&`: `<S impl Reader & Writer, V>`. A comma then always starts a new parameter |
| **O2** | `fn() -> T ?` is a pointer that may be missing in `fp.md` §6.3 and §6.4, and a function that may return nothing in `lib/functional.md` and `lib/concurrency.md` | The `?` belongs to the result | Write the missing pointer as `(fn() -> T) ?`, and let `( )` group a type |
| **O3** | No page says when `{` opens a block and when it opens a literal | The first row of §10 | Keep it |
| **O4** | `when (c) { 4096 } else { 8192 }` has the value of its block (`lang.md` §25.4). No page says this for `if`, `case`, `catch`, or `?:`, or for a block with several statements. A lambda uses `return` instead | The grammar allows a block in all of them | The value is the last expression of the block. The body of a function or a lambda still needs `return` |
| **O5** | `lang.md` §13.6 says `break` and `continue` are never expressions. `absence.md` §3.1 uses `?: break`, and `exceptions.md` §3.4 uses `catch \|e\| return …` | A `Jump` is allowed after `?:`, `catch`, and `=>`, and nowhere else inside an expression | Keep it, and say so in `lang.md` §13.6 |
| **O6** | An assignment is a statement (`lang.md` §15.1), but `fp.md` §7.8 has a lambda with the body `t.val += x`. A guide does the same after `case … =>` | Allowed after `=>`, with no value | Keep it |

### 12.2 Missing precedence and extent

| # | Spot | Read here as | Suggestion |
| - | ---- | ------------ | ---------- |
| **O7** | `move` is not in the table of `lang.md` §15.2 | Like `try`: `move this.top ?: return` is `(move this.top) ?: return`, and `(move s) as Circle` needs its parentheses | Add it to row 3 |
| **O8** | `?:` and `catch` share a row, but one groups to the right and one to the left | Mixing them without parentheses is an error | Keep it |
| **O9** | How far do a lambda body and the last branch of an `if` reach? | As far as possible: `if (c) a else b + 1` is `if (c) a else (b + 1)` | Keep it |
| **O10** | `f(a < b, c > (d))` could be two comparisons or one call with type arguments | A call with type arguments | Keep it. Parentheses give the other meaning |
| **O11** | `t.0.1` contains the number `0.1` | Two fields | Keep it |

### 12.3 Lines and separators

| # | Spot | Read here as | Suggestion |
| - | ---- | ------------ | ---------- |
| **O12** | `lang.md` §3.1.5 does not mention a line that ends with `=`, `=>`, `->`, or `:`, or a line end before `)` and `]`. Examples use both | §3, rules 1 and 3 | Add them to `lang.md` §3.1.5 |
| **O13** | A comma after the last item is used in four examples and described nowhere | Allowed in every `List` | Keep it |
| **O14** | Members are separated by line ends, by `;`, and by commas: `{ x: int; y: int }` and `{ x: int, y: int }`. Enum variants are also written without commas | All of them | One spelling each: `;` or a line end between members, a comma between variants |

### 12.4 Two spellings for one idea

| # | Spot | Read here as | Suggestion |
| - | ---- | ------------ | ---------- |
| **O15** | `val own x` and `own val x` are both allowed on fields (`memory.md` §5) | Both, on fields only | Only `val own x`, as everywhere else |
| **O16** | A call names an argument with `:`, an annotation with `=` | Both | `:` in both: `@Column(name: "user_id")` |
| **O17** | `@unlikely (a != b)` marks an expression, but `@section (".dma")` would look the same | A `(` directly after the name opens arguments. After a space it does not | No meaning in a space: say in `annotations.md` which annotations take arguments, or write the hints as calls, `unlikely(a != b)` |
| **O22** | A sealed protocol lists its types in its own line, a sealed class in a separate one (`oop.md` §12) | Both | One form: `sealed abstract class Shape permits Circle, Rectangle` |

### 12.5 Gaps

| # | Spot | Read here as | Suggestion |
| - | ---- | ------------ | ---------- |
| **O18** | `val` is reserved "in every position", but `p.val` is the object behind a pointer. `super.init` is similar. `annotation` is not in the list of contextual words | `val` and `init` are allowed after `.` | Say so in `lang.md` §3.1.4, and add `annotation` to its table |
| **O19** | The order in a file, and the order of modifiers, are not written down. An `export(c)` function "must be `public`" (`api/foreign.md` §4.3), but no example writes it | `package`, imports, declarations. Annotations, visibility, `export` or `foreign`, then the other words | Keep the order, and let `export` imply `public` |
| **O20** | May `${ }` contain a string, or a line end? | A string yes, a line end no | Keep it |
| **O21** | A newtype "may implement additional protocols" (`lang.md` §6.1), and an annotation "may restrict" its targets (`annotations.md`). Neither has a syntax | Not in the grammar | `type Meters as float64 impl Printable { … }`, and an `on` list for annotations: `annotation Column(name: str) on field` |
| **O23** | "Braces required for multi-line bodies" (`lang.md` §14) could allow `if (c) return` | A statement always has a block. Only an `if` with a value may leave the braces out | Keep it |
| **O24** | May `_` stand alone, as in `val _ = f()`, `for (_ in 0..3)`, or `_ => 0`? | Only in a tuple and in a pattern | Allow it wherever a name is bound |
