_As produced by ChatGPT 5.1._

# ParaCharts DSL Technical Grammar and Schema (Canonical v1)

This document defines a **formal grammar** and **structural schema** for the ParaCharts
action DSL as implemented in the canonical `paraactions.ts` file.

This version:
- Does **not** support `when` blocks or conditionals.
- Uses **positional arguments only** (no named args).
- Represents actions as **chains of method-call segments**.

For authoring guidance, see the **Authoring Guide** document.

---

## 1. High-level model

A DSL attribute string is parsed into a `ParaActionList`:

- `actions`: an array of `ParaAction` nodes (each is one chain / expression).
- `errors`: an array of parse errors (if any).

Each **ParaAction** represents:

- One or more **CallSegments** (method + positional arguments), forming a chain:
  - `foo()`
  - `getSeries('Revenue').getPoint(7).focus()`

---

## 2. EBNF Grammar

The grammar is expressed in EBNF-inspired notation. It approximates the behavior of the
actual string parser (which uses a top-level splitter + segment parser).

### 2.1 Tokens

```ebnf
Letter          = "A".."Z" | "a".."z" | "_" ;
Digit           = "0".."9" ;
IdentifierChar  = Letter | Digit | "_" ;

Identifier      = Letter , { IdentifierChar } ;

NumberLiteral   = Digit , { Digit } , [ "." , Digit , { Digit } ] ;

BooleanLiteral  = "true" | "false" ;
NullLiteral     = "null" ;

StringLiteral   = "'" , { Character - "'" } , "'"
                | "\"" , { Character - "\"" } , "\"" ;

Character       = ? any Unicode scalar value ? ;
Whitespace      = " " | "\t" ;
Newline         = "\r\n" | "\n" ;
Semicolon       = ";" ;
Dot             = "." ;
Comma           = "," ;
LParen          = "(" ;
RParen          = ")" ;
```

> Note: In practice, the parser treats **any token that is not recognized as a string,
> boolean, number, or `null`** as an `Identifier` value.

### 2.2 Top-level structure

```ebnf
Program         = { ActionExpression , [ Separator ] } ;

Separator       = Newline
                | Semicolon
                | Whitespace ;
```

At the **top level**, any combination of newlines, semicolons, and whitespace separates
action expressions, as long as the parser is **not inside parentheses or quotes**.

### 2.3 Action expressions and chains

```ebnf
ActionExpression
                = ActionChain ;

ActionChain     = MethodCallSegment , { Dot , MethodCallSegment } ;
```

### 2.4 Method-call segments

A `MethodCallSegment` is a method name followed by an optional argument list. The
implementation logic is:

- Find the first `(`.
- If none: the whole segment (trimmed) is the method name, with **no args**.
- If found:
  - The substring before `(` is the method name.
  - The substring between `(` and the last `)` is parsed as `ArgumentList`.

EBNF form:

```ebnf
MethodCallSegment
                = Identifier , [ Arguments ] ;

Arguments       = LParen , [ ArgumentList ] , RParen ;

ArgumentList    = Value , { Comma , Value } ;
```

### 2.5 Values

Values are parsed by `parseValue` in the implementation. Conceptually:

```ebnf
Value           = StringLiteral
                | BooleanLiteral
                | NullLiteral
                | NumberLiteral
                | Identifier ;
```

Behavior:

- Leading quote (`'` or `"`) → `StringLiteral`.
- Exact `true`/`false` → `BooleanLiteral`.
- Exact `null` → `NullLiteral`.
- A string that can be parsed as a number via `Number(...)` (and is not `NaN`) → `NumberLiteral`.
- Anything else → `Identifier`.

---

## 3. AST Schema (TypeScript-style)

These interfaces are distilled from the canonical `paraactions.ts` file.

### 3.1 Values

```ts
export type ParaValueKind =
  | 'string'
  | 'number'
  | 'boolean'
  | 'null'
  | 'identifier';

export interface ParaValue {
  kind: ParaValueKind;
  value: string | number | boolean | null;
}
```

### 3.2 Call segments

```ts
export interface CallSegment {
  methodName: string;
  args: ParaValue[];
}
```

### 3.3 Actions and action lists

```ts
export interface ParaAction {
  kind: 'action';
  segments: CallSegment[]; // length >= 1
  raw?: string;            // original string for this action expression
}

export interface ParseError {
  message: string;
  line: number;  // 1-based
  column: number; // 1-based
  raw: string;   // original full input string
}

export interface ParaActionList {
  actions: ParaAction[];
  errors: ParseError[];
}
```

---

## 4. JSON Schema

