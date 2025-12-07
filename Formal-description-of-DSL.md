1. Denotational semantics
2. Operational semantics
3. Relation to regular tree grammars / tree transducers
4. Proof sketch that ParaActions is *not* Turing complete

---

## 1. Denotational semantics for ParaActions

We want a clean “mathematical meaning” for each construct.

### 1.1 Core domains

Let’s define some sets:

* `Ctx` – the set of possible **host contexts** (objects like `parachart.api`, series objects, point objects, etc.)
* `Name` – the set of **method names** (strings)
* `Val` – the set of **runtime values** corresponding to `ParaValue`:

  * strings, numbers, booleans, null, identifiers-as-strings

Your AST:

```ts
type ParaValue =
  | { kind: 'string'; value: string }
  | { kind: 'number'; value: number }
  | { kind: 'boolean'; value: boolean }
  | { kind: 'null'; value: null }
  | { kind: 'identifier'; value: string };

interface CallSegment {
  methodName: string;
  args: ParaValue[];
}

interface ParaAction {
  segments: CallSegment[];
}
```

### 1.2 Meaning of values

Define a function:

[
⟦\cdot⟧_{\text{val}} : ParaValue \to Val
]

Concretely:

* `⟦ { kind: 'string', value: s } ⟧val = s`
* `⟦ { kind: 'number', value: n } ⟧val = n`
* `⟦ { kind: 'boolean', value: b } ⟧val = b`
* `⟦ { kind: 'null', value: null } ⟧val = null`
* `⟦ { kind: 'identifier', value: s } ⟧val = s`
  (identifiers are just strings to the host API)

So every `ParaValue` just becomes a JavaScript-ish value.

### 1.3 Meaning of a call segment

A `CallSegment` is “look up and call a method on the current context,” with possible context update.

We can model each segment as a partial function on contexts:

[
⟦segment⟧_{\text{seg}} : Ctx \rightharpoonup Ctx
]

Given `segment = { methodName, args }` and context `c ∈ Ctx`:

1. Lookup `method = c[methodName]`
2. If `typeof method !== 'function'`, we treat this as **undefined** (i.e. evaluation error).
3. Convert args: `jsArgs = args.map(⟦·⟧val)`
4. Evaluate `result = method.apply(c, jsArgs)`
5. If `result === undefined`, return `c` (context unchanged)
6. Otherwise return `result`

So semantically:

[
⟦segment⟧_{\text{seg}}(c) =
\begin{cases}
\text{error} & \text{if method not found or call fails} \
c & \text{if call returns undefined} \
result & \text{otherwise}
\end{cases}
]

(You can package “error” as an exception in the actual implementation.)

### 1.4 Meaning of an action (chain)

A `ParaAction` is a list of segments:

```ts
segments: [s₁, s₂, …, sₙ]
```

Its denotation is **function composition** over `Ctx`:

[
⟦action⟧_{\text{act}} : Ctx \rightharpoonup Ctx
]

Defined as:

[
⟦action⟧*{\text{act}} = ⟦s_n⟧*{\text{seg}} \circ \dots \circ ⟦s_2⟧*{\text{seg}} \circ ⟦s_1⟧*{\text{seg}}
]

So for a given `initialContext c₀`:

* `c₁ = ⟦s₁⟧seg(c₀)`
* `c₂ = ⟦s₂⟧seg(c₁)`
* …
* `cₙ = ⟦sₙ⟧seg(cₙ₋₁)`

### 1.5 Meaning of an action *list*

Let an attribute parse to `actions: ParaAction[]`:

```ts
[ A₁, A₂, …, Aₖ ]
```

Each action is evaluated independently from the same root:

[
⟦A_i⟧_{\text{act}} : Ctx \rightharpoonup Ctx
]

Given `initialContext c₀`, execution is:

* For each `i = 1..k`, compute:

  [
  ⟦A_i⟧_{\text{act}}(c_0)
  ]

* You **do not** feed `⟦A₁⟧(c₀)` into `⟦A₂⟧`; they all share the same root.

So denotationally, a whole attribute is something like:

[
⟦attribute⟧ : Ctx \rightharpoonup Ctx^k
]

…but in practice you ignore the final contexts and only care about side effects.

---

## 2. Operational semantics (big-step)

Now: instead of “what it means,” how does it **run**?

