# parsing

The parts of a hand-written parser that every grammar rewrites, for
[sysl](https://github.com/sysl-lang/sysl).

A program that has to read a config format, a wire text format or a source language starts at the
byte cursor and builds the same things every time: a scanner, a span, literal reading with its escape
rules, and a way to say where the mistake was. This package is those, plus the two that are fiddly
enough to be worth writing once — the layout pass an indentation-sensitive grammar needs, and the
binding-power loop an expression grammar needs.

**It is not a parser generator and not a combinator library.** A grammar stays hand-written recursive
descent — which is what Clang, GCC's C++ front end, rustc, Go, TypeScript, V8, Roslyn, Swift, Zig and
javac all are, several of them having started on a generator and moved off. Recognising valid input
is not the hard part; what happens on *invalid* input is, and that is exactly what a table-driven
parser cannot tell you about. What this removes is the four hundred lines underneath the grammar that
are the same in all of them.

```
sh/sysl/parsing/
    source.sysl         spans, positions, and the input with its line-start table
    sources.sysl        several inputs in one offset space, each diagnostic quoted from its own
    scan.sysl           the byte and character cursor
    classes.sysl        the byte tests, as predicates and as 256-bit sets
    literal.sysl        numbers, quoted text, escapes
    layout.sysl         indentation as structure, brackets included
    markers.sysl        which open construct an end marker may close
    tokens.sysl         a value with its span, and a cursor over a lexed token list
    scope.sysl          the names a parser has to know are in scope while it is parsing, and their kinds
    pratt.sysl          expressions, by binding power
    diag.sysl           diagnostics, carets, and a report that truncates
    literate.sysl       a Markdown document whose indented blocks are the program
    tests.sysl          what all of it claims, run by `sysl test .`
    tests_json.sysl     a whole JSON reader, as the proof a consumer can be written
    tests_literate.sysl the literate rules, one test each
    tests_kinds.sysl    kinded scopes, the C typedef case among them
    tests_sources.sysl  reports over several inputs
sysl.hocon              who this package is, and what it needs of the machine
```

The module is **`sh.sysl.parsing`**, and the three directories are that name: a dotted module name
mirrors its path from the library root. The prefix is the reverse-DNS of `sysl.sh`, so that a package
claims a name nobody else will mint rather than the top-level word `parsing`.

## Using it

Name it in your project's `sysl.hocon` and `sysl build` fetches it:

```hocon
dependencies {
  parsing { git = "github.com/sysl-lang/parsing", version = "0.15.7" }
}
```

The coordinate is an identity rather than a URL, so it carries no `https://`, and `version` is the
tag `v0.15.7` here. It needs sysl 0.19.0 or newer; `sysl.hocon` says why.

Or build it into an artifact and compile against that, which needs no fetching:

```
sysl build-lib . -o /tmp/parsing.syslib
sysl run yourprogram.sysl --lib /tmp/parsing.syslib
```

## A first lexer

```sysl
import sh.sysl.parsing.*

main()
    var s = scanner_of("let x = 42  // the answer")

    s.skip_blanks()

    val name = s.read_ident(is_ident_start, is_ident_cont)

    println(name)                     // Some(0..<3)

    s.skip_blanks()
    println(s.read_ident(is_ident_start, is_ident_cont))
    s.skip_blanks()
    println(s.accept(u8('=')))        // true
    s.skip_blanks()
    println(read_integer(&s))         // Ok(42)
    s.skip_blanks()
    println(s.skip_line_comment("//".bytes))
```

Everything above works in bytes, and that is not an oversight: every structural character of every
text format on the machine is ASCII, and no ASCII byte can appear inside a UTF-8 character. Reach for
`next_char` where the *content* is text — an identifier that may be Greek, a string being copied out
— and pay for one decode per character that needed one rather than one per byte of the file.

`read_ident_wide(start_set, cont_set, wide_start, wide_cont)` is that reading done once: ASCII bytes
are answered by two `ByteSet`s and every other character is decoded and answered by a `u32 -> bool`
over its code point (XML names, Unicode identifiers). A character the predicates refuse, or malformed
UTF-8, ends the name unconsumed.

Numbers: `read_digits` and `read_number` accept `_` between digits; `read_plain_digits` and
`read_plain_number` are the same readers for a format with no separators, stopping at an `_` and
leaving it for the caller.

## Saying where the mistake was

```sysl
val src = source_of("config.json", text)
val d = expected(span, "a value", found_at(src, span))
    .with_note("a value is a number, a string, `true`, `false`, `null`, an array or an object")

println(d.render(src))
```

```
error: expected a value
 --> config.json:3:8
  |
3 |   "b": ,
  |        ^ found `,`
  |
  = note: a value is a number, a string, `true`, `false`, `null`, an array or an object
```

The caret is placed by **display width** rather than by byte count, so a line with a tab or a Chinese
character in it still points at the right thing. A `Report` gathers many, sorts them by where they
are, and prints the first five with `showing the first 5 of 23` — because a parser that resumes
produces a great many diagnostics and the twentieth is never read.

Text read with a margin stripped from every line — a literate document's code indent, a doc comment's
`/// ` — is reported where the reader sees it with `d.render(src, col_shift)` (and
`report.render(src, col_shift)`): the column on the `-->` line moves by that many, and the quoted line
and caret stay the text that was read.

A program read from several files — `#include`, imported modules — puts them in one `SourceSet`, which
gives each the next range of a shared offset space, so a span stays two integers and still says which
file it is in:

```sysl
var set = source_set()
val main = set.add(source_of("main.c", main_text))
val defs = set.add(source_of("defs.h", defs_text))

r.add(error(set.span_in(defs, local_span), "unknown type name"))

println(r.render_in(set))
```

`set.span_in(i, s)` moves a span a scanner measured inside file `i` into the shared space;
`set.index_of(offset)`, `set.locate(offset)` and `set.where(offset)` (`defs.h:3:7`) read one back.
Each file holds one more offset than it has bytes, so the place just past its last byte is still its
own. `report.render_in(set)` quotes every diagnostic from its own file under that file's name, in
offset order — the files in the order they were added — and **the limit counts the whole report**:
five shown is five in all, not five per file. A span that runs on into the next file is drawn in
the file it starts in, its caret stopping at that file's end.

Text a preprocessor wrote says where its lines came from with `#line 40 "util.c"`, and a diagnostic
should name that place — what clang calls the **presumed** location — rather than the line of the
preprocessed text. A `LineMap` holds those directives as marks, and `render_mapped` names the place
they presume on the `-->` line and in the gutter, while the quoted line and caret stay the text read:

```sysl
var lines = line_map()

// On `#line 40 "util.c"`, with `next` the offset of the line after the directive:
lines.mark(next, 40, "util.c")         // or lines.renumber(next, 40), lines.rename(next, "util.c")

println(d.render_mapped(src, lines))    // error: ... --> util.c:40:9
println(r.render_mapped(src, lines))    // a Report, likewise; both take col_shift as well
```

`mark` always sets the name, and `""` is a name: `#line 5 ""` is legal C and clang renders it as
`:7:9: error: ...`, which `lines.mark(next, 5, "")` gives too. A call that means "keep the name" is
`renumber`.

`lines.presumed(src, offset)` answers the place itself (`util.c:40:9`). A `SourceSet` keeps marks for
each of its files — `set.mark(i, offset, line, file)`, `set.renumber`, `set.rename`, with the offset
inside file `i` — and `report.render_in(set)` and `set.presumed(offset)` honour them; `set.where` stays
the place as read. A mark in one file says nothing about another. With no marks, every rendering is
byte for byte what it was.

Nothing here is coloured. ANSI belongs to the program that knows whether its output is a terminal.

Four things every grammar that reports anything ends up writing are here rather than in each of them:

```sysl
nearest_name("lenght", names)         // Some("length") -- or None, which is the usual answer
counted(1, "argument")                // "1 argument", and "2 arguments"
article("integer")                    // "an"
edit_distance("recieve", "receive")   // 2
```

`nearest_name` shares the **policy** and not only the distance, which is the part worth having in one
place: one edit for a short name, two for a longer one, and nothing offered at all otherwise. A badly
guessed *did you mean* is the most annoying thing a compiler does. It answers an `Option[string]`
rather than a sentence, because what surrounds a guess differs everywhere one is made — a name
nothing bound, a field an object does not have, a module that exports something else.

## Writing a literal back out

`read_quoted` has an inverse:

```sysl
write_quoted("say \"hi\"", u8('"'))
```

**A reader without a writer is the half that goes wrong silently.** Anything that prints a value a
person could type back — a REPL, a formatter, a `toString` — has to escape what it emits, and not
doing it produces no error: it produces output that *is* a program and means something else. What
comes out reads back as what went in, for every string, and the test asserts that round trip rather
than the spelling of the escapes.

It is not `escape_text`, and the difference is the audience: that one is for a **message** and
escapes a backtick, which would close the span a diagnostic quotes into; this is for a **literal**,
escapes the quote character it was given, and leaves a backtick alone.

## Expressions

`pratt` replaces the nine near-identical functions a precedence-climbing recursive-descent parser
would need with one number per operator:

```sysl
private power_of(t: Tok) -> Power
    t match
        Plus -> left_assoc(10)
        Star -> left_assoc(20)
        Caret -> right_assoc(30)          // 2 ^ 3 ^ 2 is 512, not 64
        Bang -> left_assoc(40)            // postfix: its callback reads nothing
        _ -> left_assoc(0)                // not an infix operator, so the loop stops
```

Associativity is the difference between two numbers and nothing else — recurse at the operator's own
power and it groups to the left, one below it and it groups to the right. Prefix operators, postfix
operators, indexing, calls and the ternary all fall out of the callbacks being free to read what they
like, so nothing about them is in the loop.

A power is a `u16`, from 0 to 65535, so a table can be computed at run time from a wider scheme than a
handful of levels: ISO Prolog's `op/3` priorities run from 0 to 1200, lower binding tighter, and
`left_assoc(1201 - p)` turns one into a power.

## Indentation, brackets included

A bracket suspends the off-side rule — `f(a,\n  b)` is one logical line, and every language with both
features implements it by counting brackets in the lexer. What that costs, if it is the whole rule,
is that a construct whose body is an indented block cannot be written as an argument.

`layout` lets a grammar say otherwise. `opens_block` marks the token that opens one, and from there
the block's own lines count until the bracket that surrounds it closes — at which point
`close_bracket` answers how many blocks it closed, so the lexer emits their `DEDENT`s before the `)`:

```
print(n match
    0 -> "none"
    1 -> "one")
```

**Which tokens open a block is the grammar's to say, and is not guessable here.** sysl's are `match`
and `->` and deliberately nothing else; another language's might be `:`, `do` or `of`. What this
module owns is the bookkeeping that makes such a block possible.

**A line may also continue the statement above it without a bracket.** Where the grammar knows its
last line cannot have ended where it did — it ended on an infix operator, say — it asks
`continues(column)` instead of `line(column)`. The answer is whether the line is deeper than the block
the statement is in; a continuation opens and closes nothing, so the line after it is measured against
the statement, and a body may sit to the left of the continuation:

```
every row(r) == undefined and
      row(r) <- r
    place(r)
```

Which tokens leave a line unfinished is again the grammar's to say.

**A line that lines up with nothing is answered `Ragged`**, and the two margins it fell between are
there for the refusal: `left_margin()` is the block it was pulled back from, `margin()` the one it is
still inside. A body pulled back from column 8 to column 6 inside a block at column 4 is told 8 and 4,
and the reader sees which was meant. The levels it came down through are already closed, so a lexer
emits their `DEDENT`s and the grammar reports one error rather than one per following line.

## End markers

`end while` after a block is a marker naming the construct the block belonged to, and it is checked
where it is written. In a recursive-descent parser that is nearly always the construct being parsed —
except where two constructs open on one line and their blocks close together:

```
val kind = if wide then n match
    0 -> "none"
    _ -> "some"
end if
```

The `match` meets `end if`, which is the `if`'s to take rather than a mistake. `openers()` is the stack
that answers it: push a construct's word and its head's line as the head is read, pop it after its
marker, and `claim(found)` says `Mine`, `Outer` (an enclosing construct on the same line takes it) or
`Wrong(want)` — the word the marker should have named, which is the half of the refusal a reader needs.
Which words take a marker, and what the refusal says, are the grammar's.

## Literate sources

`tangle_literate(doc)` reads a Markdown document whose lines indented four columns are the program —
sysl's `.lsysl` rules, with no language in them. Consecutive indented blocks are one block whatever
prose sits between them; a fenced block (` ``` ` or `~~~`) is an illustration; an indented block
under a list item is prose. A tab in the indentation and a fence never closed are refused, each at
the line to go and look at.

**Prose is blanked, not removed**, so the tangled source has exactly as many lines as the document
and a line number needs no mapping. A column is `literate_indent` short, which `render(src,
literate_indent)` adds back; `untangle_span(doc, tangled, span)` moves a span onto the document when
the caret should sit under the document's own text. Which files are literate is the caller's to
decide, by name.

```
val doc = source_of("halving.lsysl", text)
val program = tangle_literate(doc)?     // a Source of the same name, prose blanked
```

## Names whose kind decides the parse

`ScopedNames` answers whether a word is one a region in scope introduced — a type parameter, a loop
label. `ScopedKinds[K]` keeps a kind beside each name and answers the kind of the **innermost**
binding, which is what C's typedef names need: in `typedef int T; void f(void) { int T; T * x; }`
the `T * x` inside `f` is a multiplication, because the local `int T` hides the typedef.

```sysl
enum Name
    TypeName
    Ordinary

var names = scoped_kinds[Name]()

names.declare("T", TypeName)        // file scope
names.open()                        // void f(void) {
names.declare("T", Ordinary)        // int T;
names.lookup("T")                   // Some(Ordinary): T * x multiplies
names.close()                       // }
names.lookup("T")                   // Some(TypeName) again
```

An inner region's binding shadows an outer one and closing the region brings the outer one back.
Declaring a name **the same region already binds** replaces its kind and answers the kind it had
(`None` for a name new to the region), so a grammar that forbids the redeclaration reports it and
one that allows it ignores the answer. `has`, `len`, `depth` and `clear` are `ScopedNames`'s. A lookup
costs the same however many names are in scope.

**A copy of the table is a second name for it**, as a copy of a `Buf` is, so a parser that reads ahead
and may back out opens a region for the trial and closes it, rather than keeping a copy to go back to.

## What is deliberately not here

**No grammar DSL and no combinators.** Closure-chained combinators allocate per alternative, and the
type noise is the kind sysl's inference rules exist to keep out. The stronger argument is first-hand:
the sysl compiler's own front end is built on parser combinators, and controlling its diagnostics
cost a run of hard-won rules about failure ranking that are not bugs in the library — they are what
it feels like to steer error reporting through a mechanism not built to expose it.

**No generic AST.** Every grammar's tree is its own type, and a `Spanned[T]` is as far as this goes.

**No error-recovery policy.** `skip_until`, `skip_until_set` and `skip_balanced` are primitives, and
where to resume is the grammar's decision — a statement parser resumes at a newline, a JSON reader at
a `,` or a `}`, an argument list at a `)`.

Each of those is how a library of this kind turns into a framework.

## Building on it

`tests_json.sysl` is a complete JSON reader in about a hundred and thirty lines: values, nesting,
escapes with surrogate pairs, JSON's narrower rules about numbers, and messages that quote the line
and point at the place. Nothing in it is scaffolding this package provides — it is what a caller
writes, and it is the shortest answer to what the package is for.

## Licence

ISC.