The JSON Schema below describes the structure of `ParaActionList` and its nested nodes.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ParaCharts DSL AST (Canonical v1)",
  "type": "object",
  "required": ["actions", "errors"],
  "properties": {
    "actions": {
      "type": "array",
      "items": { "$ref": "#/definitions/ParaAction" }
    },
    "errors": {
      "type": "array",
      "items": { "$ref": "#/definitions/ParseError" }
    }
  },
  "additionalProperties": false,
  "definitions": {
    "ParaValueKind": {
      "type": "string",
      "enum": ["string", "number", "boolean", "null", "identifier"]
    },
    "ParaValue": {
      "type": "object",
      "required": ["kind", "value"],
      "properties": {
        "kind": { "$ref": "#/definitions/ParaValueKind" },
        "value": {
          "type": ["string", "number", "boolean", "null"]
        }
      },
      "additionalProperties": false
    },
    "CallSegment": {
      "type": "object",
      "required": ["methodName", "args"],
      "properties": {
        "methodName": { "type": "string" },
        "args": {
          "type": "array",
          "items": { "$ref": "#/definitions/ParaValue" }
        }
      },
      "additionalProperties": false
    },
    "ParaAction": {
      "type": "object",
      "required": ["kind", "segments"],
      "properties": {
        "kind": {
          "type": "string",
          "const": "action"
        },
        "segments": {
          "type": "array",
          "minItems": 1,
          "items": { "$ref": "#/definitions/CallSegment" }
        },
        "raw": {
          "type": "string"
        }
      },
      "additionalProperties": false
    },
    "ParseError": {
      "type": "object",
      "required": ["message", "line", "column", "raw"],
      "properties": {
        "message": { "type": "string" },
        "line": { "type": "integer", "minimum": 1 },
        "column": { "type": "integer", "minimum": 1 },
        "raw": { "type": "string" }
      },
      "additionalProperties": false
    }
  }
}
```

The same JSON Schema is also available in a machine-readable file:
- `paraactions-ast-schema-canonical.json`

---

## 5. Examples

### 5.1 Single simple action

**Source:**

```text
highlightSeries(revenue, 2, true)
```

**AST (conceptual):**

```json
{
  "actions": [
    {
      "kind": "action",
      "raw": "highlightSeries(revenue, 2, true)",
      "segments": [
        {
          "methodName": "highlightSeries",
          "args": [
            { "kind": "identifier", "value": "revenue" },
            { "kind": "number", "value": 2 },
            { "kind": "boolean", "value": true }
          ]
        }
      ]
    }
  ],
  "errors": []
}
```

### 5.2 Chained call

**Source:**

```text
getSeries(\"Revenue\").getPoint(7).focus()
```

**AST:**

```json
{
  "actions": [
    {
      "kind": "action",
      "raw": "getSeries(\"Revenue\").getPoint(7).focus()",
      "segments": [
        {
          "methodName": "getSeries",
          "args": [
            { "kind": "string", "value": "Revenue" }
          ]
        },
        {
          "methodName": "getPoint",
          "args": [
            { "kind": "number", "value": 7 }
          ]
        },
        {
          "methodName": "focus",
          "args": []
        }
      ]
    }
  ],
  "errors": []
}
```

### 5.3 Multiple actions in one attribute

**Source:**

```text
highlightSeries(revenue, 2, true) setAnnotation('peak-note', true);
resetHighlight()
```

**AST:**

```json
{
  "actions": [
    {
      "kind": "action",
      "raw": "highlightSeries(revenue, 2, true)",
      "segments": [
        {
          "methodName": "highlightSeries",
          "args": [
            { "kind": "identifier", "value": "revenue" },
            { "kind": "number", "value": 2 },
            { "kind": "boolean", "value": true }
          ]
        }
      ]
    },
    {
      "kind": "action",
      "raw": "setAnnotation('peak-note', true)",
      "segments": [
        {
          "methodName": "setAnnotation",
          "args": [
            { "kind": "string", "value": "peak-note" },
            { "kind": "boolean", "value": true }
          ]
        }
      ]
    },
    {
      "kind": "action",
      "raw": "resetHighlight()",
      "segments": [
        {
          "methodName": "resetHighlight",
          "args": []
        }
      ]
    }
  ],
  "errors": []
}
```

---

## 6. Summary

- This grammar and schema describe the **canonical v1 ParaCharts DSL**: positional arguments
  only, no control structures.
- Each top-level expression is parsed into a `ParaAction`, consisting of one or more
  `CallSegment` nodes.
- Each `CallSegment` carries a method name and an ordered list of `ParaValue` arguments.