Let’s use a simple big-step “evaluation” judgment:

* `(ctx, action) ⇓ ctx'` — “running `action` from `ctx` yields `ctx'`”
* `(ctx, segment) ⇓ ctx'` — same but for a single segment

We’ll ignore host exceptions and treat “failure” as an implicit error.

### 2.1 Segment evaluation

Rule SEGMENT:

> If `method = ctx[segment.methodName]` is a function, and `result = method(ctx, args)` (with args converted), then:
>
> * if `result` is `undefined`, the context stays the same;
> * else the context becomes `result`.

In rule form (informally):

```text
SEGMENT-UNUSED-RESULT
  method = ctx[segment.methodName]
  typeof method === "function"
  jsArgs = map(⟦·⟧val, segment.args)
  result = method.apply(ctx, jsArgs)
  result === undefined
-------------------------------
  (ctx, segment) ⇓ ctx


SEGMENT-RESULT
  method = ctx[segment.methodName]
  typeof method === "function"
  jsArgs = map(⟦·⟧val, segment.args)
  result = method.apply(ctx, jsArgs)
  result !== undefined
-------------------------------
  (ctx, segment) ⇓ result
```

If `typeof method !== "function"`, we don’t have a rule → it’s an error/exception.

### 2.2 Chain evaluation

Given `segments = [s₁, …, sₙ]`:

Base case (one segment):

```text
SEG-ONE
  (ctx₀, s₁) ⇓ ctx₁
------------------------
  (ctx₀, [s₁]) ⇓ ctx₁
```

Inductive step:

```text
SEG-CONS
  (ctx₀, s₁) ⇓ ctx₁
  (ctx₁, [s₂, …, sₙ]) ⇓ ctxₙ
-----------------------------
  (ctx₀, [s₁, …, sₙ]) ⇓ ctxₙ
```

This is exactly what your implementation does with a loop.

### 2.3 Action list operational semantics

Given `[A₁, …, Aₖ]` and `ctx₀`:

* For each `i`, we evaluate `(ctx₀, Aᵢ) ⇓ ctxᵢ`.
* There is no “combined” context across actions – they’re independent.

In judgment form you might write:

```text
LIST
  ∀i. (ctx₀, Aᵢ) ⇓ ctxᵢ
-------------------------------
  (ctx₀, [A₁, …, Aₖ]) ⇓ [ctx₁, …, ctxₖ]
```

This gives a fully precise operational view.

---

## 3. Relationship to regular tree grammars / tree transducers

### 3.1 Regular tree languages

A **regular tree grammar** describes sets of trees the way regexes describe sets of strings.

Your **syntax** (EBNF) is essentially a **regular tree grammar** over the AST:

* A `ParaAction` is a finite ordered tree:

  * root node “Action”
  * child “segments” list
  * each segment is a node with methodName + args
* Each `ParaValue` is a leaf node tagged by `kind`.

There’s no recursion in the AST definition that produces infinite trees; the grammar ensures:

* all trees are finite
* the structure is regular (no higher-order binding, no dependent types, etc.)

So the *set of all valid ParaActions programs* is a **regular tree language**.

### 3.2 Tree transducers

Your evaluator is basically a **top-down tree transducer** from:

* input: the AST tree
* plus: an initial host context
* output: a new host context (or an error)

Each `CallSegment` node transforms the context based on its children (method name, args). You walk the list of segments in order → effectively a simple top-down pass.

Compare to a typical tree transducer:

* Input: syntax tree
* Rules: when I see node X, transform it to Y, maybe recurse into children
* Output: another tree / value

ParaActions:

* Input: the AST for an action
* Rules: for each segment, call a corresponding method
* Output: final context (or side effects on host)

So it fits very nicely into the **regular tree grammar + simple tree transducer** pattern, and very intentionally *not* into the “arbitrary computation over arbitrary graphs” pattern.

---

## 4. Proof sketch that ParaActions is *not* Turing complete

We don’t need a heavy proof; a tight sketch is enough.

### 4.1 High-level strategy

To show a language is *not* Turing complete, it’s enough to show:

* Every program’s evaluation **always halts** (i.e. it’s total)
  and/or
* It can be simulated by a known non–Turing-complete model (like regular languages / finite automata on trees)

### 4.2 Bound on evaluation length

For any parsed program, you can compute:

