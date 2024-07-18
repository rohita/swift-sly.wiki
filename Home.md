This document is adopted for **SwiftSly** from the [Python SLY document](https://sly.readthedocs.io/en/latest/sly.html), and provides an overview of lexing and parsing with SwiftSly. Given the intrinsic complexity of parsing, I would strongly advise that you read (or at least skim) this entire document before jumping into a big development project with this.

# 1. Overview
SwiftSly provides two separate protocols `Lexer` and `Parser`. The `Lexer` protocol is used to break input text into a collection of tokens specified by a collection of regular expression rules. The `Parser` protocol is used to recognize language syntax that has been specified in the form of a context free grammar. The two protocols are typically used together to make a parser. However, this is not a strict requirement–there is a great deal of flexibility allowed. The next two parts describe the basics.

# 2. Writing a Lexer
Suppose you’re writing a programming language and you wanted to parse the following input string:

```swift
x = 3 + 42 * (s - t)
```

The first step of parsing is to break the text into tokens where each token has a type and value. For example, the above text might be described by the following list of token tuples:

```swift
[ ('ID','x'), ('EQUALS','='), ('NUMBER','3'),
  ('PLUS','+'), ('NUMBER','42'), ('TIMES','*'),
  ('LPAREN','('), ('ID','s'), ('MINUS','-'),
  ('ID','t'), ('RPAREN',')') ]
```
The `Lexer` protocol is used to do this. Here is a sample of a simple lexer that tokenizes the above text:

```swift
// calclex.swift
import SwiftSly

final class CalcLexer: Lexer {                 
    // Set of token names
    enum TokenTypes: String, Tokenizable {
        case ID, NUMBER, PLUS, MINUS, TIMES,
             DIVIDE, ASSIGN, LPAREN, RPAREN
    }

    // String containing ignored characters between tokens
    static var ignore = "[ \t]"              

    // Regular expression rules for tokens
    static var tokenRules: [TokenRegex<TokenTypes>] = [
        TokenRegex(.ID, pattern: "[a-zA-Z_][a-zA-Z0-9_]*"),
        TokenRegex(.NUMBER, pattern: "\\d+"),
        TokenRegex(.PLUS, pattern: "\\+"),
        TokenRegex(.MINUS, pattern: "-"),
        TokenRegex(.TIMES, pattern: "\\*"),
        TokenRegex(.DIVIDE, pattern: "/"),
        TokenRegex(.ASSIGN, pattern: "="),
        TokenRegex(.LPAREN, pattern: "\\("),
        TokenRegex(.RPAREN, pattern: "\\)"),
    ]
}
```
Let's write a test to parse an expression:

```swift
func testCalcLexer() throws {
    let lexer = CalcLexer()
    let tokens = try lexer.tokenize("x = 3 + 42 * (s - t)")
    for token in tokens {
        print(token)
    }
}
```
When executed, the example will produce the following output:

```swift
type='ID', value='x'
type='ASSIGN', value='='
type='NUMBER', value='3'
type='PLUS', value='+'
type='NUMBER', value='42'
type='TIMES', value='*'
type='LPAREN', value='('
type='ID', value='s'
type='MINUS', value='-'
type='ID', value='t'
type='RPAREN', value=')'
```
A lexer only has one public method `tokenize()`. This is a generator function that produces a stream of `Token` instances. The `type` and `value` attributes of `Token` contain the token type name and value respectively.

## 2.1. The TokenTypes set
Lexers must specify a `TokenTypes` set that defines all of the possible token type names that can be produced by the lexer. 
These are what links the lexer to parser. The parser defines these as _terminals_ (in addition to literals). 

These are generally defined as Enums. E.g.
```swift
public enum TokenTypes: String, Tokenizable {
    case ID, NUMBER, PLUS, MINUS, TIMES, ...
}
```
In this example, the Parser can use the strings `"ID"`, `"NUMBER"`, `"PLUS"`, etc. as terminals when defining rules. `TokenTypes` conforms to the protocol `Tokenizable`, which in turn conforms to [RawRepresentable](https://developer.apple.com/documentation/swift/rawrepresentable) of raw type `String`. 
```swift
public protocol Tokenizable: RawRepresentable where RawValue == String
```
Therefore, the casing matters, since the parser will use the `enum` type name to match Parser symbols. The raw values can be different from the `enum` types, but they have to match symbols used in the Parser.
```swift
public enum TokenTypes: String, Tokenizable {
    case ID
    case NUMBER
    case PLUS = "+"
    case MINUS = "-"
    case TIMES = "*"
    ...
}
```
Here the Parser can use `"+"`, `"-"` and `"*"` as terminals when defining rules. 

## 2.2. Token match patterns
Tokens are specified by writing regular expression rules compatible with [Swift's Regex](https://developer.apple.com/documentation/swift/regex). The name of each rule must match one of the names of the tokens provided in the tokens set. For example:
```swift
static var tokenRules: [TokenRegex<TokenTypes>] = [
    TokenRegex(.ID, pattern: "[a-zA-Z_][a-zA-Z0-9_]*"),
    TokenRegex(.NUMBER, pattern: "\\d+"),
    ...
]
```
Tokens are matched in the same order that patterns are listed in the `tokenRules` array.

## 2.3. Adding Match Actions
When certain tokens are matched, you may want to trigger some kind of action that performs extra processing. `TokenRegex` initializer has an  `overrideAction` parameter which is a closure that will generate the relevant token. E.g.
```swift
TokenRegex(.DEF,  pattern: "[a-zA-Z][a-zA-Z0-9]*") { token in
    token.value == "def" ? token : Token(TokenTypes.ID, value: token.value)
}
```
The `overrideAction` method always takes a single argument which is an instance of type `Token`.
The function can change the token type and value as it sees appropriate. When finished, the resulting
token object should be returned as a result. If no value is returned by the function,
the token is discarded and the next token read.

This is potentially useful trick for debugging a lexer. You can temporarily attach a method to a `TokenRegex` and have it execute when the token is encountered. If you later take the method away, the lexer will revert back to its original behavior.

## 2.4. Discarding text
The special `ignore` specification is reserved for single characters that should be completely ignored between tokens in the input stream. Usually this is used to skip over whitespace and other non-essential characters. The characters given in `ignore` are not ignored when such characters are part of other regular expression patterns. For example, if you had a rule to capture quoted text, that pattern can include the ignored characters (which will be captured in the normal way). The main purpose of `ignore` is to ignore whitespace and other padding between the tokens that you actually want to parse. The following will ignore spaces, tabs and newlines. 
```swift
final class CalcLexer: Lexer {                 
    ...
    // String containing ignored characters between tokens
    static var ignore = "[ \t\n]"              
    ...
}
```

## 2.5. Literal characters
Literal characters can be specified by defining a `literals` array in the class. For example:
```swift
final class CalcLexer: Lexer {                 
    ...
    static var literals = ["+", "-", "*", "/", "(", ")" ] 
    ...
}
```
A literal character is a _single character_ that is returned “as is” when encountered by the lexer. Literals are checked after all of the defined regular expression rules. Thus, if a rule starts with one of the literal characters, it will always take precedence. Character literals are there mainly for convenience, saving the trouble of writing separate regular expression rules.

When a literal token is returned, both its `type` and `value` attributes are set to the character itself. For example, `"+"`.

Literals are limited to a single character. Thus, it is not legal to specify literal such as `<=` or `\==`. For this, use the normal `TokenRegex` rules (e.g., define a rule such as `TokenRegex(.LE,  pattern: "<=")`).

# 3. Writing a Parser
The `Parser` protocol is used to define the syntax of the language to be parsed.. Please see the SLY documentation for important bits of [parsing background](https://sly.readthedocs.io/en/latest/sly.html#parsing-background) that you must be familiar with before writing a parser.

## 3.1. Parser Example
When writing a parser, _syntax_ is usually specified in terms of a BNF grammar. For example, if you wanted to parse simple arithmetic expressions, you might first write an unambiguous grammar specification like this:
```
expr   : expr + term
       | expr - term
       | term

term   : term * factor
       | term / factor
       | factor

factor : NUMBER
       | ( expr )
```
In grammar, there are two types of symbols: _terminals_ and _non-terminals_. Symbols such as `NUMBER`, `+`, `-`, `*`, and `/` are known as _terminals_ and correspond to raw input tokens. Identifiers such as `term` and `factor` refer to grammar rules which are comprised of a collection of terminals and other rules. These identifiers are known as _non-terminals_.  

Suppose you wanted to make a parser for evaluating simple arithmetic expressions as described above. Here is how you would do it with SwiftSly:

```swift
final class CalcParser: Parser {
    // The output type that each rule produces
    typealias Output = Int

    // Lexer token types
    typealias TokenTypes = CalcLexer.TokenTypes

    // Parsing rules and actions
    static var rules: [Rule<CalcParser>] = [
        Rule("expr -> expr + term") { p in
            p[0].nonTermValue! + p[2].nonTermValue!
        },
        Rule("expr -> expr - term") { p in
            p[0].nonTermValue! - p[2].nonTermValue!
        },
        Rule("expr -> term") { p in
            p[0].nonTermValue!
        },
        Rule("term -> term * factor") { p in
            p[0].nonTermValue! * p[2].nonTermValue!
        },
        Rule("term -> term / factor") { p in
            p[0].nonTermValue! / p[2].nonTermValue!
        },
        Rule("term -> factor") { p in
            p[0].nonTermValue!
        },
        Rule("factor -> NUMBER") { p in
            Int(p[0].termValue!)!
        },
        Rule("factor -> ( expr )") { p in
            p[1].nonTermValue!
        },
    ]
}
```
In this example, each parsing rule is defined by a `Rule` class which has two input parameters. The first parameter is the rule itself, which is is defined by a string of the form:
```
LHS -> RHS
```

Thus, a grammar rule like this:
```
expr : expr PLUS term
```

becomes a `Rule` object like this:
```swift
Rule("expr -> expr + term") { ... }
```

The very first grammar rule defines the top of the parser and its LHS represents the starting symbol.

The `Rule` also define a production method which return a value that becomes associated with its LHS symbol elsewhere.
This is how values propagate within the grammar. The method is triggered when that rule is recognized on the input.
As an argument, the method receives an array of `SymbolValue`s, corresponding to the RHS of the rule. You can
access the symbol values by the index of its position in the RHS, e.g.

```swift
Rule("expr -> expr + term") { p in
    return p[0].nonTermValue! + p[2].nonTermValue!
}
```
Here, the `p` parameter is an array of type `[SymbolValue]`. It has 3 items, corresponding to each symbol of RHS. So, `expr` has corresponding value `p[0]`, `"+"` has value `p[1]`, and `term` has value `p[2]`.
 
For terminals, the value of the corresponding p[i] is the _same_ as the `value` attribute assigned to tokens in the lexer module. So the literal `"+"` has value `"+"` and `NUMBER` would have the number that the lexer parsed. Terminal values are always `String`, and you can reference their values using the convenience property provided - `p[i].termValue!`. 

For non-terminals, the value is whatever was returned by the production methods defined for that rule. Within each rule, you always return a value that becomes associated with that grammar symbol elsewhere. This is how values propagate within the grammar. You can reference their values using the convenience property provided - `p[i].nonTermValue!`. The type of the return value is defined by the `typealias Output`. 

```swift
final class CalcParser: Parser {
    // The output type that each rule produces
    typealias Output = Int
    ...
}
```

Since you know which grammar symbol is terminal and non-terminal, you would know which `p[i]` value is `String` and `Output` type. 

## 3.2. Parsing using the Grammar
Here's how we can use the above to parse an arithmetic expression:

```swift
let lexer = CalcLexer()
let tokens = try lexer.tokenize("4 + 3 * 2 + (5 - 1) / 2")
let parser = CalcParser()
let result = try parser.parse(tokens: tokens)
print(result)

// prints "12"
```

Parsing is currently based on the SLR(1) algorithm. I am working on LALR(1) which is coming soon.

## 3.3. AST Construction
SwiftSly provides a default way to get an abstract syntax tree of the parsed input. If you don't provide any `Output` type and no production actions for the `Rule`s, then the output will be an `AbstractSyntaxTree`. E.g. 

```swift
final class DragonBookGrammar: Parser {
    typealias TokenTypes = DragonBookLexer.TokenTypes
    
    static var rules: [Rule<DragonBookGrammar>] {
        [Rule("E -> E + T"),
         Rule("E -> T"),
         Rule("T -> T * F"),
         Rule("T -> F"),
         Rule("F -> ( E )"),
         Rule("F -> id"),
        ]
    }
}
```

Now if we were to execute this: 
```swift
func testDragonBookExample() throws {
    let charStream = "(a + b) * c"
    let lexer = DragonBookLexer()
    let tokens = try lexer.tokenize(charStream)
    let parser = DragonBookGrammar()
    let ast = try parser.parse(tokens: tokens)
    ast.printAST()
}
```

This will print the tree: 
```
E
  ┗╸T
    ┗╸T
      ┣╸T
      ┃ ┗╸T
      ┃   ┗╸F
      ┃     ┗╸F
      ┃       ┣╸(
      ┃       ┣╸E
      ┃       ┃ ┗╸E
      ┃       ┃   ┣╸E
      ┃       ┃   ┃ ┗╸E
      ┃       ┃   ┃   ┗╸T
      ┃       ┃   ┃     ┗╸T
      ┃       ┃   ┃       ┗╸F
      ┃       ┃   ┃         ┗╸F
      ┃       ┃   ┃           ┗╸a
      ┃       ┃   ┣╸+
      ┃       ┃   ┗╸T
      ┃       ┃     ┗╸T
      ┃       ┃       ┗╸F
      ┃       ┃         ┗╸F
      ┃       ┃           ┗╸b
      ┃       ┗╸)
      ┣╸*
      ┗╸F
        ┗╸F
          ┗╸c
```

You can also create your own AST by creating your own node classes and writing them in production rules. See a full example on how to do that [here](https://github.com/rohita/swift-sly/blob/main/Tests/Examples/CodingLanguage.swift).  

# 4. Debugging
SwiftSly provides 3 ways to debug your parser code.

## 4.1. Print tokens
You can print out the tokens parsed from the `tokenize()` method: 
```swift
func testCalcLexer() throws {
    let lexer = CalcLexer()
    let tokens = try lexer.tokenize("x = 3 + 42 * (s - t)")
    print(token)
}
```
This will print out: 
```
[type='ID', value='x', 
type='ASSIGN', value='=', 
type='NUMBER', value='3', 
type='PLUS', value='+', 
type='NUMBER', value='42', 
type='TIMES', value='*', 
type='LPAREN', value='(', 
type='ID', value='s', 
type='MINUS', value='-', 
type='ID', value='t', 
type='RPAREN', value=')']
```
## 4.2. Print parsing table
To print the _action_ and _goto_ parsing table generated by the the Grammar, you can do: 
```swift
func testSlyCalc() throws {
    let parser = CalcParser()
    parser.printParsingTable()
}
```
And it will print the table: 
```
State| +     -     *     /     NUMBER (     )     $     expr  term  factor
----------------------------------------------------------------------------
   0 |                         S4    S5                    1     2     3
   1 | S6    S7                                  Accept
   2 | R3    R3    S8    S9                R3    R3
   3 | R6    R6    R6    R6                R6    R6
   4 | R7    R7    R7    R7                R7    R7
   5 |                         S4    S5                    10    2     3
   6 |                         S4    S5                          11    3
   7 |                         S4    S5                          12    3
   8 |                         S4    S5                                13
   9 |                         S4    S5                                14
  10 | S6    S7                            S15
  11 | R1    R1    S8    S9                R1    R1
  12 | R2    R2    S8    S9                R2    R2
  13 | R4    R4    R4    R4                R4    R4
  14 | R5    R5    R5    R5                R5    R5
  15 | R8    R8    R8    R8                R8    R8
```

## 4.3. Print parsing steps
To print the parsing steps, pass the `debug = true` flag - 

```swift
func testSlyCalc() throws {
    let lexer = CalcLexer()
    let tokens = try lexer.tokenize("3 + 5 * ( 10 - 20 )")
    let parser = CalcParser()
    let result = try parser.parse(tokens: tokens, debug: true) // <--- debug flag
}
```

This will print the parsing steps: 

```
1: Stack:  
    Action: Shift 3
2: Stack:  3 
    Action: Reduce factor -> NUMBER
3: Stack:  factor(3) 
    Action: Reduce term -> factor
4: Stack:  term(3) 
    Action: Reduce expr -> term
5: Stack:  expr(3) 
    Action: Shift +
6: Stack:  expr(3) + 
    Action: Shift 5
7: Stack:  expr(3) + 5 
    Action: Reduce factor -> NUMBER
8: Stack:  expr(3) + factor(5) 
    Action: Reduce term -> factor
9: Stack:  expr(3) + term(5) 
    Action: Shift *
10: Stack:  expr(3) + term(5) * 
    Action: Shift (
11: Stack:  expr(3) + term(5) * ( 
    Action: Shift 10
12: Stack:  expr(3) + term(5) * ( 10 
    Action: Reduce factor -> NUMBER
13: Stack:  expr(3) + term(5) * ( factor(10) 
    Action: Reduce term -> factor
14: Stack:  expr(3) + term(5) * ( term(10) 
    Action: Reduce expr -> term
15: Stack:  expr(3) + term(5) * ( expr(10) 
    Action: Shift -
16: Stack:  expr(3) + term(5) * ( expr(10) - 
    Action: Shift 20
17: Stack:  expr(3) + term(5) * ( expr(10) - 20 
    Action: Reduce factor -> NUMBER
18: Stack:  expr(3) + term(5) * ( expr(10) - factor(20) 
    Action: Reduce term -> factor
19: Stack:  expr(3) + term(5) * ( expr(10) - term(20) 
    Action: Reduce expr -> expr - term
20: Stack:  expr(3) + term(5) * ( expr(-10) 
    Action: Shift )
21: Stack:  expr(3) + term(5) * ( expr(-10) ) 
    Action: Reduce factor -> ( expr )
22: Stack:  expr(3) + term(5) * factor(-10) 
    Action: Reduce term -> term * factor
23: Stack:  expr(3) + term(-50) 
    Action: Reduce expr -> expr + term
24: Stack:  expr(-47) 
    Action: Accept
```

This shows, at each step, what was in the stack, and what action was taken. If the action was _shift_, then the next token from the input was moved on to the stack. If the action was _reduce_, then the stack was updated using the rule stated.  