# What complexity would it add to include `when` blocks?

It adds *qualitative* complexity more than performance cost. You’re basically going from:

> “Flat list of method chains”

to

> “Mini block-structured language with control flow.”

Let me break it down in concrete pieces.

---

## 1. What we have now vs. with `when`

**Now:**

* Grammar is roughly:

  ```ebnf
  ActionList   = ActionChain { actionSep ActionChain } ;
  ActionChain  = CallSegment { "." CallSegment } ;
  CallSegment  = identifier [ ArgList | UrlArgList ] ;
  ArgList      = "(" [ Value { "," Value } ] ")" ;
  UrlArgList   = "::" Value { "," Value } ;
  ```

* AST is simple:

  ```ts
  interface ParaAction { segments: CallSegment[] }
  interface CallSegment { methodName: string; args: ParaValue[] }
  ```

Everything is “do this, then this, then this”. No control flow.

---

## 2. What `when` blocks *mean* structurally

If you want something like:

```txt
when(direction='down') {
  getSeries::A.highlight
  getSeries::B.dim
}

when(direction='up') {
  getSeries::A.dim
}
```

you’ve just introduced:

1. A **keyword**: `when`
2. A **condition**: `(direction='down')`
3. A **block**: `{ ... }`
4. Nested **action lists** inside the block.

Conceptually you now need an AST more like:

```ts
type Statement = ParaAction | WhenBlock;

interface WhenBlock {
  kind: 'when';
  condition: Condition;     // or just a string, or (left, op, right)
  actions: ParaAction[];    // same as top-level actions
}
```

and `parseActionList` returns `Statement[]` instead of only `ParaAction[]`.

That’s the *main* structural complexity: your “root list” is no longer a homogeneous list of chains.

---

## 3. Lexer complexity

Lexer changes are small but real:

1. **New tokens:**

   ```ts
   | 'when'
   | 'lbrace'  // '{'
   | 'rbrace'  // '}'
   | 'equals'  // '=' or '==' depending on how fancy you want
   ```

2. **Keyword recognition**:

   * Right now all words become `identifier` or `boolean`/`null`.
   * You’d special-case `when`:

     ```ts
     if (text === 'when') {
       pushToken('when', undefined, line, column);
     } else if (text === 'true' || text === 'false') { ... }
     ```

3. **Braces and `actionSep`**:

   * Today the “is this whitespace a separator?” logic only cares about token kinds (`identifier`, `number`, `rparen`, etc.).
   * Blocks mean whitespace *inside* `{ ... }` is still within the same logical region; that’s probably fine.
   * You might want to **track `braceDepth`** like we did earlier with `parenDepth`, so you don’t accidentally generate separators in weird places (e.g., between `}` and `when` if you care about that).

Overall: + a couple of token kinds and maybe +10–20 lines for brace handling. Not bad.

---

## 4. Parser complexity

This is where the real mental overhead shows up.

### 4.1. New nonterminals

You’d extend the grammar to something like:

```ebnf
Program      = Statement { actionSep Statement } ;

Statement    = WhenBlock | ActionChain ;

WhenBlock    = "when" "(" Condition ")" Block ;

Block        = "{" StatementList "}" ;

StatementList = [ Statement { actionSep Statement } ] ;

Condition    = Identifier "=" Value  (* or something similarly small *)
```

Then your parser needs:

* `parseStatement`
* `parseWhenBlock`
* `parseBlock`
* `parseCondition` (even if it’s just `identifier '=' Value`)

Instead of:

* only `parseActionChain`.

### 4.2. Recursive structure

You now parse *recursively*:

* Top-level: list of `Statement`s.
* Each `WhenBlock` contains its own list of `Statement`s.

So you need to be careful with:

* WHEN to stop (`}`),
* How `actionSep` is consumed within a block vs outside,
* Error messages when `}` is missing, etc.

It’s still straightforward recursive-descent, but your clean “one flat loop over ActionChain” becomes:

```ts
function parseStatement(state: ParserState): Statement {
  if (match(state, 'when')) return parseWhenBlock(state);
  return parseActionChain(state);
}
```

and loops use `Statement` instead of `ParaAction`.

---

## 5. Execution complexity

Right now your executor just walks `ParaAction[]` and applies them to a context.

With `when` blocks you need:

1. A **runtime context** that includes the things you can test on, e.g.:

   ```ts
   interface ScrollyContext {
     direction?: 'up' | 'down';
     stepIndex?: number;
     // etc
   }
   ```

2. An executor that understands `WhenBlock`:

   ```ts
   function executeStatements(stmts: Statement[], ctx: Ctx, scrolly: ScrollyContext) {
     for (const s of stmts) {
       if (s.kind === 'when') {
         if (evaluateCondition(s.condition, scrolly)) {
           executeStatements(s.actions, ctx, scrolly);
         }
       } else {
         executeParaActions(s, ctx); // existing logic
       }
     }
   }
   ```

3. A way to **evaluate conditions**:

   * Minimal: `when(direction='down')`

     * Condition is just `{ left: 'direction', op: '=', right: 'down' }`.
   * If you go further (AND/OR, ranges, etc.), the condition language becomes its own little subgrammar.

This is probably the biggest conceptual jump: ParaActions is no longer just “method routing”; it has *control flow* that depends on runtime state.

---

## 6. Error surface

New ways to break:

* Unmatched `{` / `}`.
* `when` without `(` … `)`.
* Invalid condition operators.
* “when with no body” (empty block may be allowed or not).
* Nested `when` (which is probably allowed, but you have to support it cleanly).

Your `ParseError` becomes more important: you want good messages like:

> `Expected "{" after when(condition)`
> `Unexpected token 'identifier' in condition; expected '='`

---

## 7. Rough “complexity budget”

Very rough order-of-magnitude:

* Lexer: **+20–40 LOC**

  * keywords, `{}`, maybe `=`
* Parser:

  * `Statement`/`WhenBlock`/`Condition` parsing: **+60–120 LOC**
* AST / executor:

  * `WhenBlock` type, executor changes: **+40–80 LOC**

So maybe **+150–250 lines of code** and, more importantly, a more complex mental model.

---

## 8. Is it worth it?

**Pros:**

* Much more expressive: you can keep all logic in the DSL instead of in JS.
* Nice, readable authoring:

  ```txt
  when(direction='down') {
    highlightSeries::revenue
  }
  when(direction='up') {
    highlightSeries::industry
  }
  ```

**Cons:**

* DSL ceases to be “just method calls”.
* Authors now need to understand control flow and conditions.
* Parser and runtime both get more complicated; debugging bad `when` logic is harder.

---

If you want, next step I can:

1. Sketch the exact EBNF for a tiny `when` subset (only equality on a few known fields), and
2. Show how to extend the *current* lexer/parser with the minimal changes to support that — without over-engineering a full expression language.