* `Nsegments` = total number of `CallSegment`s across all actions
* `Nvals` = total number of `ParaValue`s

Evaluation algorithm:

* For each action:

  * For each segment:

    * Lookup method (O(1) conceptual)
    * Convert its arguments (iterate over those args)
    * Call method once

There are **no**:

* loops inside the DSL
* recursion in the DSL
* operations that create *new* DSL code to evaluate
* constructs that re-enter the evaluator in a feedback loop

So worst-case number of evaluation steps is **linear in AST size**:

[
\text{steps} \leq c \cdot Nsegments
]

for some constant `c` (bounded host call cost).

This is fundamentally incompatible with Turing completeness, where some programs may not terminate.

### 4.3 No unbounded memory

Turing completeness needs some form of **unbounded memory** (tape, stack, heap, etc.). The DSL itself has none:

* No variables
* No mutable DSL-level state
* No ability to write new DSL expressions
* No recursion / call stack in the language

All “state” lives in the host API and is opaque to the DSL semantics.

So as a standalone language, ParaActions cannot build the arbitrary state machines needed to encode a Turing machine. It’s basically a **finite evaluator over a finite data structure**.

### 4.4 Relation to regular tree transducers

Regular tree transducers are known to be **strictly less powerful** than Turing machines. They:

* operate over finite trees
* terminate once they’ve visited the finite structure
* cannot simulate unbounded tape or recursion

Since your evaluator can be modeled as such a transducer, it inherits this limitation.

---

## TL;DR summary

* **Denotational semantics:**
  Each action is a pure function `Ctx → Ctx` (modulo host effects), defined by composing segment functions and value interpretation.

* **Operational semantics:**
  Big-step rules evaluate each segment in sequence; an action list evaluates each action from the same root context.

* **Regular tree viewpoint:**
  The set of valid ParaActions programs is a regular tree language; evaluation is a simple tree transducer over a finite AST.

* **Not Turing complete:**

  * Every program’s evaluation is bounded by AST size → always halts.
  * No loops, recursion, or DSL-level state.
  * It fits into a non–Turing-complete model.

Below is a clean, formal **Spec Appendix** written in the tone and structure used in technical RFCs, research submissions, or standards documents. It is concise, rigorous, and directly aligned with the semantics you’ve now defined for ParaActions.

You can paste this directly into a whitepaper, Tools Competition submission, or technical spec.

---

# **Appendix A — Formal Semantics of the ParaActions DSL**

This appendix provides a precise description of the formal semantics of the ParaActions domain-specific language used in ParaCharts. It summarizes the denotational and operational semantics, the syntactic class of the language, and its computational properties.

---

## **A.1 Overview**

ParaActions is a declarative action language for expressing chart interaction behavior in scroll-driven or event-driven contexts.
A ParaActions program consists of one or more **actions**, each of which is a finite **chain of method calls** executed on a host object (typically a chart API instance).

The language is designed to be:

* **Total:** evaluation always terminates for all well-formed programs.
* **Functional:** programs contain no mutation, variables, loops, or recursion.
* **Finite-tree structured:** all programs parse to finite ordered trees.

As a result, the language has predictable performance characteristics and is amenable to static analysis.

---

## **A.2 Abstract Syntax**

A simplified abstract syntax is defined as follows:

```
Program      ::= Action*
Action       ::= Segment+
Segment      ::= MethodName ArgumentList?
ArgumentList ::= "(" Value* ")" | "::" Value("," Value)*
Value        ::= String | Number | Boolean | Null | Identifier
```

Each `Action` consists of one or more `Segment`s, and each `Segment` references a method name and a finite list of argument values. Identifiers denote unquoted string values.

Whitespace and semicolon separators denote boundaries between independent actions.

---

## **A.3 Denotational Semantics**

Let:

* `Ctx` be the set of possible host contexts (e.g., chart API objects).
* `Val` be the set of runtime values corresponding to DSL values.

### **A.3.1 Value Interpretation**

Each DSL value `v` maps to a JavaScript-like value:

```
⟦v⟧val : Value → Val
```

Identifiers evaluate to plain strings.

### **A.3.2 Segment Interpretation**

Each segment denotes a partial function over contexts:

```
⟦segment⟧seg : Ctx ⇀ Ctx
```

Given context `c` and segment `(methodName, args)`:

1. Look up `method = c[methodName]`.
2. If not a function, evaluation fails.
3. Convert argument list via `⟦·⟧val`.
4. Execute `result = method.apply(c, args)`.
5. If `result` is `undefined`, return `c`; else return `result`.

### **A.3.3 Action Interpretation**

An action is interpreted as the composition of its segments:

```
⟦[s₁, …, sₙ]⟧act = ⟦sₙ⟧seg ∘ … ∘ ⟦s₁⟧seg
```

Thus for a given starting context `c₀`, evaluation proceeds sequentially along the segment chain.

### **A.3.4 Action List Interpretation**

For an attribute containing actions `[A₁, …, Aₖ]`, the semantics evaluate each independently on the same root context:

```
⟦Aᵢ⟧act(c₀) for i = 1..k
```

There is no context flow between top-level actions.

---

## **A.4 Operational Semantics**

We define a big-step evaluation relation:

```
(ctx, action) ⇓ ctx'
```

### **A.4.1 Segment Evaluation**

```
SEGMENT
  method = ctx[segment.name]
  jsArgs = map(⟦·⟧val, segment.args)
  result = method.apply(ctx, jsArgs)
  result === undefined
-----------------------------------
(ctx, segment) ⇓ ctx

SEGMENT-RESULT
  method = ctx[segment.name]
  jsArgs = map(⟦·⟧val, segment.args)
  result = method.apply(ctx, jsArgs)
  result !== undefined
-----------------------------------
(ctx, segment) ⇓ result
```

If the method is absent or not a function, evaluation fails.

### **A.4.2 Action Evaluation**

```
ACTION-ONE
  (ctx₀, s₁) ⇓ ctx₁
-------------------------
  (ctx₀, [s₁]) ⇓ ctx₁
```

```
ACTION-MORE
  (ctx₀, s₁) ⇓ ctx₁
  (ctx₁, [s₂..sₙ]) ⇓ ctxₙ
-------------------------
  (ctx₀, [s₁..sₙ]) ⇓ ctxₙ
```

### **A.4.3 Action List Evaluation**

```
ALL-ACTIONS
  ∀i. (ctx₀, Aᵢ) ⇓ ctxᵢ
--------------------------------
(ctx₀, [A₁..Aₖ]) ⇓ [ctx₁..ctxₖ]
```

Only side effects from host method calls persist.

---

## **A.5 Syntactic Class**

The ParaActions grammar defines a **regular tree language**:

* All programs form finite ordered terms over a fixed signature.
* The grammar is non-recursive except for list production rules.
* No productions can generate infinite trees.

This places ParaActions below context-free languages in expressive complexity.

---

## **A.6 Computational Properties**

### **A.6.1 Totality**

All programs are finite trees of finite depth.
Evaluation consists of a single left-to-right traversal of a bounded list of segments.

Thus:

* Evaluation always terminates.
* Runtime is O(n) in the size of the AST.

### **A.6.2 Absence of Unbounded Computation**

ParaActions does not include:

* Loops
* Recursion
* Mutable variables
* User-defined functions
* Constructs enabling unbounded growth

Therefore it cannot express arbitrary partial recursive functions.

### **A.6.3 Expressive Power**

The evaluation function is equivalent to a **top-down tree transducer**, a known non–Turing-complete model.
Each segment is a local transformation applied in a fixed order to the host context.

---

## **A.7 Non–Turing-Completeness**

ParaActions is not Turing complete due to:

1. **No unbounded memory:**
   The language has no variables or modifiable storage.

2. **No unbounded control flow:**
   The language contains no recursion or looping constructs.

3. **Finite program size:**
   All ASTs are finite; segments cannot generate new segments.

4. **Guaranteed halting:**
   Each program evaluates in a number of steps linear in its AST size.

Thus ParaActions is a **total functional language over finite trees** and cannot simulate Turing machines.

---

## **A.8 Summary**

ParaActions is a mathematically well-defined DSL with:

* deterministic evaluation,
* strict safety guarantees,
* predictable runtime cost, and
* suitability for embedding in interactive systems such as scrollytelling engines.

Its semantics make it ideal for UI logic, animation control, and controlled host interaction, while ensuring the language cannot be used to express unbounded or non-terminating computation.

---

