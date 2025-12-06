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


--

## Attribute values only, no URL-safe syntax

If `when { ... }` is only allowed in **attribute values** (e.g. `data-para-enter="..."`) and **never** in URLs, then:

1. **Language / parser complexity stays basically the same.**
2. **Transport / encoding complexity drops a lot.**

Let’s split that out.

---

## 1. What doesn’t change (still “full” complexity)

Even if `when` is only allowed in attributes, you still need all the structural bits:

1. **New syntax + AST:**

   1. `when` keyword
   2. `(` condition `)`
   3. `{ ... }` block
   4. Nested list of actions inside the block

   You’re still going from:

   ```ts
   type RootNode = ParaAction[];
   ```

   to something like:

   ```ts
   type Statement = ParaAction | WhenBlock;

   interface WhenBlock {
     kind: 'when';
     condition: Condition;
     actions: Statement[]; // or ParaAction[] if you forbid nested whens
   }
   ```

2. **Lexer changes still needed:**

   * Tokens: `when`, `lbrace` `{`, `rbrace` `}`, maybe `equals` `=`.
   * Handling them properly (and optionally tracking brace depth if you want smarter separators).

3. **Parser changes still needed:**

   * Add `parseStatement`, `parseWhenBlock`, `parseBlock`, `parseCondition`.
   * Top-level becomes a list of `Statement`s instead of just `ParaAction[]`.

4. **Executor changes still needed:**

   * Execute `WhenBlock`s conditionally based on a runtime context (e.g. `direction`, `stepIndex`, etc.).

So in terms of **core DSL complexity**, restricting `when` to attributes doesn’t buy you much. You’re still introducing control flow and block structure.

---

## 2. What *does* get simpler if `when` is attribute-only

Where it *really* helps is avoiding the mess of cramming block syntax into URL-safe strings.

If `when` is **attribute-only**:

1. **No need to make `{}`, `()`, `when`, `=` URL-safe.**

   * You don’t have to design a “URL-flavored version” of `when` blocks.
   * You avoid weird constructs like `when::direction='down'{...}` or percent-encoding a ton of characters.
   * Authors can write nice, readable blocks in attributes:

     ```html
     <div
       data-para-enter="
         when(direction='down') {
           getSeries::revenue.highlight
         }
         when(direction='up') {
           getSeries::revenue.dim
         }
       "
     ></div>
     ```

2. **You can keep URLs on the simple grammar.**

   * For URLs, you only support the **chain-only** subset:

     ```txt
     getSeries::A.getPoint::7.highlight
     ```

   * No `when`, no `{}`, no multiline, no control flow.

   * That means you:

     1. Avoid escaping nightmares in links.
     2. Keep URL parsing fast and predictable.

3. **You can enforce this with a simple “mode” flag.**

   Something like:

   ```ts
   type ParseMode = 'simple' | 'full';

   export function parseActionList(source: string, mode: ParseMode = 'full'): Statement[] {
     const tokens = lexParaActions(source, mode);
     // in 'simple' mode: lexer refuses 'when', '{', '}', etc.
     // in 'full' mode: full grammar, including when-blocks
   }
   ```

   * When parsing **URL params**, call `parseActionList(str, 'simple')`.

     * If the string contains `when` / `{` / `}`, you throw a `ParseError`.
   * When parsing **attributes**, call `parseActionList(str, 'full')`.

     * Allow and parse `when` blocks.

   That way you don’t have two totally separate parsers, just one parser with two “profiles”.

---

## 3. Mental model for authors

Keeping `when` out of URLs also simplifies how people think:

1. **Simple rule of thumb for authors:**

   * *URLs*: “just call methods and chain them.”
   * *Attributes*: “you can also do more advanced stuff like conditionals / blocks.”

2. **No half-baked “URL-safe `when` syntax”.**

   * You avoid inventing strange encodings for braces or conditions.

---

## 4. Net “complexity cost” summary

If you add `when` **only in attributes**:

1. **You still pay the full “language complexity” cost:**

   1. New tokens (`when`, `{`, `}`, maybe `=`).
   2. New AST node `WhenBlock`.
   3. New parser functions (`parseStatement`, `parseWhenBlock`, etc.).
   4. Condition evaluation + runtime context in your executor.

2. **You save on “URL transport and tooling” complexity:**

   1. No need to support `when` in the URL-safe mini-grammar.
   2. Cleaner separation: URL grammar can stay super simple (just chains + args).
   3. Easier to reason about debugging and error messages per-context.

So: limiting `when` to attribute values **doesn’t really reduce the parser/executor work**, but it **does** keep your URL side much simpler and avoids designing a second, weirdly-encoded “URL version” of the same language.

If you want, I can sketch:

1. The minimal **extended AST** (`Statement`, `WhenBlock`, `Condition`), and
2. A small diff on your current parser to support a `mode: 'simple' | 'full'` toggle, so URLs get the simple grammar and attributes get `when`-blocks.