Here is a **clear, non-technical, executive-friendly version** of the appendix.
It keeps the key ideas but removes jargon, proofs, and mathematical notation.

This is suitable for:

* product documentation
* grant submissions (Tools Competition, NSF, etc.)
* investor / reviewer audiences
* UX / design-oriented readers
* onboarding engineers

---

# **Appendix B — How the ParaActions DSL Works (Plain English Edition)**

This appendix explains how the ParaActions language behaves internally, without assuming any background in computer science or programming language theory.

---

## **B.1 What ParaActions Is**

ParaActions is a small language used to tell a chart **what to do** during interactive storytelling (scrollytelling).
It is not a general-purpose programming language. Instead, it provides a **simple, safe, and predictable** way to run chart actions when the user scrolls, clicks, or triggers other events.

Think of it like a “command sheet” for charts.

Example:

```
getSeries::Revenue.getPoint::7.highlight
```

reads as:

* select the “Revenue” series
* choose point 7
* highlight it

Multiple commands can appear in the same attribute, separated by spaces or semicolons.

---

## **B.2 What Happens When an Action Runs**

When a ParaActions command runs, the interpreter walks through it **step by step**, always in order:

1. Start from the chart’s main API object.
2. Call the first command (“getSeries”).
3. Take the result and call the next command (“getPoint”).
4. Take that result and call the next command (“highlight”).

If a command returns nothing, the interpreter simply continues using the previous object.

Each action is a **simple chain**, and each chain always runs from start to finish.

---

## **B.3 Multiple Actions Run Separately**

If you write:

```
highlight dimOthers reset
```

these are **three separate actions**.
They do *not* feed into one another.
Each one starts fresh from the chart’s root API.

This keeps behavior predictable and prevents accidental interactions between commands.

---

## **B.4 Why ParaActions Is Safe and Predictable**

ParaActions is intentionally designed so that:

* Every command is finite.
* There are no loops or “run forever” constructs.
* There are no user-defined variables to store state.
* There is no way to call a command that generates new commands.
* The entire program is always a **finite list of simple steps**.

Because of this:

* Every action **always finishes**.
* The time it takes to run is strictly limited.
* Performance is consistent, even when attached to scroll events.
* Authors cannot create infinite loops or runaway computations.

This makes ParaActions ideal for interactive narratives, where stability matters more than computational power.

---

## **B.5 What Happens When There’s an Error**

ParaActions distinguishes between two kinds of errors:

### 1. **Parse Errors**

These occur when the text is malformed:

```
getSeries::(Revenue).highlight   // invalid syntax
```

The parser will detect errors early and report:

* the exact location
* what went wrong
* the raw text that failed

### 2. **Runtime Errors**

These occur if the action refers to a method that doesn't exist on the chart:

```
getSeries::Retail.flashRed   // if no "flashRed" method exists
```

These errors are surfaced to the host system (e.g., Scrollyteller) with clear messages.

Both kinds of errors are **never silent**.

---

## **B.6 Why ParaActions Is Not a Full Programming Language (On Purpose)**

ParaActions deliberately avoids features of full programming languages such as:

* variables
* loops
* recursion
* functions
* complex data structures

This is not a limitation; it is a design **choice**.

It ensures:

* Authors cannot create infinite loops
* All actions run in constant, predictable time
* The language stays small, explainable, and safe
* Non-developers can author interactions without fear

Instead of “Turing completeness,” ParaActions emphasizes **clarity**, **safety**, and **immediate usefulness**.

---

## **B.7 A Different Way to Think About ParaActions**

A helpful analogy:

> ParaActions is like a recipe with a fixed set of steps.
> You can call ingredients (series), work on specific items (points), and apply techniques (highlight), but you can’t rewrite the cookbook while cooking.

Everything is:

* finite
* ordered
* deterministic
* easy to inspect
* easy to debug

This is why ParaActions is such a good fit for scrollytelling: the visual narrative stays stable, legible, and under author control.

---

## **B.8 Summary**

* ParaActions describes **what** to do to a chart, step by step.
* Each action is a simple chain of method calls.
* Multiple actions are evaluated independently.
* Every program is finite and guaranteed to finish.
* Errors are reported clearly and early.
* The design prioritizes safety and predictability over computational power.

ParaActions is not a general programming language — it’s a **storytelling language for graphs**, engineered for clarity and reliability.

