# Templum Messages (TM)
## Semantic Templates, Formatting, Localization, and Presentation Roles

**Status:** Draft specification v0.4  
**Initial implementation:** ParaCharts  
**Potential consumers:** ParaCharts, Parasol, ParaSmith, JIM-based applications, and independent external applications  
**Standards:** Unicode MessageFormat 2 (MF2), Unicode CLDR and LDML, ECMAScript Internationalization API (ECMA-402), BCP 47

---

# Part I. Overview and architecture

## 1. Overview

Templum Messages (TM) is a proposed declarative messaging, value-formatting, localization, and structured-content system based on Unicode MessageFormat 2.

TM shall provide:

- Standardized variable substitution.
- Typed semantic value formatting.
- Numerical precision and rounding.
- Temporal formatting.
- Localized strings and terminology.
- Localized semantic names.
- Localized messages and conditional variants.
- Reusable parameterized messages.
- Lightweight Markdown-derived presentation syntax.
- Compact structural delimiters for single-line authoring.
- Host-defined semantic presentation roles.
- Value-sensitive role resolution.
- Explicit and contextually resolved icons.
- Renderer-independent structured output.
- Public APIs for internal and external consumers.

TM is intended to be reusable infrastructure, independent of any particular application, graphic type, subject domain, semantic data model, or rendering technology.

ParaCharts shall be the initial consumer of TM through a feature called **Semantic Templates**, initially applied to popup and tooltip customization.

Subsequent applications shall include axis labels, legends, datapoint labels, annotations, descriptions, narrative tours, and external publishing interfaces.

The underlying formatting, localization, and role-resolution mechanisms shall also be usable independently of particular chart components.

### 1.1 Illustrative example

A simple TM template:

```text
# {$seriesName}
[.caption [@calendar] {$date :tm:date skeleton=yMMMM}]

[.primary-value {$revenue :currency currency=USD}]
[.change [@auto] {$annualChange :percent signDisplay=always}]

**{|label.unitsSold| :tm:msg}:** {$units :integer}
**{|label.marketShare| :tm:msg}:** {$marketShare :percent maximumFractionDigits=1}

[.source {$source}]
```

This template identifies:

- The series name as the structural heading.
- The date as contextual information, accompanied by a calendar icon.
- Revenue as the primary value.
- Annual change as a value-sensitive semantic role.
- Supporting values with localized labels.
- Source attribution.

A financial application might render the primary value prominently and use green text with an upward arrow for a favorable increase.

A different application might interpret the same roles differently.

The template does not prescribe colors, font sizes, icon graphics, or other concrete presentation properties.

### 1.2 Compact authoring

The same mechanisms may be used in a single-line template.

```text
# {$seriesName},,[.caption {$category}],,,[.primary-value {$value :number maximumFractionDigits=2}],,[.change [@auto] {$change :percent}]
```

TM shall support both compact and multiline authoring.

## 2. Naming and architectural ownership

### 2.1 Templum Messages

The name Templum Messages recognizes and continues the naming of Simon's existing Templum templating library.

The relationship between the two libraries shall be determined after reviewing the existing Templum implementation.

Potential approaches include:

- Extending Templum directly.
- Implementing TM as a companion library.
- Sharing parsing, compilation, or rendering infrastructure.
- Maintaining separate implementations with compatible conventions.

This specification does not presume that Templum's existing architecture is suitable for every TM requirement.

### 2.2 Namespace

TM-defined MF2 functions and markup identifiers shall use the namespace `tm`.

Examples:

```text
{$date :tm:date skeleton=yMMM}
{|label.revenue| :tm:msg}
{$entity :tm:name variant=short}
{#tm:h1}Heading{/tm:h1}
{#tm:strong}Important{/tm:strong}
{#tm:span role=primary-value}{$value}{/tm:span}
{#tm:icon name=calendar /}
{#tm:br /}
```

The namespace shall not be specific to ParaCharts or JIM.

Standardized MF2 functions shall retain their standard, unqualified identifiers.

```text
{$value :number}
{$count :integer}
{$amount :currency currency=USD}
{$ratio :percent}
{$date :date}
```

TM shall not introduce namespaced equivalents of standardized functions unless additional behavior requires an extension.

### 2.3 Architectural responsibilities

| Technology | Responsibility |
|---|---|
| Unicode MF2 | Standard message syntax, evaluation, selection, and formatting conventions |
| Templum | Existing templating infrastructure |
| Templum Messages | Formatting, localization, message resolution, structural authoring, role and icon mechanisms, structured content |
| JIM | Semantic information, bindings, and graphic structure |
| ParaCharts | Chart-specific semantic vocabulary, context resolution, and presentation |
| Parasol | Graphic-specific and domain-specific semantic vocabularies, context resolution, and presentation |
| ParaActions | Actions and behaviors |
| ParaSmith | Authoring and editing |
| Presentation modes and styles | Concrete visual and multimodal presentation |

TM shall not depend on ParaCharts, Parasol, or JIM.

These applications may depend on TM.

JIM may eventually provide conventions for associating TM messages with semantic objects, but TM shall remain independently usable.

### 2.4 Semantic Templates

Semantic Templates is the ParaCharts feature through which authors and applications customize the expression of chart information using TM.

TM itself shall not contain intrinsic knowledge of series, datapoints, axes, trend segments, or other chart-specific entities.

Such information shall be supplied through documented semantic contexts.

## 3. Motivation

Semantically structured applications have access to information that is not ordinarily exposed through conventional labels, tooltips, and textual interfaces.

Authors should be able to determine:

- Which information is presented.
- How values are formatted.
- How information is organized.
- Which terminology is used.
- In which language information is expressed.
- Which information has particular significance.
- How presentation responds to the actual values being expressed.
- How its expression varies across contexts and modalities.

These capabilities should not require authors to write JavaScript, manipulate DOM elements, or modify application rendering code.

### 3.1 Initial ParaCharts use cases

An author might want to:

- Display revenue as currency.
- Round a measurement to two decimal places.
- Use a compact date on an axis and a complete date in a popup.
- Give a datapoint value greater prominence than its associated heading.
- Display supplementary metadata not represented by plotted dimensions.
- Automatically distinguish increases and decreases.
- Highlight measurements exceeding a clinically relevant threshold.
- Include meaningful icons.
- Select different visual and spoken representations.
- Translate a chart without recreating its semantic structure.
- Apply consistent terminology across a collection of graphics.
- Retrieve consistently formatted information from an external application.

### 3.2 Multilingual graphics

Conventional graphics publishing frequently requires separate assets for each language.

Semantically structured graphics offer an alternative: a single graphic accompanied by multiple language resource bundles.

The dataset, semantic structure, graphical relationships, navigation model, and interaction behaviors may remain unchanged while the presentation changes language.

This architecture is particularly relevant to educational publishing, multilingual learning, accessibility, scientific publishing, and international enterprise applications.

### 3.3 Context-sensitive presentation

A single semantic value may have different significance in different contexts.

An increase in revenue, an increase in mortality, and an increase in atmospheric pressure are mathematically similar relationships but may warrant different presentations.

TM shall enable applications to resolve these distinctions without requiring TM itself to understand their domain-specific significance.

## 4. Design principles

### 4.1 Standards-based

TM shall build upon MF2 rather than introduce a competing message-formatting language.

Established formatting conventions shall be reused wherever practical.

Extensions shall address capabilities not adequately provided by the underlying standards.

### 4.2 Declarative

Templates shall describe the expression of information rather than execute arbitrary application logic.

Templates must be serializable, inspectable, validated, and safely exchanged.

### 4.3 Product-independent

TM shall operate on supplied values, resources, semantic references, and resolution contexts without requiring knowledge of their originating application.

### 4.4 Semantic

Applications should expose meaningful semantic information rather than implementation-specific object paths or rendering objects.

### 4.5 Modality-independent

Formatted content shall not be intrinsically tied to HTML, SVG, Canvas, speech, braille, or another presentation technology.

### 4.6 Non-destructive

Formatting, localization, and role resolution shall not modify underlying semantic data.

Rounding, translation, abbreviation, styling, and unit presentation affect the expression of information, not its identity or value.

### 4.7 Approachable

Common templates should be easy to author manually.

Compact syntax should be visually parseable by humans as well as machines.

### 4.8 Localizable by design

Localization shall be incorporated into the foundational architecture.

Authors should not be required to embed source-language strings directly into templates.

### 4.9 Consistent

Internal and external consumers shall use the same underlying formatting, localization, and resolution infrastructure.

### 4.10 Independently inspectable

Author-selected formatting must not prevent users from inspecting legitimately available underlying semantic information.

### 4.11 Extensible without vocabulary mandates

TM shall define mechanisms for assigning and resolving semantic presentation roles and icons.

TM shall not mandate a universal vocabulary of roles, role states, icons, or presentation properties.

### 4.12 Separation of structure and presentation

Structural hierarchy shall remain distinct from visual prominence.

Heading levels shall represent content organization rather than serve as substitutes for arbitrary font-size controls.

Semantic presentation roles may communicate additional significance independently of heading structure.

### 4.13 Minimal authoring complexity

TM shall avoid introducing redundant mechanisms where one general mechanism is sufficient.

In particular, TM shall not introduce separate semantic-role and presentation-class systems.

## 5. Architectural overview

TM shall comprise cooperating layers.

| Layer | Responsibility |
|---|---|
| Input and context | Receives typed values, semantic references, configuration, and resolution context |
| Resource resolution | Resolves strings, messages, names, and terminology |
| Semantic Formatting | Determines how individual values are expressed |
| Message compilation | Parses MF2 and TM authoring syntax |
| Message evaluation | Resolves variables, formats values, selects variants, and composes messages |
| Role and icon resolution | Associates evaluated content with host-defined semantic presentation information |
| Structured content | Represents evaluated content independently of a renderer |
| Presentation adapters | Produce visual, textual, auditory, and other representations |

Semantic context resolution shall ordinarily be the responsibility of the consuming application.

TM shall provide the contracts through which resolved values, semantic references, and context-specific resolvers are supplied.

The core library shall not require an instantiated chart, a browser DOM, or unrestricted access to application state.

---

# Part II. Authoring language

## 6. Template formats

Two input formats shall be supported.

| Format identifier | Description |
|---|---|
| `mf2` | Native Unicode MessageFormat 2 syntax |
| `tm` | MF2 with Templum Messages authoring extensions |

Native MF2 syntax shall retain its standardized interpretation.

The TM authoring format shall compile into MF2 using application-defined markup.

Both formats may use registered TM functions and markup extensions when the corresponding extension registry is enabled.

Using the `mf2` format identifier does not imply that a message containing TM-specific functions or markup will execute with its intended semantics in an MF2 implementation lacking those extensions.

### 6.1 Native MF2

```text
{$seriesName}: {$value :number maximumFractionDigits=2}
```

### 6.2 TM

```text
# {$seriesName},,[.primary-value {$value :number maximumFractionDigits=2}]
```

TM adds presentation structure and semantic presentation roles without changing the underlying MF2 variable substitution or formatting syntax.

### 6.3 Explicit format identification

Serialized definitions shall explicitly identify their authoring format.

```json
{
  "format": "tm",
  "version": "1",
  "template": "# {$seriesName},,[.primary-value {$value}]"
}
```

The implementation shall not infer the authoring format heuristically.

### 6.4 Versioning

The following shall be independently identifiable:

- TM authoring-language version.
- MF2 specification revision.
- TM extension-registry version.
- Structured-content representation version.
- Application semantic vocabulary version.

These versions shall not be assumed to evolve together.

## 7. Presentation syntax

### 7.1 Initial vocabulary

| Syntax | Interpretation |
|---|---|
| `# Heading` | Heading level 1 |
| `## Heading` | Heading level 2 |
| `### Heading` | Heading level 3 |
| `**text**` | Strong emphasis |
| `*text*` | Emphasis |
| `,,` | Hard line break |
| `,,,` | Paragraph break |
| Actual newline | Hard line break |
| Actual blank line | Paragraph break |
| `[.role content]` | Semantic presentation role |
| `[.roleA .roleB content]` | Multiple semantic presentation roles |
| `[@name]` | Named icon |
| `[@auto]` | Automatically resolved icon |

Potential subsequent additions include:

- Lists.
- Horizontal dividers.
- Inline code.
- Strikethrough.
- Links.
- Superscript and subscript.

TM shall not initially support arbitrary HTML, embedded images, executable expressions, inline CSS, or arbitrary presentation property assignments.

TM is a restricted Markdown-derived authoring language, not a complete CommonMark implementation.

### 7.2 Heading levels

Heading markers shall be recognized at the beginning of a logical line and must be followed by whitespace.

A logical line may begin:

- At the beginning of a message pattern.
- Following a hard line break.
- Following a paragraph break.

```text
# {$seriesName},,## Supporting information
```

Heading levels shall express relative structural importance rather than absolute font sizes or document-wide heading levels.

Renderers shall determine appropriate typography and accessibility semantics.

A value that is intended to be visually prominent but does not constitute a structural heading should instead receive an appropriate host-defined role.

```text
# {$seriesName}

[.primary-value {$value}]
```

### 7.3 Inline emphasis

Strong emphasis and emphasis may contain literal text and MF2 expressions.

```text
**{$seriesName}** recorded *approximately* {$value :number maximumFractionDigits=1}.
```

Nested emphasis shall be supported where delimiters are properly balanced.

Inline emphasis shall not extend across hard line breaks, paragraph breaks, or heading boundaries in the initial implementation.

Emphasis and semantic roles may be combined.

```text
[.reference **Baseline:** {$baseline}]
```

### 7.4 Hard line breaks

The double comma, `,,`, shall represent a hard line break.

```text
**Series:** {$seriesName},,**Value:** {$value}
```

The double comma was selected because:

- Its low visual profile creates negative space between logical components.
- It makes single-line templates easier to scan.
- It is uncommon in ordinary prose.
- It avoids conflicts with MF2 escape syntax and quoted literal delimiters.
- It requires no additional JSON escaping.
- It is easy to enter using conventional keyboards.

The double comma acts as a visible structural separator without occupying the full height of surrounding text.

A single actual newline within a message pattern shall also represent a hard line break.

### 7.5 Paragraph breaks

The triple comma, `,,,`, shall represent a paragraph or section break.

```text
# {$seriesName},,{$category},,,**Value:** {$value},,**Revenue:** {$revenue}
```

An actual blank line shall have the equivalent interpretation.

Paragraph breaks indicate stronger structural separation than hard line breaks.

The renderer shall determine corresponding visual spacing or auditory pauses.

### 7.6 Compact and multiline equivalence

The following forms shall be equivalent.

Compact:

```text
# {$seriesName},,[.caption {$category}],,,[.primary-value {$value}],,**Revenue:** {$revenue}
```

Multiline:

```text
# {$seriesName}
[.caption {$category}]

[.primary-value {$value}]
**Revenue:** {$revenue}
```

Compact authoring is particularly useful in configuration fields, JSON properties, API arguments, and single-line editors.

Multiline authoring is particularly useful in source files, dedicated template editors, translation workflows, and complex messages.

### 7.7 Delimiter precedence

| Comma sequence | Interpretation |
|---|---|
| `,` | Literal comma |
| `,,` | Hard line break |
| `,,,` | Paragraph break |
| Four or more consecutive commas | Invalid delimiter |

Invalid delimiters shall produce validation diagnostics.

A triple comma shall not be interpreted as a double comma followed by a literal comma.

### 7.8 Whitespace

Authors may include spaces or tabs around structural delimiters.

```text
# {$seriesName} ,, **Value:** {$value}
```

Whitespace immediately adjacent to a structural separator shall be discarded.

Other whitespace within message text shall be preserved.

Platform-specific line endings shall be normalized.

A comma delimiter immediately followed by one physical newline and optional indentation shall produce only the break represented by the comma delimiter.

```text
# {$seriesName},,
**Value:** {$value}
```

Shall produce the same structure as:

```text
# {$seriesName}
**Value:** {$value}
```

Newlines within MF2 expressions, declarations, selectors, or quoted literals shall retain their MF2 interpretation.

### 7.9 Literal presentation delimiters

Native MF2 quoted literal expressions shall provide a mechanism for inserting text that would otherwise be interpreted as TM presentation syntax.

```text
The CSV fragment is {|a,,b|}.
```

Produces:

```text
The CSV fragment is a,,b.
```

Similarly:

```text
Use {|**|} to indicate strong emphasis.
```

```text
The role notation is {|[.role content]|}.
```

Quoted literal expressions shall be treated as opaque by the TM presentation compiler.

### 7.10 Literal substituted content

The contents of substituted values shall never be interpreted as additional TM syntax.

A series name containing the following text:

```text
Company A,,Company B
```

Shall remain a literal name rather than introduce a line break.

The same protection shall apply to:

- Asterisks.
- Hash signs.
- Braces.
- Square brackets.
- Role-like notation.
- Icon-like notation.
- Comma delimiters.
- HTML-like text.
- Localized plain-string resources.

### 7.11 Structural normalization

Structural elements shall be normalized so that combinations of headings and line breaks do not unintentionally create duplicate spacing.

A heading followed by a hard line break ordinarily represents one transition to the following logical line.

A paragraph break following a heading represents explicitly stronger separation.

This behavior shall be consistent across renderers, although concrete spacing may differ.

## 8. Semantic role and icon syntax

### 8.1 Semantic role assignment

A semantic role shall be assigned to content using CSS-inspired dot notation within square brackets.

```text
[.role content]
```

For example:

```text
[.primary-value {$value}]
```

The identifier `primary-value` is illustrative and host-defined.

The role declaration shall not imply any particular styling within TM itself.

### 8.2 Multiple roles

A span may declare multiple roles.

```text
[.primary-value .change {$change :percent}]
```

Role identifiers shall appear at the beginning of the span and shall be separated by whitespace.

TM shall preserve declaration order.

Multiple roles shall be independently resolved.

TM shall not define a presentation cascade or style-conflict resolution system.

### 8.3 Nested roles

Role spans may be nested.

```text
[.summary Revenue: [.primary-value {$revenue}]]
```

The structured output shall preserve nesting.

Role spans may contain:

- Literal text.
- MF2 expressions.
- Emphasis.
- Other role spans.
- Explicit icons.
- Automatically resolved icons.

Role spans shall not extend across hard line breaks or paragraph breaks in the initial authoring format.

Multiline role spans and block-level role assignment may be introduced subsequently if required.

### 8.4 Role position

Role declarations shall occur only at the beginning of a role span.

Position-sensitive role syntax shall not be supported initially.

The following shall not introduce a role declaration:

```text
[{$previousValue} to .change {$currentValue}]
```

TM shall not interpret a dot-prefixed identifier appearing arbitrarily within ordinary message text as a role.

### 8.5 Role and icon identifiers

Initial shorthand identifiers shall be case-sensitive.

A provisional identifier grammar is:

```text
identifier = [A-Za-z_][A-Za-z0-9_-]*
```

Examples:

```text
primary-value
change
trend_down
Q4
```

Role and icon identifiers shall remain independent of the language in which their associated content is expressed.

Host applications may provide localized descriptions of identifiers for authoring and discovery.

### 8.6 Ordinary square brackets

Ordinary square brackets that do not introduce a role or icon construct shall remain literal text.

Within a recognized role span, an unprotected closing square bracket terminates the span.

Literal bracket characters that would otherwise be interpreted structurally shall be represented through MF2 quoted literal expressions.

```text
[.example The notation is {|[a, b]|}.]
```

### 8.7 Explicit icons

A named icon shall be inserted using the following notation:

```text
[@name]
```

For example:

```text
[@calendar] {$date :tm:date skeleton=yMMMM}
```

```text
[@info] {$description}
```

```text
[@warning] {$warningMessage}
```

Icon identifiers shall be logical names.

They shall not directly identify filesystem paths, external URLs, SVG source, icon-font codepoints, or other concrete graphical implementations.

### 8.8 Automatically resolved icons

The reserved identifier `auto` shall request an icon associated with an enclosing semantic role.

```text
[.change [@auto] {$change :percent}]
```

The enclosing role resolver may identify an appropriate icon based on the evaluated content.

The automatic icon shall be resolved after role evaluation.

### 8.9 Unrecognized shorthand

Malformed role and icon constructs shall produce authoring diagnostics.

An ordinary bracketed phrase that does not begin with valid role or icon syntax shall remain ordinary text.

The parser shall distinguish malformed recognized constructs from ordinary bracketed content.

## 9. Compilation into MF2

The TM authoring layer shall compile into native MF2 syntax or its corresponding parsed data model.

TM shall not introduce a second variable substitution, conditional-selection, or pluralization engine.

### 9.1 Markup vocabulary

| TM syntax | Generated MF2 markup |
|---|---|
| `# Heading` | `{#tm:h1}Heading{/tm:h1}` |
| `## Heading` | `{#tm:h2}Heading{/tm:h2}` |
| `### Heading` | `{#tm:h3}Heading{/tm:h3}` |
| `**text**` | `{#tm:strong}text{/tm:strong}` |
| `*text*` | `{#tm:em}text{/tm:em}` |
| `,,` | `{#tm:br /}` |
| `,,,` | `{#tm:pbreak /}` |
| `[.role content]` | `{#tm:span role=role}content{/tm:span}` |
| `[.roleA .roleB content]` | `{#tm:span role=|roleA roleB|}content{/tm:span}` |
| `[@name]` | `{#tm:icon name=name /}` |
| `[@auto]` | `{#tm:icon name=auto /}` |

These markup identifiers use the standardized MF2 markup mechanism.

Their meanings are defined by TM, not by Unicode.

### 9.2 Compilation example

TM source:

```text
# {$seriesName},,[.primary-value {$value}]
```

Compiled MF2:

```text
{#tm:h1}{$seriesName}{/tm:h1}{#tm:br /}{#tm:span role=primary-value}{$value}{/tm:span}
```

A value-sensitive role with an automatic icon:

```text
[.change [@auto] {$change :percent signDisplay=always}]
```

Compiles into:

```text
{#tm:span role=change}{#tm:icon name=auto /} {$change :percent signDisplay=always}{/tm:span}
```

Role and icon resolution shall occur after MF2 evaluation.

### 9.3 Complex MF2 messages

TM shall preserve MF2 declarations, local variables, selectors, and message variants.

```text
.input {$count :number}
.match $count
0   {{# {$seriesName},,[.empty No observations]}}
one {{# {$seriesName},,**Observations:** One}}
*   {{# {$seriesName},,[.primary-value {$count}] observations}}
```

Presentation syntax shall be interpreted within message patterns, including individual variant patterns.

It shall not be interpreted within declaration or selector syntax.

TM shall not alter MF2 selection behavior.

Role resolvers shall only be invoked for content belonging to the selected message variant.

### 9.4 Compilation strategy

The preferred implementation shall operate on the parsed MF2 data model or an equivalent syntax-aware token representation.

The compiler shall:

1. Parse or tokenize source while preserving source locations.
2. Identify message patterns and opaque MF2 expression nodes.
3. Interpret TM presentation syntax within message patterns.
4. Generate corresponding MF2 markup nodes.
5. Validate the resulting structure.
6. Produce a compiled message and associated diagnostics.

The compiler must recognize emphasis and role spans extending across multiple text and expression nodes.

A global string-replacement or regular-expression-only preprocessing pass is insufficient.

### 9.5 Native and generated markup

TM messages may contain native MF2 markup alongside Markdown-derived markup.

Existing native markup shall be preserved.

The compiler shall validate the nesting and structural consistency of recognized TM markup.

Unknown markup shall be handled according to an explicit extension and rendering policy.

An MF2-valid markup sequence is not necessarily a valid TM rich-content structure.

### 9.6 Source preservation

The original authoring template shall remain the editable source of truth.

Compiled messages may be serialized for caching, interchange, inspection, or execution by compatible implementations.

Diagnostics shall refer back to original authoring source locations wherever possible.

---

# Part III. Semantic Formatting

## 10. Typed values

TM shall provide formatting services for typed values independently of complete messages.

Potential value types include:

| Type | Example |
|---|---|
| Number | 1234.567 |
| Integer | 42 |
| Currency | 564.33 USD |
| Proportion | 0.125 |
| Percentage | 12.5% |
| Quantity | 25 micrograms |
| Date | 2026-12-09 |
| Partial date | December 2026 |
| Relative period | Year 3 |
| Duration | Three hours |
| Interval | January–March |
| Name | Carbon dioxide emissions |
| Text | Experimental group |
| List | A, B, and C |
| Ordinal | Third |
| Boolean | True |
| Qualified value | Below detection limit |

Applications may provide additional domain-specific types through controlled extensions.

### 10.1 Value descriptors

Semantic values may include:

- Raw value.
- Semantic type.
- Stable entity or source reference.
- Unit.
- Currency.
- Source precision.
- Measurement precision.
- Qualification or availability status.
- Language.
- Preferred formatting options.
- Application-supplied metadata.

TM shall not require every value to carry all of these properties.

Ordinary primitive values shall remain usable.

### 10.2 Implicit formatting

An unannotated variable may receive formatting appropriate to its supplied type and active formatting policy.

```text
{$value}
```

Applications shall not be required to explicitly annotate every variable when appropriate defaults are available.

Native MF2 behavior shall remain consistent with the selected implementation and its documented value-adaptation mechanisms.

### 10.3 Preservation of typed operands

TM shall retain sufficient association between an evaluated expression and its underlying typed operand to support semantic role resolution.

The formatted string shall not be the only available representation of the value.

For example, an expression that produces `8,4 %` shall retain its association with the underlying numeric proportion.

## 11. Numerical formatting

Numerical formatting should support:

- Minimum and maximum decimal places.
- Minimum and maximum significant digits.
- Integer padding.
- Rounding modes and increments.
- Digit grouping.
- Sign presentation.
- Trailing-zero handling.
- Compact notation.
- Scientific notation.
- Engineering notation.
- Locale-specific separators.
- Locale-specific numbering systems.

### 11.1 Standard MF2 examples

| Expression | Input | Illustrative output |
|---|---:|---|
| `{$value :integer}` | 1234.5678 | 1,235 |
| `{$value :number maximumFractionDigits=2}` | 1234.5678 | 1,234.57 |
| `{$value :number minimumFractionDigits=2 maximumFractionDigits=2}` | 1234.5 | 1,234.50 |
| `{$value :number maximumSignificantDigits=3}` | 1234.5678 | 1,230 |
| `{$change :number signDisplay=always}` | 12.5 | +12.5 |
| `{$value :number useGrouping=never}` | 1234 | 1234 |

### 11.2 Extended numerical formatting

Where desired numerical capabilities are not part of the pinned MF2 specification, TM may expose a namespaced extension backed by `Intl.NumberFormat`.

Provisional examples:

```text
{$value :tm:number notation=compact maximumSignificantDigits=3}
```

```text
{$value :tm:number notation=scientific maximumFractionDigits=2}
```

```text
{$value :tm:number notation=engineering maximumFractionDigits=2}
```

The precise extension contract shall be defined after evaluating available MF2 implementations.

Standard MF2 numerical functionality shall not be unnecessarily reimplemented.

### 11.3 Rounding and precision

TM shall distinguish:

- Source precision.
- Measurement precision.
- Presentation precision.

Formatting shall not modify the underlying value.

Where measurement precision is available, the service should expose sufficient metadata to permit applications to detect misleading presentation precision.

Role resolvers shall have access to underlying values as well as their formatted representations.

## 12. Currency

Currency formatting shall use explicit currency metadata.

```text
{$amount :currency currency=USD}
```

Currency may be supplied dynamically.

```text
{$amount :currency currency=$currency}
```

Fixed currency precision may be specified using the standardized currency formatting option:

```text
{$amount :currency currency=USD fractionDigits=2}
```

Supported representations should include:

- Currency symbols.
- Currency codes.
- Localized currency names.
- Accounting notation.
- Currency-specific precision.
- Explicit precision overrides.

Changing locale shall not change the underlying currency.

Currency formatting shall not perform currency conversion.

An explicit currency option conflicting with authoritative currency metadata should produce a diagnostic.

## 13. Percentages, proportions, and ratios

TM shall distinguish:

- Proportions.
- Percentages.
- Percentage-point differences.
- Relative percentage changes.
- Ratios.
- Fractions.
- Per-mille values.

The standard MF2 `:percent` function scales its numeric operand by 100 for presentation.

```text
{$marketShare :percent maximumFractionDigits=1}
```

An operand of `0.125` produces `12.5%`.

A source value already representing `12.5%` must not inadvertently be multiplied by 100.

Applications shall supply an appropriate operand or semantic descriptor.

Percentage-point changes shall not be conflated with relative percentage changes.

## 14. Quantities and units

Values associated with units should support alternative representations.

| Context | Example |
|---|---|
| Compact visual | 25 µg |
| Expanded visual | 25 micrograms |
| Spoken | 25 micrograms |
| Scientific | 2.5 × 10⁻⁵ g |

TM should use standardized unit formatting where supported.

The MF2 `:unit` function remains a draft capability in the initial reference specification and shall not be assumed to be universally implemented.

A TM adapter may be required for scientific or domain-specific units.

Any unit conversion or scaling shall preserve the physical quantity and identify the resulting unit.

Units must not be converted through arbitrary string substitution.

Unit formatting and dimensional analysis are distinct responsibilities.

## 15. Dates and times

TM should support standardized MF2 temporal formatting, supplemented by Unicode LDML patterns and skeletons.

### 15.1 Standard MF2

```text
{$date :date length=long}
```

```text
{$time :time precision=minute}
```

### 15.2 Explicit LDML patterns

Proposed TM extension:

```text
{$date :tm:date pattern=|MMM yyyy|}
```

An explicit pattern describes the arrangement and presentation of temporal fields.

| Pattern | Illustrative output |
|---|---|
| `yyyy` | 2026 |
| `MMM yyyy` | Dec 2026 |
| `MMMM yyyy` | December 2026 |
| `QQQ yyyy` | Q4 2026 |
| `yyyy-MM-dd` | 2026-12-09 |
| `EEEE` | Wednesday |
| `HH:mm` | 18:05 |

### 15.3 Locale-sensitive skeletons

```text
{$date :tm:date skeleton=yMMM}
```

A skeleton identifies desired temporal fields while allowing their arrangement to follow locale conventions.

This differs from an explicit pattern, which specifies their arrangement.

Skeletons should generally be preferred where presentation should adapt naturally across languages.

### 15.4 Temporal capabilities

The formatting architecture should accommodate:

- Calendar years.
- Quarters.
- Months.
- Weeks.
- Days.
- Times.
- Time zones.
- Date intervals.
- Partial temporal values.
- Relative temporal values.
- Fiscal periods.
- Academic periods.
- Durations.
- Decades.
- Centuries.

Not all of these concepts are covered by standard MF2 or LDML.

Domain-specific temporal values may require additional semantic types.

### 15.5 Partial temporal values

TM shall not invent unavailable temporal components.

A value representing December without a known year must not acquire an arbitrary year merely to obtain a formatted month name.

Likewise:

- Year 1 does not necessarily mean 1 CE.
- Q4 without a specified year should not acquire the current year.
- Fiscal quarters should not be assumed to coincide with calendar quarters.
- A duration of three months should not be treated as a calendar date.

TM shall format supplied temporal semantics.

Inference and interpretation of temporal datasets shall remain the responsibility of the consuming application.

### 15.6 Temporal intervals

The formatting architecture should support localized interval representations.

| Underlying interval | Possible representation |
|---|---|
| December 1 through December 9 | December 1–9 |
| January through March 2026 | Jan–Mar 2026 |
| 2024 through 2026 | 2024–2026 |

Existing locale-sensitive range-formatting facilities should be reused where practical.

## 16. Additional value types

The architecture shall accommodate further formatting capabilities without requiring a new authoring grammar.

| Type | Potential formatting |
|---|---|
| Interval | Numeric ranges and open-ended intervals |
| Duration | Compound units and localized duration expressions |
| List | Conjunction, disjunction, enumeration |
| Ordinal | 1st, 2nd, first, second |
| Boolean | Yes/no, true/false, domain-specific wording |
| Text | Capitalization and controlled truncation |
| Name | Default, short, symbolic, spoken |

Additional functions shall use documented extension identifiers where standardized MF2 functions are unavailable.

## 17. Missing and qualified values

TM shall distinguish unavailable and qualified values from ordinary numeric values.

Potential states include:

- Missing.
- Not applicable.
- Unknown.
- Not reported.
- Suppressed.
- Estimated.
- Provisional.
- Below detection limit.
- Above measurement limit.

A missing value shall never be silently formatted as zero.

Qualified values shall retain their relevant qualification.

A measurement below a detection limit must not be presented as an exact measured quantity.

The textual expression of these states shall be localized through message resources.

Role resolvers may receive availability and qualification metadata where supplied by the consuming application.

---

# Part IV. Localization

## 18. Localization model

TM shall distinguish four complementary forms of localization.

| Content | Mechanism |
|---|---|
| Formatted values | MF2, Intl, CLDR |
| Standard terminology | Localized string resources |
| Semantic names | Localized entity metadata |
| Complete messages | Localized MF2 or TM messages |

Formatting a number does not translate its surrounding text.

Translating an entity name does not translate a complete sentence containing that name.

All four forms of localization shall be supported through common resource-resolution and formatting infrastructure.

### 18.1 Existing localization systems

TM shall support integration with existing application localization systems.

ParaCharts should extend and reuse its current localization infrastructure wherever practical.

TM shall not require applications to maintain a competing resource catalog or language preference system.

### 18.2 Stable identities

Localized content shall be associated with stable identifiers.

Changing language shall not change the identity of an entity, message, role, icon, or semantic binding.

Applications shall not use localized display names as stable semantic identifiers.

## 19. Resource catalogs

### 19.1 Catalog scopes

TM shall support multiple resource catalogs.

The library shall provide a generic scope and precedence mechanism rather than hardcode application-specific catalog categories.

Potential Fizz application scopes include:

| Scope | Responsibility |
|---|---|
| Fizz core | Shared terminology |
| Product | Product-specific terminology and messages |
| Organization | Publisher or enterprise terminology |
| Dataset | Dataset-specific terminology |
| Graphic | Author-defined resources |
| Host application | Externally supplied resources |

Catalogs should allow approved terminology to be reused across collections of graphics.

### 19.2 Resource identifiers

Resources shall be addressed by stable identifiers.

```text
label.value
label.revenue
label.median
label.marketShare
status.notReported
field.revenue
popup.datapoint.revenue
description.series.increase
explanation.median
```

Resource identifiers shall be independent of language.

Catalog namespaces or equivalent qualified identifiers shall prevent unintended collisions.

### 19.3 Resource types

TM shall support at least three resource types.

| Type | Meaning |
|---|---|
| `text` | Literal localized text |
| `mf2` | Native MF2 message |
| `tm` | Templum Messages authoring format |

The declared resource type shall determine how content is processed.

Literal text shall never be automatically interpreted as a template.

### 19.4 Example catalog

English:

```json
{
  "id": "finance",
  "locale": "en",
  "resources": {
    "label.value": {
      "type": "text",
      "text": "Value"
    },
    "label.revenue": {
      "type": "text",
      "text": "Revenue"
    },
    "field.revenue": {
      "type": "tm",
      "template": "**Revenue:** {$amount :currency currency=$currency}"
    }
  }
}
```

German:

```json
{
  "id": "finance",
  "locale": "de",
  "resources": {
    "label.value": {
      "type": "text",
      "text": "Wert"
    },
    "label.revenue": {
      "type": "text",
      "text": "Umsatz"
    },
    "field.revenue": {
      "type": "tm",
      "template": "**Umsatz:** {$amount :currency currency=$currency}"
    }
  }
}
```

These catalog structures are illustrative.

The resource-provider contract should permit existing application formats to be adapted without requiring conversion to a single TM-specific file format.

### 19.5 Resource metadata

Resource definitions should optionally include:

- Source language.
- Translation context.
- Translator notes.
- Expected variables.
- Variable types.
- Required semantic information.
- Permitted presentation constructs.
- Domain or subject area.
- Translation status.
- Resource version.
- Provenance.
- Explicit fallback content.

Translator notes are particularly important for ambiguous terminology such as mean, range, series, point, and normal.

### 19.6 Terminology

Organizations should be able to establish preferred terminology across multiple applications or graphics.

A statistical publisher and a primary-school mathematics publisher may prefer different wording for the same statistical concept.

Terminology selection must not alter the underlying semantic definition of the concept.

## 20. Localized string references

### 20.1 Resource lookup function

The TM function `:tm:msg` shall provide access to localized resources.

```text
{|label.revenue| :tm:msg}
```

The operand identifies a resource.

Resource lookup shall use the active localization environment.

### 20.2 Localized labels

```text
# {$seriesName}
**{|label.value| :tm:msg}:** {$value :number maximumFractionDigits=2}
**{|label.revenue| :tm:msg}:** {$revenue :currency currency=USD}
```

Potential outputs include:

English:

**Value:** 3.44  
**Revenue:** $564.33

German:

**Wert:** 3,44  
**Umsatz:** 564,33 $

Spanish:

**Valor:** 3,44  
**Ingresos:** 564,33 US$

### 20.3 Literal resource protection

Text returned from a resource declared as `text` shall remain literal content.

A resource containing `,,` shall not introduce a line break.

A resource containing `[.warning ...]` shall not introduce a role span.

A resource declared as `mf2` or `tm` may produce structured content through its own validated compilation and evaluation.

The parent message shall not reparse the formatted result as template source.

### 20.4 Punctuation and grammar

Localized labels alone are suitable for independently presented terminology.

However, concatenating a translated label, punctuation, and value is not universally sufficient.

Languages differ in punctuation, spacing, word order, inflection, and grammatical agreement.

Where these distinctions matter, the complete label-value pair or sentence should be represented as a localized message.

## 21. Localized semantic names

### 21.1 Named entities

Semantic entities may provide multiple localized name representations.

```json
{
  "id": "co2-emissions",
  "names": {
    "en": {
      "default": "Carbon dioxide emissions",
      "short": "CO₂ emissions",
      "symbol": "CO₂",
      "spoken": "Carbon dioxide emissions"
    },
    "de": {
      "default": "Kohlendioxidemissionen",
      "short": "CO₂-Ausstoß",
      "symbol": "CO₂",
      "spoken": "Kohlendioxidemissionen"
    },
    "es": {
      "default": "Emisiones de dióxido de carbono",
      "short": "Emisiones de CO₂",
      "symbol": "CO₂",
      "spoken": "Emisiones de dióxido de carbono"
    }
  }
}
```

This is an illustrative input representation.

TM should not mandate the application's semantic entity schema.

### 21.2 Name variants

| Variant | Purpose |
|---|---|
| `default` | Ordinary localized display name |
| `short` | Abbreviated display name |
| `symbol` | Compact symbolic representation |
| `spoken` | Preferred verbal representation |

Additional variants may include formal names, scientific names, acronyms, explanatory names, and reading-level-specific terminology.

Abbreviated and spoken names should ordinarily originate from explicit metadata or reliable domain knowledge.

They should not be assumed to be mechanically derivable from the ordinary name.

### 21.3 Name formatting function

```text
{$entity :tm:name variant=short}
```

```text
{$entity :tm:name variant=spoken}
```

The operand shall be a controlled name descriptor or semantic entity reference.

An ordinary resolved string is insufficient for choosing alternative name variants unless its source association is retained.

Applications may additionally provide convenience variables.

```text
{$seriesName}
{$seriesShortName}
{$seriesSpokenName}
```

These variable names are defined by ParaCharts, not TM.

### 21.4 Name fallback

When a requested name variant is unavailable, the resolver should follow a documented fallback policy.

A proposed order is:

1. Requested variant in the preferred language.
2. Requested variant in a parent language.
3. Default name in the preferred language.
4. Default name in a parent language.
5. Appropriate source-language representation.

The policy should permit an application to prefer a full name in the user's language over an abbreviated name in an unfamiliar language.

Resolved content shall retain its actual language metadata.

### 21.5 Applications

Localized semantic names may apply to:

- Series.
- Categories.
- Axes.
- Groups.
- Markers.
- Geographic entities.
- Chemical compounds.
- Diagram entities.
- People.
- Organizations.
- Units.
- Other named concepts.

TM shall remain independent of the application's entity vocabulary.

## 22. Localized complete messages

### 22.1 Message-level localization

Linguistically connected content should be localized as complete messages rather than assembled from independently translated fragments.

English:

```text
{$seriesName} increased by {$change :percent}.
```

German:

```text
{$seriesName} stieg um {$change :percent}.
```

Spanish:

```text
{$seriesName} aumentó un {$change :percent}.
```

Translators may reorganize complete messages while preserving their semantic information.

### 22.2 Conditional messages

MF2 selection facilities shall provide pluralization and conditional variants.

```text
.input {$count :number}
.match $count
0   {{No observations}}
one {{One observation}}
*   {{{$count :integer} observations}}
```

Localized variants may use different plural categories.

English singular and plural distinctions shall not be assumed to be universal.

### 22.3 Localized presentation structure

Localized messages may differ in:

- Literal text.
- Variable ordering.
- Grammatical agreement.
- Formatting options.
- Headings.
- Emphasis.
- Line breaks.
- Paragraph organization.
- Role placement.
- Icon placement.

Translated messages need not reproduce the exact visual structure of their source-language counterparts.

They must preserve required semantic information.

Role and icon identifiers themselves shall not be translated.

### 22.4 Catalog-backed templates

An application may refer to a localized message by identifier rather than embedding its source.

```json
{
  "messageId": "popup.datapoint.revenue",
  "profile": "detailed"
}
```

The resolved resource determines whether native MF2 or TM authoring syntax is used.

### 22.5 Translation validation

Localized messages should be validated against a declared variable contract.

Validation should detect:

- Undeclared variables.
- Incompatible formatting functions.
- Omission of required information.
- Invalid selection structures.
- Unsupported markup.
- Incorrectly translated identifiers.
- Invalid role or icon references where the resolution context is known.

Translations may repeat or reorder variables and omit information explicitly declared optional.

## 23. Reusable parameterized messages

### 23.1 Motivation

Common structures should be reusable across unrelated templates.

Potential examples include:

- Label-value pairs.
- Financial amounts.
- Statistical summaries.
- Measurement uncertainty.
- Confidence intervals.
- Date ranges.
- Threshold violations.
- Missing-data qualifications.
- Instructional explanations.

Reusable messages should be independently localizable and testable.

### 23.2 Resource definitions

English resource `field.revenue`:

```text
**Revenue:** {$amount :currency currency=$currency}
```

German equivalent:

```text
**Umsatz:** {$amount :currency currency=$currency}
```

A reusable message should declare its expected parameters.

```json
{
  "type": "tm",
  "parameters": {
    "amount": {
      "type": "number",
      "required": true
    },
    "currency": {
      "type": "currencyCode",
      "required": true
    }
  },
  "template": "**Revenue:** {$amount :currency currency=$currency}"
}
```

### 23.3 Argument passing

The `:tm:msg` extension shall support explicit argument passing.

```text
{|field.revenue| :tm:msg amount=$revenue currency=$currency}
```

The resource identifier is the function operand.

Declared function options provide arguments to the referenced message.

The parent message's semantic context shall not be implicitly exposed in its entirety.

Explicit arguments make reusable messages portable, independently testable, and easier to validate.

Function control options, such as language overrides, shall be distinguished from message parameters.

The exact reserved-option naming convention remains to be finalized.

### 23.4 Message composition

```text
# {$seriesName}
{$category}

{|field.revenue| :tm:msg amount=$revenue currency=$currency}
{|field.marketShare| :tm:msg ratio=$marketShare}
{|field.yoyChange| :tm:msg change=$yoyChange}
```

Each referenced resource may independently control its wording, formatting, and presentation structure.

A publisher may change these conventions by updating shared resource catalogs rather than modifying every consuming template.

### 23.5 Structured composition

Referenced messages shall compose at the structured-content level.

A submessage containing headings, emphasis, roles, icons, formatted values, or language metadata shall not be flattened into an opaque string before insertion into the parent message.

TM shall investigate whether the selected MF2 implementation can directly return suitable structured custom message values.

An adapter may be necessary.

### 23.6 Resolution context

Referenced messages shall ordinarily participate in the same host-supplied resolution environment as their parent message.

This does not imply that referenced messages gain access to all parent variables.

Role and icon resolution shall operate on the content actually produced by each referenced message.

### 23.7 Reference validation

The resource system shall detect:

- Unknown resource identifiers.
- Missing required arguments.
- Incompatible argument types.
- Invalid presentation contexts.
- Circular references.
- Excessive reference depth.
- Excessive expanded output size.

Circular references shall not produce unbounded recursion.

## 24. Localization environment

### 24.1 Independent language and formatting settings

Language and locale shall not be treated as a single inseparable setting.

The localization environment should support:

| Setting | Example |
|---|---|
| Application language | English |
| Content language | Spanish |
| Number formatting locale | German |
| Date formatting locale | Spanish |
| Calendar | Gregorian |
| Numbering system | Latin |
| Time zone | America/New_York |
| Preferred units | Metric |
| Speech language preference | Spanish |
| Text direction | Automatic |

These settings should ordinarily derive from a common locale preference, while allowing independent overrides.

### 24.2 Grammatical locale

The language used for grammatical selection shall remain consistent with the language of the resolved message.

Displaying numbers using German formatting conventions must not cause an English sentence to use German grammatical selection rules.

The implementation shall explicitly distinguish message-language selection from value-formatting preferences.

Support for this separation must be verified in the selected MF2 implementation.

### 24.3 Language identifiers

Language identifiers shall follow BCP 47 conventions.

Examples:

```text
en
en-US
en-GB
es
es-MX
de
de-DE
zh-Hans
zh-Hant
```

Language, script, and regional distinctions shall be respected during resource resolution.

### 24.4 Actual content language

The resolved language of content shall be distinguished from the requested language.

A Spanish message may contain an English proper name or a source-language resource for which no translation exists.

Structured content shall retain language metadata at appropriate boundaries.

Accessible and speech renderers should use this metadata where supported.

### 24.5 Bidirectional text

TM shall support right-to-left languages and mixed-direction content.

Particular attention shall be given to numbers, currency symbols, units, parentheses, dates, mixed-language names, dynamically substituted values, and icons embedded within text.

The implementation shall preserve applicable MF2 bidirectional handling and appropriate isolation behavior.

## 25. Locale fallback and catalog precedence

### 25.1 Locale fallback

Resource resolution shall use a deterministic fallback policy.

For Mexican Spanish, a possible sequence is:

```text
es-MX
  → es
  → resource source language
  → explicit fallback
  → missing-resource diagnostic
```

Established locale matching and parent-locale conventions should be reused rather than relying exclusively on truncating language tags.

Fallback must preserve actual language metadata.

### 25.2 Catalog precedence

TM shall support configurable precedence among resource catalogs.

A proposed ParaCharts policy, from lowest to highest precedence, is:

1. Fizz core.
2. Product.
3. Organization.
4. Dataset.
5. Graphic.
6. Host application.

This policy belongs to the consuming application rather than the core TM specification.

Resource providers shall only override resources within permitted scopes or authorized namespaces.

### 25.3 Combining language and catalog precedence

A policy is required when a lower-precedence catalog contains a more specific language match than a higher-precedence catalog.

For example:

- Fizz provides `es-MX`.
- A publisher provides `es`.
- The user requests `es-MX`.

The proposed default is to prefer the closest language match, then apply catalog precedence among equivalent matches.

Applications may explicitly configure approved organizational terminology to take precedence over regional specificity.

Fallback shall not accidentally select an unrelated language when an appropriate translation is available.

### 25.4 Missing translations

Missing translations shall be independently diagnosable from missing semantic data and invalid messages.

TM should support:

- Source-language fallback.
- Explicit alternative wording.
- Translation coverage reports.
- Authoring diagnostics.
- Runtime diagnostic collection.

Ordinary users should receive meaningful fallback content rather than unresolved resource identifiers wherever possible.

## 26. Multilingual presentation

### 26.1 Language switching

TM shall support reevaluation of messages using a different localization environment.

The consuming application shall preserve relevant semantic state while updating localized presentation.

### 26.2 Explicit language overrides

The resource lookup mechanism should support explicit language overrides.

```text
{|label.median| :tm:msg language=en},,
{|label.median| :tm:msg language=es}
```

Produces:

```text
Median
Mediana
```

Explicit language overrides shall preserve actual content-language metadata and shall not modify global user preferences.

### 26.3 Bilingual presentation

Potential applications include:

- Bilingual labels.
- Translated terminology in popups.
- Original-language and translated names.
- Side-by-side descriptions.
- Language-learning exercises.
- Instruction in one language with terminology support in another.

The architecture shall accommodate these applications without requiring an initial dedicated bilingual presentation interface.

### 26.4 Instructional terminology

The resource model should accommodate both ordinary translations and instructional explanations.

For example:

- Term: Median.
- Spanish term: Mediana.
- Explanation: The middle value when observations are arranged in order, or the average of the two middle values for an even-sized numerical dataset.

These are related resources, not necessarily interchangeable name variants.

Applications should be able to request the appropriate representation without changing the underlying mathematical concept.

---

# Part V. Semantic presentation roles and icons

## 27. Semantic presentation roles

### 27.1 Definition

A semantic presentation role is a host-defined annotation associated with a span of message content.

A role communicates the intended significance of the content within its resolution context.

A role may:

- Identify the primary information in a presentation.
- Identify contextual or supporting information.
- Identify the provenance of information.
- Communicate a domain-specific classification.
- Evaluate a supplied value.
- Express a relationship between multiple supplied values.
- Provide a state-dependent presentation cue.
- Supply an appropriate icon.

TM shall not define the domain-specific meaning of these roles.

### 27.2 Distinction from presentation classes

TM shall provide a single role mechanism.

There shall not be separate mechanisms for semantic roles and presentation classes.

The CSS-inspired dot notation is an authoring convenience.

It does not require roles to be CSS classes, HTML accessibility roles, ARIA roles, or members of a predefined ontology.

A renderer may map TM roles to CSS classes or equivalent presentation mechanisms.

### 27.3 Structural hierarchy and prominence

Semantic presentation roles shall enable applications to distinguish structural hierarchy from visual prominence.

For example:

```text
# {$seriesName}

[.primary-value {$value}]
```

The series name remains the structural heading.

The host may render the primary value using larger typography without incorrectly identifying it as another heading.

### 27.4 No mandated vocabulary

TM shall not mandate standard roles such as:

```text
.primary-value
.caption
.change
.warning
.positive
.negative
```

These identifiers are illustrative application-defined roles.

Applications may establish shared vocabularies, publish conventions, or reuse vocabularies supplied by other applications.

Such conventions are independent of the core TM specification.

## 28. Host-defined role vocabularies

### 28.1 Application-specific roles

Different applications may define different role vocabularies.

### 28.2 Context-specific roles

An individual application may provide different vocabularies for:

- Graphic types.
- Chart types.
- Components.
- Subject domains.
- Industry sectors.
- Organizations.
- Datasets.
- Instructional contexts.
- User-facing presentation contexts.

TM shall not prescribe a hierarchy or taxonomy for these contexts.

### 28.3 Illustrative vocabularies

| Resolution context | Possible host-defined roles |
|---|---|
| General information panel | `.primary-value`, `.caption`, `.source` |
| Financial chart | `.change`, `.gain`, `.loss`, `.variance` |
| Clinical chart | `.normal`, `.elevated`, `.critical` |
| Statistical chart | `.significance`, `.outlier`, `.uncertainty` |
| Educational graphic | `.answer`, `.hint`, `.definition` |
| Chemical diagram | `.reactant`, `.product`, `.catalyst` |
| Geographic map | `.destination`, `.boundary`, `.hazard` |
| Process diagram | `.completed`, `.pending`, `.blocked` |

These are examples, not standardized TM definitions.

### 28.4 Contextual interpretation

Different resolution contexts may interpret the same role identifier differently.

For example, a financial application and a clinical application may both provide a role named `change`.

They may associate it with different classifications, visual treatments, and icons.

TM shall not require globally consistent meanings for host-defined role identifiers.

### 28.5 Role discovery

Applications should be able to expose descriptions of the roles available in a particular resolution context.

This information may be used for autocomplete, documentation, validation, and authoring assistance.

## 29. Role resolution

### 29.1 Resolution mechanism

TM shall associate each role declaration with the evaluated content of its enclosing span.

TM shall invoke a host-supplied role resolver with:

- The role identifier.
- Enclosed evaluated operands.
- An application-supplied resolution context.
- Relevant localization information, where needed.

The resolver may return additional semantic presentation information.

TM shall preserve the result in its structured output.

### 29.2 Static and value-sensitive roles

TM shall not define separate syntactic or architectural mechanisms for static and dynamic roles.

A host may interpret one role without inspecting enclosed values.

```text
[.caption {$category}]
```

Another role may require inspection of a value.

```text
[.change {$change :percent}]
```

Both shall use the same role-resolution mechanism.

A role that does not require operands may be applied to literal content.

```text
[.source Quarterly financial report]
```

### 29.3 Resolution context

The resolution context shall be opaque to TM.

A ParaCharts host might supply:

```js
{
  graphicType: "chart",
  chartType: "line",
  domain: "finance",
  component: "datapointPopup",
  entity: currentDatapoint
}
```

A Parasol host might supply:

```js
{
  graphicType: "chemicalStructure",
  domain: "organicChemistry",
  component: "atomPopup",
  entity: currentAtom
}
```

TM shall not interpret the structure or domain meaning of these objects.

The host shall determine which contextual information is necessary.

### 29.4 Resolution scope

Applications shall be able to supply role resolvers at the TM environment level and for an individual message evaluation.

A per-evaluation resolver shall take precedence over the corresponding environment default.

This allows applications to select different resolution mechanisms without changing global state.

The host is responsible for organizing resolvers by application, domain, component, or other context.

TM shall not require a separate domain-resolution subsystem.

### 29.5 Execution characteristics

Role resolution should be deterministic for a given set of operands, context, localization settings, and resolver configuration.

Role resolvers should be synchronous and free of externally observable side effects during message evaluation.

They shall not require network access during formatting.

Applications may prepare external or computationally expensive information before invoking TM.

## 30. Operand association

### 30.1 Typed operands

Role resolvers shall receive original typed operand information wherever available.

They shall not be restricted to formatted strings.

For example:

```text
[.change {$change :percent maximumFractionDigits=1}]
```

A host resolver might receive:

```json
{
  "role": "change",
  "operands": [
    {
      "variable": "change",
      "value": -0.0842,
      "formattedValue": "-8.4%",
      "semanticType": "proportion"
    }
  ]
}
```

The resolver may use the underlying value to determine the sign of the change.

It may also inspect the formatted representation to identify potentially misleading effects of rounding.

### 30.2 Operand metadata

An operand may expose:

| Property | Purpose |
|---|---|
| `variable` | Original variable identifier, where available |
| `value` | Underlying typed value |
| `formattedValue` | Formatted representation |
| `semanticType` | Supplied semantic type |
| `metadata` | Optional application-supplied metadata |
| `source` | Optional semantic source association |
| `status` | Availability or qualification, where supplied |

The exact operand-descriptor interface remains to be finalized.

### 30.3 Operand scope

Each role span shall constitute an independent resolution scope.

TM shall associate the evaluated operands appearing within the span with its declared roles.

Operands shall be provided in content order.

This includes evaluated expressions within nested content, with each expression occurrence represented once in the enclosing span's operand sequence.

Operands used only as formatter options, selector inputs, or other non-presented control information shall not automatically become span operands.

Referenced messages should contribute their presented semantic operands when their structured content is included within a role span.

### 30.4 Multiple operands

A role span may contain multiple evaluated operands.

```text
[.comparison {$valueA} versus {$valueB}]
```

TM shall pass the operands to the host resolver in order.

TM shall not infer that the role requires subtraction, ratio calculation, comparison, or another particular operation.

The host-defined role contract determines the interpretation.

Literal words or punctuation separating operands shall have no intrinsic computational significance.

This permits localized messages to use different wording without requiring TM to understand natural-language expressions.

### 30.5 Independent occurrences

Repeated occurrences of the same role shall be evaluated independently.

```text
Revenue: [.change {$revenueChange}]
Expenses: [.change {$expenseChange}]
```

TM shall not implicitly combine these occurrences into a shared comparison.

This remains true if the occurrences appear on the same logical line.

```text
[.change {$previousValue}] to [.change {$currentValue}]
```

In the initial implementation, this represents two independent role spans.

A host may still use explicitly supplied contextual information when resolving either span.

### 30.6 Deferred distributed evaluation

The following mechanisms are intentionally deferred:

- Distributed evaluation across multiple role spans.
- Named evaluation groups.
- Implicit grouping by line or paragraph.
- Position-sensitive role declarations.
- Cross-span dependencies.
- Shared operand collection across separate role occurrences.

These capabilities may be investigated if concrete applications demonstrate a need for them.

### 30.7 Operand provenance

TM should preserve associations between formatted expressions and their underlying values through:

- MF2 local variables.
- Formatting functions.
- Selected message variants.
- Nested role spans.
- Referenced messages.
- Custom semantic types.

The implementation shall not recover numeric or temporal operands by reverse-parsing localized formatted strings.

The feasibility of complete provenance preservation must be established during the technical investigation.

## 31. Role-resolution contract

### 31.1 Resolver input

An illustrative TypeScript interface:

```ts
interface RoleResolutionInput {
  role: string;
  operands: readonly SemanticOperand[];
  context?: unknown;
  language?: string;
}
```

```ts
interface SemanticOperand {
  variable?: string;
  value: unknown;
  formattedValue: string;
  semanticType?: string;
  metadata?: unknown;
  source?: unknown;
  status?: string;
}
```

These interfaces are illustrative and shall be reconciled with the selected MF2 implementation and TM value model.

### 31.2 Resolver output

The initial role-resolution result should remain deliberately small.

```ts
interface RoleResolution {
  state?: string;
  icon?: string;
}
```

The original role identifier shall be preserved by TM independently of the resolver result.

A host-defined role may resolve successfully without supplying a state or icon.

An unresolved role shall be distinguishable from a successfully resolved role that does not require additional information.

For example, a resolver may use:

- An empty result object to indicate a recognized role without additional state.
- An undefined result to indicate an unrecognized role.

The final API shall document this distinction.

### 31.3 Illustrative resolver

A host might define a role named `change`.

```js
function resolveRole({ role, operands }) {
  if (role === "primary-value") {
    return {};
  }

  if (role === "change") {
    if (
      operands.length !== 1 ||
      typeof operands[0].value !== "number" ||
      !Number.isFinite(operands[0].value)
    ) {
      return undefined;
    }

    const value = operands[0].value;

    if (value > 0) {
      return {
        state: "increase",
        icon: "trend-up"
      };
    }

    if (value < 0) {
      return {
        state: "decrease",
        icon: "trend-down"
      };
    }

    return {
      state: "unchanged",
      icon: "trend-flat"
    };
  }

  return undefined;
}
```

This is an illustrative host implementation, not part of the TM core vocabulary.

A production resolver should distinguish an unknown role from a known role receiving incompatible operands through appropriate diagnostics.

### 31.4 No presentation-property requirement

TM shall not require role resolvers to return:

- Colors.
- Font sizes.
- Font families.
- CSS declarations.
- Margins.
- Layout instructions.
- Other concrete styling properties.

The renderer shall determine how the original role and resolved state affect presentation.

### 31.5 Multiple roles

A span may contain multiple roles.

```text
[.primary-value .change {$change :percent}]
```

Each role shall receive the same enclosed operand sequence and resolution context.

Roles shall be independently resolved.

The results shall retain declaration order.

TM shall not prescribe how competing visual treatments are reconciled.

### 31.6 Role dependencies

A role resolver shall not depend on the results of other role resolvers within the same span as part of the initial contract.

Host applications may use the original resolution context to provide any necessary shared semantic information.

## 32. Role discovery and validation

### 32.1 Role descriptors

Hosts may expose descriptive metadata for their role vocabularies.

For example:

```json
{
  "name": "change",
  "description": "Direction of a change in value",
  "operands": {
    "minimum": 1,
    "maximum": 1,
    "types": [
      "number",
      "proportion"
    ]
  },
  "supportsAutoIcon": true
}
```

These descriptors are documentation and validation metadata.

They are not an executable role-definition language.

### 32.2 Context-sensitive discovery

Role discovery may depend on the active resolution context.

An authoring environment should be able to request the roles available for a financial chart, clinical chart, chemistry diagram, or other supported context.

TM shall not require applications to expose every possible role globally.

### 32.3 Operand validation

Role descriptors may document:

- Minimum and maximum operand counts.
- Supported semantic types.
- Required metadata.
- Availability requirements.
- Whether automatic icon resolution is supported.

The host resolver remains responsible for actual interpretation and domain validation.

### 32.4 Unknown roles

An unrecognized role shall not ordinarily prevent otherwise valid content from rendering.

TM shall preserve the role identifier in structured output and report its unresolved status.

A consumer that does not understand a particular role may render the enclosed content normally.

Authoring environments may report unknown roles more prominently than runtime renderers.

## 33. Icon resolution

### 33.1 Icon mechanism

TM shall provide a mechanism for inserting logical icon identifiers into structured message content.

TM shall not mandate:

- A particular icon library.
- A particular graphical representation.
- A universal icon vocabulary.
- A specific icon font.
- A particular set of Unicode characters.

The consuming application shall provide an icon resolver or equivalent icon registry.

### 33.2 Explicit icons

```text
[@calendar]
```

The logical identifier `calendar` shall be passed to the host icon-resolution mechanism.

A host may map it to an SVG icon, icon-font glyph, Unicode character, raster graphic, or textual equivalent.

The template shall not need to know which representation is used.

### 33.3 Contextually resolved icons

```text
[.change [@auto] {$change :percent}]
```

The automatic icon shall be selected from the role-resolution results associated with its nearest enclosing role span.

If several roles on that span provide icon identifiers, the first such identifier in role declaration order shall be used.

For example:

```text
[.roleA .roleB [@auto] {$value}]
```

If `roleA` supplies an icon, it shall be selected.

Otherwise, an icon supplied by `roleB` shall be selected.

If neither supplies an icon, no icon shall be inserted.

TM shall not implicitly search more distant enclosing spans for an automatic icon when the nearest role span provides none.

### 33.4 Icon placement

The author shall determine where an icon appears within the message.

```text
[.change [@auto] {$change :percent}]
```

```text
[.change {$change :percent} [@auto]]
```

These forms may produce different presentation order.

A role resolver returning an icon identifier shall not automatically insert an icon into the message unless the message contains a corresponding automatic icon placeholder.

Applications may independently define component-level presentation conventions outside TM.

### 33.5 Icon resolver contract

Illustrative interfaces:

```ts
interface IconResolutionInput {
  name: string;
  context?: unknown;
  language?: string;
}
```

```ts
interface IconResolution {
  name: string;
  label?: string;
  language?: string;
}
```

The resolver may supply a canonical icon identifier and a localized textual equivalent.

Concrete graphical assets and layout shall remain the responsibility of presentation adapters.

### 33.6 Explicit and automatic icon equivalence

An automatically selected logical icon identifier shall be processed through the same icon-resolution mechanism as an explicitly named icon.

If a role resolves to `trend-down`, then:

```text
[.change [@auto] {$change}]
```

Uses the same logical icon as:

```text
[@trend-down]
```

Subject to the active resolution context.

### 33.7 Icon accessibility

Icons shall not communicate essential information exclusively through their graphical appearance.

A host icon resolver should provide a localized textual equivalent where the icon conveys meaning.

The renderer shall determine whether an icon is informative or redundant in context.

For example, a downward arrow accompanied by an explicit textual statement of decrease may be decorative for screen-reader purposes.

An informative warning icon without equivalent adjacent wording may require an accessible textual representation.

Unknown or unavailable icons should not cause adjacent content to disappear.

### 33.8 Text-only rendering

A text-only renderer may:

- Include an appropriate textual equivalent.
- Use an available character representation.
- Omit a redundant decorative icon.
- Report a diagnostic when essential icon information cannot be represented.

The renderer shall avoid unnecessary repetition of information already present in surrounding text.

## 34. Context-dependent presentation

### 34.1 Semantic direction and desirability

TM shall not equate numeric sign or mathematical direction with desirability.

For example, the following situations may warrant different treatments:

| Context | Change | Possible interpretation |
|---|---|---|
| Revenue | Increase | Favorable |
| Expenses | Increase | Unfavorable |
| Mortality | Increase | Unfavorable |
| Atmospheric pressure | Increase | No intrinsic desirability |

The host may evaluate mathematical direction, desirability, or other domain-specific properties.

TM shall not infer these interpretations independently.

### 34.2 Domain-specific classifications

Hosts may define roles that evaluate supplied semantic information.

For example:

```text
[.classification {$measurement}]
```

A clinical application might classify a measurement using applicable reference ranges.

A statistical application might evaluate a supplied outlier classification.

A chemistry application might identify a value as associated with a reactant or product.

The necessary scientific, statistical, or domain-specific knowledge remains the responsibility of the host.

### 34.3 Supplied calculations

Hosts may provide precalculated information as template variables.

```text
[.change [@auto] {$relativeChange :percent}]
```

TM shall not require authors to define calculations within their messages.

Simple value-sensitive evaluation may occur inside trusted role resolvers.

TM shall not introduce arbitrary arithmetic or a separate conditional-role language.

### 34.4 Conditional content

Where authors need different wording or content rather than only different presentation roles, they should use native MF2 selection facilities.

```text
.input {$direction :string}
.match $direction
increase {{[.change {$change :percent}] increase}}
decrease {{[.change {$change :percent}] decrease}}
*        {{No change}}
```

The application shall supply any domain-specific selector values.

TM shall not duplicate MF2 conditional selection.

## 35. Resolution lifecycle

TM message processing shall proceed through the following logical stages.

### Stage 1: Compilation

Parse MF2 and TM authoring syntax.

Recognize:

- Expressions.
- Structural markup.
- Emphasis.
- Role spans.
- Icon placeholders.
- Message references.

### Stage 2: Message evaluation

Resolve variables, formatting functions, localized resources, message selections, and referenced messages.

Only the selected message variant shall contribute evaluated content.

### Stage 3: Operand association

Associate evaluated expressions and original typed operands with their enclosing role spans.

### Stage 4: Role resolution

Invoke the applicable host resolver independently for each role occurrence.

Preserve original role identifiers and resolved states.

### Stage 5: Icon resolution

Resolve explicit icon identifiers and automatic icon placeholders.

Automatic icons shall use completed role-resolution results.

### Stage 6: Structured output

Return structured content containing text, formatted values, structural information, role identifiers, resolved states, icons, language metadata, and available provenance.

### Stage 7: Presentation

The consuming application or presentation adapter shall render the structured output.

The same resolved content should be reusable across multiple presentation adapters without necessarily repeating semantic role evaluation.

The implementation may combine stages internally for efficiency, provided the specified behavior remains equivalent.

---

# Part VI. Formatting policies and structured content

## 36. Formatting profiles

Named formatting profiles shall provide reusable defaults for presentation contexts.

| Profile | Intended use |
|---|---|
| `compact` | Space-constrained labels |
| `display` | Ordinary visual presentation |
| `detailed` | Popups and inspection |
| `spoken` | Verbal presentation |
| `scientific` | Scientific and technical presentation |
| `exact` | Unabridged available source precision |

These are proposed formatting-profile conventions.

Formatting profiles govern value representation rather than define semantic role vocabularies or visual styles.

| Value type | Compact | Detailed | Spoken |
|---|---|---|---|
| Number | 1.23M | 1,234,567.89 | 1.23 million |
| Date | Dec '26 | December 2026 | December 2026 |
| Unit | µg | µg | micrograms |
| Name | CO₂ | CO₂ emissions | Carbon dioxide emissions |

Profiles shall express formatting intent rather than embed language-specific strings.

Applications may define additional profiles.

### 36.1 Formatting precedence

TM shall support ordered formatting defaults and explicit overrides.

A proposed ParaCharts precedence, from lowest to highest, is:

1. Semantic type defaults.
2. Active formatting profile.
3. Chart-level defaults.
4. Applicable entity-level overrides.
5. Component-level overrides.
6. Explicit template formatting options.

User accessibility preferences may select alternative profiles or apply documented overrides.

The consuming application shall resolve conflicts between application-specific scopes.

### 36.2 Exact-value inspection

An exact-value inspection mechanism shall remain available independently of author-selected rounding.

The `exact` profile shall not claim to recover precision absent from the source.

Exact inspection applies only to information legitimately available to the requesting context.

## 37. Structured formatted content

TM shall produce structured content rather than exclusively return formatted strings.

The representation should accommodate:

- Literal text.
- Localized resource text.
- Formatted semantic values.
- Headings.
- Emphasis.
- Hard line breaks.
- Paragraph breaks.
- Semantic role spans.
- Original role identifiers.
- Resolved role states.
- Logical icon identifiers.
- Accessible icon equivalents.
- Semantic source references.
- Formatting metadata.
- Actual content language.
- Text direction.
- Resource provenance.

### 37.1 Illustrative representation

The template:

```text
[.primary-value .change [@auto] {$change :percent signDisplay=always}]
```

Might produce:

```json
{
  "type": "span",
  "roles": [
    {
      "name": "primary-value",
      "resolved": true
    },
    {
      "name": "change",
      "resolved": true,
      "state": "decrease",
      "icon": "trend-down"
    }
  ],
  "children": [
    {
      "type": "icon",
      "name": "trend-down",
      "label": "Decrease",
      "language": "en"
    },
    {
      "type": "text",
      "text": " "
    },
    {
      "type": "value",
      "variable": "change",
      "text": "-8.4%",
      "rawValue": -0.0842,
      "semanticType": "proportion",
      "formattingLocale": "en-US",
      "rounded": true
    }
  ]
}
```

This representation is illustrative rather than a finalized schema.

It intentionally does not prescribe a color, font size, or graphical icon asset.

### 37.2 Formatted value parts

Where supported, individual formatted values may expose constituent parts.

For numerical values:

- Sign.
- Integer.
- Decimal separator.
- Fraction.
- Group separator.
- Currency symbol.
- Unit.
- Compact suffix.

For temporal values:

- Year.
- Quarter.
- Month.
- Week.
- Day.
- Weekday.
- Hour.
- Minute.
- Second.
- Time zone.

Existing standardized `formatToParts()` facilities should be reused where appropriate.

### 37.3 MF2 integration

TM should build upon or adapt the selected MF2 implementation's structured formatting output.

It should not unnecessarily duplicate existing functionality.

An additional structured representation may be required to preserve:

- Semantic provenance.
- Localized resource references.
- Actual content language.
- Message composition.
- Renderer-independent nesting.
- Role resolution results.
- Resolved icon information.
- Associations between spans and typed operands.

### 37.4 Semantic provenance

Formatted content should retain associations with originating values and semantic entities where such associations are supplied.

This may support:

- External application interfaces.
- Datapoint inspection.
- Copying underlying semantic values.
- Semantic interaction logging.
- Accessible navigation.
- Future content-level interactions.

Formatting should not detach information from its semantic identity merely because it is abbreviated, translated, rounded, or assigned a role.

### 37.5 Disclosure policy

Structured output shall not expose information unavailable to the requesting context.

A suppressed value must not be revealed through a raw-value field merely because its formatted representation is localized as “Suppressed.”

Role and icon resolution must likewise not reveal protected information through classifications or presentation states.

Applications remain responsible for controlling the semantic information supplied to TM.

## 38. Rendering

TM structured content shall support multiple presentation adapters.

| Adapter | Presentation |
|---|---|
| HTML | Structured rich-text content |
| SVG | Text runs, icons, and line layout |
| Canvas | Measured and positioned content |
| Plain text | Text and structural separators |
| Accessible DOM | Context-appropriate accessibility semantics |
| Speech | Verbal expression and structural cues |
| Braille | Appropriate textual input for braille translation |
| External application | Structured parts or serialized content |

TM should provide basic reusable rendering or serialization adapters where practical.

Application-specific layout, typography, icon graphics, and interaction remain responsibilities of consuming applications.

### 38.1 Visual rendering

Heading levels and emphasis shall map to typography appropriate to the containing component.

Host-defined roles and resolved states may affect:

- Font size.
- Font weight.
- Font family.
- Numeric typography.
- Foreground color.
- Background highlighting.
- Text decoration.
- Character and line spacing.
- Alignment.
- Other presentation characteristics.

TM shall not prescribe a stylesheet format for these properties.

Visual renderers should respect active styles, themes, presentation modes, available space, and user accessibility preferences.

### 38.2 Role mapping

An HTML renderer might map:

```json
{
  "name": "change",
  "state": "decrease"
}
```

Into application-controlled CSS classes.

```html
<span class="change decrease">-8.4%</span>
```

This is an illustrative renderer implementation rather than part of the TM authoring syntax.

Other renderers may use different mechanisms.

Role strings shall not automatically become HTML or ARIA role attributes.

### 38.3 Accessible rendering

Structured content shall support accessibility semantics appropriate to its context.

A rich popup may expose headings and navigable content.

A transient tooltip may require a flattened accessible description.

A TM level-one heading shall not automatically become a document-level HTML `h1` element.

Language and direction metadata should be preserved.

Host-defined presentation roles shall not be confused with standardized accessibility roles.

### 38.4 Non-color alternatives

Meaningful distinctions shall not be communicated exclusively through color.

A host may use combinations of:

- Text.
- Signs.
- Icons.
- Shape.
- Typography.
- Accessible descriptions.
- Spoken wording.

The structured role and state information should enable equivalent expression across presentation modalities.

### 38.5 Speech rendering

Structural and semantic presentation information may affect auditory presentation.

| Information | Potential interpretation |
|---|---|
| Heading | Distinct phrase or section introduction |
| Strong emphasis | Verbal emphasis |
| Hard line break | Short pause |
| Paragraph break | Longer pause |
| Unit symbol | Expanded spoken unit |
| Abbreviated name | Spoken name variant |
| Language change | Appropriate pronunciation or voice |
| Host-defined role | Context-dependent verbal treatment |
| Informative icon | Localized textual equivalent |

Speech rendering should derive from semantic values and structure rather than simply vocalize visual text.

The implementation shall not assume that every speech engine supports precise pause durations, emphasis, or voice switching.

### 38.6 Braille rendering

TM should provide localized textual representations appropriate for downstream braille processing.

Braille code, grade, mathematical notation, and tactile layout shall remain responsibilities of the consuming braille translation and presentation infrastructure.

### 38.7 Renderer capabilities

Renderers may support different subsets of TM presentation constructs.

Unsupported constructs should be flattened into meaningful content rather than cause information to disappear.

Authoring and validation tools should warn when a message contains structures unsupported by its intended renderer.

### 38.8 User accessibility overrides

Host applications shall permit applicable user accessibility preferences to override concrete visual treatments.

For example:

- High-contrast preferences may override role-associated colors.
- Low-vision preferences may increase text sizes.
- Dyslexia-oriented preferences may override font and spacing choices.
- Monochrome output may replace color distinctions with icons or wording.

The underlying semantic roles and resolved states shall remain available.

### 38.9 Graceful degradation

| Situation | Default behavior |
|---|---|
| Unknown role | Preserve identifier and render enclosed content normally |
| Missing role resolver | Preserve unresolved role information |
| Incompatible role operand | Render content and report diagnostic |
| Role resolver failure | Render content and report diagnostic |
| Unknown explicit icon | Preserve logical identity, use available textual equivalent, and report diagnostic |
| Unresolved automatic icon | Omit icon |
| Unsupported visual treatment | Preserve content and semantic information |
| Unsupported informative icon | Use available accessible equivalent or report its loss |

Applications may apply stricter validation during authoring.

---

# Part VII. Public APIs and application integration

## 39. Standalone TM API

TM shall provide a public API independent of any consuming application.

The following names and signatures are illustrative.

### 39.1 Create a TM environment

```js
const tm = new TemplumMessages({
  language: "en",
  numberLocale: "en-US",
  dateLocale: "en-US"
});
```

### 39.2 Format an individual value

```js
tm.formatValue(1234.5678, {
  type: "number",
  maximumFractionDigits: 2
});
```

Result:

```text
1,234.57
```

### 39.3 Format a semantic name

```js
tm.formatName(entity, {
  variant: "short",
  language: "de"
});
```

### 39.4 Compile a template

```js
const message = tm.compile(
  "# {$name},,[.primary-value {$value}]",
  {
    format: "tm"
  }
);
```

Compilation shall be reusable across multiple evaluations.

### 39.5 Evaluate a message

```js
const result = tm.format(message, {
  variables: {
    name: "Toyota",
    value: 3.4438
  },
  profile: "detailed"
});
```

### 39.6 Retrieve structured content

```js
const parts = tm.formatToParts(message, {
  variables: {
    name: "Toyota",
    value: 3.4438
  }
});
```

Structured output shall preserve applicable roles, states, icons, and provenance.

### 39.7 Retrieve a localized string

```js
tm.getLocalizedString("label.revenue", {
  language: "de"
});
```

Result:

```text
Umsatz
```

This convenience API shall apply to literal text resources.

### 39.8 Resolve resource metadata

```js
tm.resolveResource("label.revenue", {
  language: "de-DE"
});
```

The result should identify:

- Resolved content.
- Requested language.
- Actual language.
- Resource type.
- Catalog identity.
- Fallback status.

### 39.9 Format a localized message

```js
tm.formatMessage("field.revenue", {
  language: "de",
  arguments: {
    amount: 564.33,
    currency: "USD"
  }
});
```

### 39.10 Retrieve structured localized content

```js
tm.formatMessageToParts("field.revenue", {
  language: "de",
  arguments: {
    amount: 564.33,
    currency: "USD"
  }
});
```

### 39.11 Register resources

```js
tm.registerCatalog({
  id: "publisher-finance",
  locale: "es",
  resources: {
    "label.revenue": {
      type: "text",
      text: "Ingresos"
    }
  }
});
```

Resource registration should support explicit catalog identity, scope, versioning, and override permissions.

### 39.12 Register a resource provider

```js
tm.registerResourceProvider(provider);
```

The provider contract shall permit integration with existing application localization systems.

It should communicate resource identity, type, requested and resolved language, catalog scope, version, and fallback status.

### 39.13 Register a default role resolver

```js
tm.registerRoleResolver(roleResolver);
```

A host may provide an environment-level default resolver.

### 39.14 Register a default icon resolver

```js
tm.registerIconResolver(iconResolver);
```

### 39.15 Supply per-message resolvers

```js
const result = tm.formatToParts(message, {
  variables,
  context,
  roleResolver,
  iconResolver
});
```

Per-message resolvers shall permit context-specific interpretation without requiring changes to global TM state.

### 39.16 Discover capabilities

```js
tm.getAvailableFunctions();
tm.getAvailableMarkup();
tm.getAvailableLanguages();
tm.getAvailableProfiles();
```

Where host-supplied descriptors are available:

```js
tm.getAvailableRoles({ context });
tm.getAvailableIcons({ context });
```

Capability discovery should support authoring environments and external interoperability.

### 39.17 Validate a message

```js
const diagnostics = tm.validate(template, {
  format: "tm",
  variables: variableContract,
  context,
  target: rendererCapabilities
});
```

Validation may incorporate host-supplied role and icon descriptors.

### 39.18 Register trusted extensions

```js
tm.registerFunction("example:measurement", handler);
```

Additional functions and resolvers may be registered by trusted application code.

Serialized messages shall not define executable JavaScript functions.

## 40. ParaCharts Semantic Templates

ParaCharts shall integrate TM through an application-specific semantic adapter.

### 40.1 Semantic context resolution

ParaCharts shall resolve chart information into documented template variables.

TM shall receive resolved variables rather than directly query the chart's internal object model.

### 40.2 Initial datapoint variables

| Variable | Meaning |
|---|---|
| `$chartTitle` | Localized chart title |
| `$series` | Controlled series reference |
| `$seriesName` | Localized series display name |
| `$seriesShortName` | Localized abbreviated series name |
| `$seriesSpokenName` | Localized spoken series name |
| `$seriesId` | Stable series identifier |
| `$category` | Localized associated category |
| `$x` | Horizontal-axis value |
| `$y` | Vertical-axis value |
| `$value` | Primary semantic value, where unambiguous |
| `$unit` | Unit of measurement |
| `$unitSymbol` | Compact unit symbol |
| `$currency` | Currency identifier |
| `$pointLabel` | Author-provided datapoint label |
| `$pointIndex` | Zero-based datapoint index |
| `$pointPosition` | One-based datapoint position |
| `$pointCount` | Number of relevant datapoints |
| `$valueStatus` | Availability or qualification |

The distinction between `$value`, `$x`, and `$y` shall be meaningful.

For multidimensional charts without an unambiguous primary value, `$value` must not silently select an arbitrary dimension.

### 40.3 Additional semantic contexts

| Context | Example information |
|---|---|
| Chart | Title, subtitle, chart type, source |
| Series | Name, unit, count, total, mean, extrema |
| Datapoint | Coordinates, value, category, metadata |
| Axis | Name, unit, scale, domain |
| Axis tick | Tick value, position, granularity |
| Group | Name, count, total, proportion |
| Trend segment | Start, end, duration, change, direction |
| Cluster | Name, count, centroid, dispersion |
| Marker | Name, kind, reference value, bounds |
| Range | Lower bound, upper bound, width |
| Comparison | Difference, ratio, relative change |
| Annotation | Title, content, associated object |

Not all properties shall be available in every chart or context.

### 40.4 Supplementary metadata

Authors should be able to expose additional semantic metadata as template variables.

```text
# {$seriesName}
**Units sold:** {$value :integer}
[.primary-value {$revenue :currency currency=USD}]
**Region:** {$region}
```

Revenue and region may originate from supplementary datapoint metadata rather than plotted dimensions.

Custom variable definitions should include:

- Stable variable name.
- Localizable description.
- Semantic type.
- Source binding.
- Availability.
- Unit or currency.
- Optional default formatting.
- Localization behavior.

Custom variables shall not silently shadow reserved variables.

### 40.5 Variable discovery

ParaCharts shall expose a discoverable vocabulary for each semantic context.

```js
chart.getTemplateVariables({
  context: "datapoint",
  id: pointId
});
```

### 40.6 Role and icon vocabularies

ParaCharts shall define the role and icon vocabularies appropriate to its supported contexts.

An initial implementation may provide a modest shared vocabulary for common chart information.

Additional vocabularies may be associated with:

- Particular chart types.
- Financial charts.
- Clinical charts.
- Statistical charts.
- Scientific charts.
- Educational charts.
- Publisher-specific conventions.

The precise vocabulary is outside the core TM specification.

ParaCharts should reuse its existing icon library and styling infrastructure.

### 40.7 Chart-specific convenience APIs

ParaCharts may provide convenient wrappers around TM.

```js
chart.formatProperty(pointId, "value", {
  profile: "spoken"
});
```

```js
chart.formatTemplate(template, {
  context: {
    type: "datapoint",
    id: pointId
  }
});
```

```js
chart.formatTemplateToParts(template, {
  context: {
    type: "datapoint",
    id: pointId
  }
});
```

These wrappers shall use the shared TM implementation rather than duplicate functionality.

## 41. ParaCharts configuration

Templates should be assignable to chart components through serializable configuration.

```json
{
  "templates": {
    "datapointPopup": {
      "format": "tm",
      "version": "1",
      "profile": "detailed",
      "template": "# {$seriesName},,[.caption {$category}],,,[.primary-value {$value :number maximumFractionDigits=2}]"
    },
    "xAxisTick": {
      "format": "tm",
      "version": "1",
      "profile": "compact",
      "template": "**{$tickValue :tm:date pattern=|MMM|}**,,{$tickValue :tm:date pattern=|yyyy|}"
    },
    "legendLabel": {
      "format": "mf2",
      "template": "{$seriesShortName}"
    },
    "seriesPopup": {
      "messageId": "popup.series.summary",
      "profile": "detailed"
    }
  }
}
```

This structure is illustrative and shall be reconciled with the existing ParaCharts configuration schema.

### 41.1 Inline and referenced messages

A template definition shall specify either:

- An inline template.
- A resource identifier.

An explicitly identified fallback may also be supplied.

Conflicting source definitions shall produce a validation diagnostic.

### 41.2 Programmatic overrides

```js
chart.setTemplate("datapointPopup", {
  format: "tm",
  template: "# {$seriesName},,[.primary-value {$value}]"
});
```

Applications should be able to restore default templates without reconstructing them.

### 41.3 Reusable templates

Authors should be able to define named templates and assign them to multiple compatible components.

Catalog-backed templates may resolve to different localized messages at runtime.

### 41.4 Backward compatibility

Existing charts without customized templates or additional localization resources shall retain their existing default presentation.

Adoption of TM shall not require existing chart definitions to be rewritten.

## 42. ParaCharts presentation integration

### 42.1 Component capabilities

| Component | Potential TM capabilities |
|---|---|
| Popup | Full supported presentation vocabulary |
| Tooltip | Structured text, emphasis, roles, icons, line breaks |
| Axis tick | Text, emphasis, roles, line breaks |
| Axis title | Text, emphasis, roles, line breaks |
| Legend | Text, emphasis, roles, icons |
| Datapoint label | Text, emphasis, roles, icons |
| Annotation | Structured content |
| Description | Localized semantic messages |
| Narrative tour | Localized structured messages |

Popups and tooltips shall be the initial implementation target.

### 42.2 Presentation modes and chart styles

Formatting profiles and host-defined roles should integrate with existing ParaCharts presentation modes and chart styles.

A minimal presentation may favor compact values, abbreviated names, and reduced visual ornamentation.

A more explicit presentation may favor expanded units, complete names, or additional precision.

Changing presentation mode shall not require changing underlying data or semantic structure.

TM shall not introduce a competing chart-style engine.

### 42.3 Language switching

Changing the active language should update applicable presentation without modifying:

- Dataset values.
- Semantic identifiers.
- Current navigation position.
- Selection.
- Annotation bindings.
- Navigation history.
- Semantic interaction history.

Localized labels may require layout recalculation.

### 42.4 User preferences

Language, formatting, and presentation preferences should integrate with existing ParaCharts user preferences, including preference export and import.

Chart-provided localization resources and user-selected preferences shall remain distinct.

### 42.5 Existing deterministic descriptions

Custom templates shall not automatically replace ParaCharts' deterministic semantic descriptions.

Author-selected presentation and independently generated accessible interpretation serve complementary purposes.

Users must retain the ability to independently inspect relevant chart information.

### 42.6 Parasol integration

Parasol should be able to use TM without inheriting ParaCharts-specific semantic variables, roles, or icons.

Different graphic types and subject domains may supply independent semantic adapters and resolver vocabularies.

TM should not require modification when a new domain-specific vocabulary is introduced.

## 43. Example applications

The following examples use illustrative host-defined roles and icon names. They do not establish standardized TM vocabularies.

### 43.1 Financial popup

```text
# {$seriesName}
[.caption [@calendar] {$date :tm:date skeleton=yMMMM}]

[.primary-value {$revenue :currency currency=USD}]
[.change [@auto] {$annualChange :percent signDisplay=always}]

**{|label.unitsSold| :tm:msg}:** {$units :integer}
**{|label.marketShare| :tm:msg}:** {$marketShare :percent maximumFractionDigits=1}

[.source {$source}]
```

### 43.2 Scientific popup

```text
# {$seriesName}
[.caption {$date :tm:date skeleton=yMMMM}]

[.primary-value {$value :number minimumFractionDigits=2 maximumFractionDigits=2} {$unitSymbol}]

[.uncertainty **{|label.uncertainty| :tm:msg}:** ±{$uncertainty} {$unitSymbol}]
[.reference **{|label.baseline| :tm:msg}:** {$baseline} {$unitSymbol}]
```

### 43.3 Clinical measurement

```text
# {$measurementName}

[.primary-value .classification [@auto] {$value} {$unitSymbol}]

[.reference {|label.referenceRange| :tm:msg}: {$lowerBound}–{$upperBound}]
```

The host-defined classification role may use the supplied clinical context to interpret the measurement.

TM shall not infer clinical reference ranges.

### 43.4 Statistical summary

```text
# {$groupName}
{|field.observationCount| :tm:msg count=$count}

**{|label.median| :tm:msg}:** [.primary-value {$median :number maximumFractionDigits=1}]
**{|label.mean| :tm:msg}:** {$mean :number maximumFractionDigits=1}
**{|label.interquartileRange| :tm:msg}:** {$q1}–{$q3}
**{|label.minimumMaximum| :tm:msg}:** {$minimum}–{$maximum}
```

### 43.5 Multiline temporal axis label

```text
**{$tickValue :tm:date pattern=|MMM|}**,,[.year {$tickValue :tm:date pattern=|yyyy|}]
```

### 43.6 Numerical axis label

```text
{$tickValue :tm:number notation=compact maximumSignificantDigits=3}
```

### 43.7 Legend label

```text
{$series :tm:name variant=short} ({$seriesTotal :number maximumFractionDigits=1})
```

### 43.8 Marker label

```text
[.marker **{$markerName}:** {$markerValue} {$unitSymbol}]
```

### 43.9 Trend segment

```text
# {$seriesName}
{$segmentStart :date} – {$segmentEnd :date}

[.change [@auto] {$segmentChange :number signDisplay=always}]
```

The host shall supply the relevant interpretation of the change, including units and domain context.

### 43.10 Bilingual mathematical terminology

```text
# {|label.median| :tm:msg language=en}
[.translation {|label.median| :tm:msg language=es}]

[.primary-value {$median :number maximumFractionDigits=2}]
[.definition {|explanation.median| :tm:msg language=es}]
```

### 43.11 Reusable publisher-defined popup

```text
# {$seriesName}
[.caption {$category}]

{|field.revenue| :tm:msg amount=$revenue currency=$currency}
{|field.marketShare| :tm:msg ratio=$marketShare}
{|field.yoyChange| :tm:msg change=$yoyChange}
```

Referenced messages may contain their own role spans and icons.

### 43.12 Chemistry information panel

```text
# {$compoundName}
[.formula {$chemicalFormula}]

**{|label.molecularMass| :tm:msg}:** {$molecularMass} {$unitSymbol}
[.classification {$compoundClass}]

[.source {$source}]
```

### 43.13 Process diagram

```text
# {$stepName}

[.status [@auto] {$stepStatus}]
{$description}

[.reference {$prerequisiteDescription}]
```

### 43.14 Multiple-operand comparison

```text
[.comparison {$referenceValue} versus {$observedValue}]
```

The host defines whether this role evaluates equality, deviation, relative magnitude, or another relationship.

### 43.15 Independent value-sensitive spans

```text
Revenue: [.change [@auto] {$revenueChange :percent}]
Expenses: [.change [@auto] {$expenseChange :percent}]
```

Each role occurrence is resolved independently.

All referenced variables, roles, icons, and resources must be supplied by the corresponding application context and resource providers.

---

# Part VIII. Reliability, authoring, and implementation

## 44. Data integrity and accessibility safeguards

### 44.1 Non-destructive formatting

Formatting and presentation resolution shall not alter values used for:

- Plotting.
- Statistical analysis.
- Sorting.
- Ranking.
- Comparisons.
- Trend analysis.
- Marker evaluation.
- Semantic interaction logging.

Calculations shall use underlying semantic values rather than formatted strings.

### 44.2 Distinguishability

Consuming applications should detect situations in which formatting makes distinct values indistinguishable.

For example, adjacent axis ticks may round to the same displayed number.

For automatically selected formatting, ParaCharts may increase precision.

For explicitly authored formatting, ParaCharts should warn rather than silently disregard the author's instructions.

Similar checks may apply to abbreviated or localized names.

### 44.3 Measurement precision

Where measurement precision is available, authoring tools should warn about formatting that implies unwarranted precision.

Exact-value inspection shall remain available for legitimately available source values.

### 44.4 Role and formatting consistency

A role may resolve a small negative value as a decrease even when the formatted representation rounds to zero.

The application should be able to detect and resolve potentially misleading combinations of:

- Underlying value.
- Formatted value.
- Resolved role state.
- Selected icon.
- Visual or spoken presentation.

The underlying semantic state shall not be falsified merely to match a rounded representation.

A host may respond by increasing precision, clarifying wording, or using another appropriate presentation.

### 44.5 Semantic accuracy

Formatting, localization, and presentation shall preserve distinctions between:

- Zero and missing data.
- Proportions and percentages.
- Relative changes and percentage-point changes.
- Measurements and estimates.
- Absolute and relative time.
- Currency amounts and converted currency amounts.
- Numeric values and their units.
- Different entities sharing the same localized name.
- Mathematical direction and domain-specific desirability.

### 44.6 Localization integrity

Translations shall preserve semantic meaning.

Translated terminology must refer to the same concepts, entities, units, and relationships as the source.

Automated validation may identify structural and type-related problems but cannot guarantee linguistic accuracy.

Human translation review remains important, particularly for educational, scientific, financial, and regulatory content.

### 44.7 Presentation integrity

Role and icon resolution must not create misleading implications.

For example, an application should not automatically present every increase as favorable.

The meaning of presentation roles shall be documented by the host.

### 44.8 Independent inspection

Author-selected templates and presentation roles must not prevent independent access to relevant semantic information.

## 45. Validation and error handling

TM shall support validation during authoring, compilation, resource loading, and runtime evaluation.

| Diagnostic | Example |
|---|---|
| Invalid MF2 syntax | Malformed expression |
| Unknown variable | Undeclared input |
| Unknown function | Unregistered formatter |
| Invalid option | Negative decimal precision |
| Type mismatch | Applying date formatting to currency |
| Missing metadata | Unidentified currency |
| Invalid delimiter | Four consecutive commas |
| Unbalanced emphasis | Missing closing marker |
| Invalid markup | Inconsistent nesting |
| Invalid role syntax | Malformed role span |
| Unknown role | Role unavailable in active context |
| Invalid role operand | Unexpected semantic type |
| Role resolver failure | Resolver throws an exception |
| Invalid icon syntax | Malformed icon expression |
| Unknown icon | Icon unavailable in active context |
| Unsupported structure | Heading in a text-only target |
| Unknown resource | Missing resource identifier |
| Missing translation | Unavailable language |
| Invalid translation | Undeclared variable |
| Argument mismatch | Missing required parameter |
| Circular reference | Recursive message reference |
| Resource collision | Conflicting resource definitions |

Applications may add domain-specific diagnostics, including:

- Unavailable semantic properties.
- Indistinguishable formatted values.
- Unsupported component presentation.
- Misleading measurement precision.
- Incompatible measurement units.
- Misleading role and formatting combinations.

### 45.1 Diagnostic severity

Diagnostics should distinguish:

- Errors.
- Warnings.
- Informational notices.

Invalid syntax may prevent compilation.

An unresolved role may permit ordinary rendering with a warning.

An automatic icon that is unavailable in the current state may be omitted without an error.

### 45.2 Source locations

Diagnostics shall identify original source locations wherever possible.

For referenced messages, diagnostics should identify the originating resource and reference chain.

For role and icon diagnostics, the corresponding span or placeholder should be identifiable.

### 45.3 Runtime fallback

TM shall report failures in structured form.

Consuming applications shall determine their appropriate fallback presentation.

ParaCharts should fall back to its default component presentation when a custom template cannot be evaluated safely.

Role or icon resolution failures alone should not ordinarily invalidate an otherwise usable message.

### 45.4 Distinct failure states

The implementation shall distinguish:

- Missing semantic data.
- Missing resources.
- Missing translations.
- Invalid formatting.
- Compilation errors.
- Evaluation errors.
- Role-resolution errors.
- Icon-resolution errors.
- Unsupported renderer capabilities.

These states shall not be collapsed into a single missing-value representation.

## 46. Security and privacy

Templates and localization resources shall be treated as potentially untrusted input.

TM shall not support:

- Arbitrary JavaScript execution.
- `eval`.
- Unrestricted object-property traversal.
- DOM manipulation.
- Arbitrary HTML injection.
- Inline executable CSS or script.
- Unrestricted network requests.
- Arbitrary access to application state.
- Executable formatter or resolver definitions within serialized templates.

### 46.1 Controlled extensions

Formatting functions, resource providers, role resolvers, and icon resolvers shall be supplied through controlled interfaces.

Trusted programmatic consumers may register additional extensions.

### 46.2 Literal content protection

Substituted values and literal resources shall not be reparsed as template source, Markdown, HTML, role declarations, icon expressions, or executable code.

### 46.3 Resource isolation

Resource lookup shall respect catalog scopes, namespaces, and access permissions.

A template must not gain unrestricted access to application resources.

### 46.4 Role isolation

Role identifiers shall be passed to controlled host resolvers.

A role identifier shall not automatically grant access to:

- Application object properties.
- DOM elements.
- Global variables.
- Arbitrary functions.
- Filesystem resources.

### 46.5 Icon isolation

Icon identifiers shall be resolved through trusted host mechanisms.

An icon expression shall not directly initiate external resource retrieval or interpret its identifier as executable markup.

### 46.6 Resource limits

The implementation shall impose reasonable limits on:

- Message size.
- Markup nesting.
- Role nesting.
- Number of role occurrences.
- Reference depth.
- Number of referenced resources.
- Expanded output size.
- Formatting and resolution complexity.

Circular references shall be detected safely.

### 46.7 Local processing

TM shall support local processing when required data and resources are available.

Formatting, localization, and presentation resolution shall not inherently require transmitting semantic data or user preferences to an external service.

Resource loading and optional translation services shall remain separately controlled operations.

## 47. Performance

Templates should be compiled once and reused.

Runtime formatting should not repeatedly parse original templates.

The implementation should consider:

- Compiled-template caching.
- Compiled-resource caching.
- Formatter-instance caching.
- Resource-lookup caching.
- Efficient variable resolution.
- Efficient typed-operand association.
- Lazy resolution of expensive values.
- Batched formatting.
- Preloading frequently used resources.
- Cache invalidation.
- Dependency and bundle-size constraints.

### 47.1 Dependency strategy

Existing MF2 and `Intl` facilities should be reused wherever practical.

Additional dependencies should be evaluated for:

- Standards coverage.
- Bundle size.
- Runtime performance.
- Browser compatibility.
- Licensing.
- Maintenance.
- Extensibility.

### 47.2 Language switching

Changing language should invalidate affected localized output without unnecessarily invalidating language-independent semantic structures.

### 47.3 Resource loading

Applications may supply separately loadable language bundles.

Resource loading should ordinarily occur outside latency-sensitive formatting operations.

The implementation shall avoid initiating network requests during high-frequency template evaluation.

### 47.4 Role resolution

Role resolution should occur only for spans present in evaluated content.

TM should not invoke resolvers for unselected message variants.

Caching of resolved role results shall account for changes in:

- Operands.
- Resolution context.
- Localization settings.
- Resolver configuration.

TM shall not assume that two identical numeric values necessarily produce identical role results in different contexts.

### 47.5 ParaCharts performance

TM should be lightweight enough for frequent datapoint inspection, keyboard navigation, pointer movement, axis rendering, and chart animation.

Performance tests shall measure realistic repeated-evaluation workloads rather than compilation alone.

## 48. ParaSmith authoring environment

ParaSmith should provide a dedicated Semantic Template editor built upon TM's public APIs.

### 48.1 Template editing

Potential capabilities include:

- Single-line and multiline editing.
- Syntax highlighting.
- Variable autocomplete.
- Formatting-function autocomplete.
- Type-aware option suggestions.
- Context-specific documentation.
- Live visual preview.
- Plain-text preview.
- Spoken preview.
- Locale switching.
- Formatting-profile selection.
- Validation diagnostics.
- Semantic variable inspection.
- Preset templates.
- Compact and multiline conversion.

### 48.2 Ordinary formatting controls

Common customization tasks should also be available through ordinary controls.

Authors should be able to select:

- Decimal places.
- Significant digits.
- Currency representation.
- Date styles.
- Units.
- Name variants.
- Heading levels.
- Emphasis.
- Line organization.
- Available semantic roles.
- Available icons.

These controls should generate or modify the same underlying declarative templates used by manual authors.

### 48.3 Role and icon discovery

The editor should be able to request available roles and icons from the active host context.

It should not rely on a universal TM vocabulary.

Role suggestions may differ according to graphic type, chart type, subject domain, component, and publisher configuration.

### 48.4 Value-sensitive previews

The authoring environment should support previewing the effects of roles using representative values.

For example, an author may inspect how a financial change role behaves for positive, negative, and zero values.

A clinical role may require additional representative contextual metadata.

The preview mechanism should use the same role resolvers as runtime presentation.

### 48.5 Localized resource selection

The editor should allow authors to:

- Search existing resources.
- Insert resource references.
- Define new resources.
- View translations.
- Inspect terminology definitions.
- Select reusable messages.
- Configure message arguments.
- Inspect catalog precedence and fallback.

### 48.6 Localization management

ParaSmith should provide a consolidated view of translatable graphic content.

Potential resource groups include:

- Titles and subtitles.
- Series names.
- Category names.
- Axis titles.
- Marker names.
- Annotations.
- Popup templates.
- Accessible descriptions.
- Narrative tours.
- Instructional terminology.

### 48.7 Translation coverage

The authoring environment should distinguish:

- Available translations.
- Missing translations.
- Outdated translations.
- Intentional source-language reuse.
- Language-independent symbols.
- Resources not requiring translation.

### 48.8 Translation workflows

Potential workflows include:

- Extracting translatable resources.
- Exporting resources for translation.
- Importing translated resources.
- Preserving variable and markup integrity.
- Preserving role and icon identifiers.
- Providing translator notes.
- Tracking translation revisions.
- Validating translated messages.
- Previewing translations in the graphic.

Established translation-exchange standards, particularly XLIFF, should be investigated before introducing a proprietary exchange format.

Translators should not need to manipulate chart data or understand internal rendering implementation.

## 49. Implementation phases

### Phase 0: Technical investigation

- Review the existing Templum library with Simon.
- Evaluate whether TM should extend Templum or operate as a companion library.
- Review existing ParaCharts localization infrastructure.
- Review existing ParaCharts styling and icon infrastructure.
- Evaluate MF2 implementations.
- Pin an initial MF2 specification revision.
- Investigate custom formatting functions.
- Investigate structured message output.
- Investigate resource composition.
- Prototype typed-operand association within markup spans.
- Verify that role resolution can operate on evaluated MF2 content.
- Investigate preservation of operand provenance through custom functions and referenced messages.
- Measure dependency and bundle-size implications.
- Establish initial public interfaces.

The investigation should focus on reuse and compatibility before committing to new implementations.

### Phase 1: TM foundation and ParaCharts popup customization

- Shared TM formatting service.
- Native MF2 support.
- TM authoring syntax.
- Heading and emphasis markup.
- Double-comma and triple-comma delimiters.
- Semantic role spans.
- Multiple and nested roles.
- Named icons.
- Automatically resolved icons.
- Host-defined role and icon resolvers.
- Typed-operand association within individual spans.
- Structured role and icon output.
- Compilation and validation.
- Typed numeric formatting.
- Currency and percentage formatting.
- Initial temporal formatting.
- Localized resource resolution.
- Localized literal-string references.
- Localized complete-message references.
- Localized semantic name variants.
- Deterministic locale fallback.
- Structured content with language metadata.
- Basic plain-text and visual rendering.
- Standalone public API.
- ParaCharts semantic context adapter.
- Initial datapoint variable vocabulary.
- Initial ParaCharts role and icon vocabulary.
- Popup and tooltip customization.
- Language switching without loss of navigation state.

### Phase 2: Reusable messages and chart-wide presentation

- Parameterized localized messages.
- Structured message composition.
- Formatting profiles and inheritance.
- Axis tick and title templates.
- Legend templates.
- Datapoint label templates.
- Multiline SVG text layout.
- Expanded numerical and temporal formatting.
- Unit formatting.
- Distinguishability diagnostics.
- Organization and publisher catalogs.
- External resource providers.
- Expanded role and icon discovery.
- ParaSmith template editor.

### Phase 3: Expanded contexts and localization workflows

- Series and group summaries.
- Trend segment and cluster templates.
- Marker and annotation templates.
- Comparisons and derived statistics.
- Additional chart-domain role vocabularies.
- Localized spoken templates.
- Tour Guide integration.
- Translation coverage reporting.
- Translation import and export.
- Bilingual presentation.
- External publishing and export applications.

### Phase 4: Broader interoperability

- Additional independent TM consumers.
- Parasol integration.
- Domain-specific semantic adapters.
- Domain-specific role and icon vocabularies.
- JIM representation and association conventions.
- Interoperable function and markup registries.
- Additional renderers.
- Alignment with emerging native MF2 runtime APIs.

The architectural contracts for structured composition, resource providers, formatting profiles, and host-defined resolution should be established early, even where full implementation is deferred.

Distributed role evaluation is not assigned to a particular implementation phase. It shall be reconsidered only when actual use cases justify it.

## 50. Acceptance criteria

### 50.1 TM foundation

The initial implementation shall demonstrate that:

1. TM operates without ParaCharts or JIM.
2. The core formatter operates without a DOM.
3. Native MF2 syntax is processed without TM shorthand interpretation.
4. TM templates compile into valid MF2 representations.
5. Standard MF2 selection behavior is preserved.
6. Standard and namespaced formatting functions remain distinguishable.
7. Double commas and actual newlines produce equivalent hard line breaks.
8. Triple commas and blank lines produce equivalent paragraph breaks.
9. Quoted literal expressions protect presentation delimiters.
10. Heading and emphasis syntax produces structured content.
11. Substituted values cannot introduce unintended formatting.
12. Compiled templates can be reused without repeated parsing.
13. Invalid templates produce actionable diagnostics.

### 50.2 Formatting

14. Numerical values support explicit rounding and precision.
15. Currency formatting preserves currency identity.
16. Percentage formatting avoids accidental double scaling.
17. Formatting does not alter source values.
18. Partial temporal values do not require fabricated semantic components.
19. Missing values remain distinguishable from zero.
20. Qualified values retain their qualifications.

### 50.3 Localization

21. Templates can reference localized strings by stable identifiers.
22. Localized resources resolve according to active language.
23. Literal localized strings cannot introduce unintended formatting.
24. Complete templates can be resolved from catalogs.
25. Localized names preserve semantic identity.
26. Missing translations invoke predictable fallback.
27. Fallback content retains actual language metadata.
28. Formatting locale can be distinguished from content language.
29. Message grammar remains consistent with resolved message language.

### 50.4 Semantic roles

30. TM supports role spans without mandating a role vocabulary.
31. Hosts can define their own role resolvers.
32. Different resolution contexts can interpret the same role differently.
33. Multiple roles can be applied to one span.
34. Role nesting is preserved in structured output.
35. Role resolvers receive underlying typed operands.
36. A role resolver can receive multiple operands in content order.
37. Repeated role occurrences resolve independently.
38. Unrecognized roles do not prevent ordinary content rendering.
39. Role states are preserved independently of concrete visual styling.
40. Role resolution does not require modification of TM when a host introduces a new vocabulary.
41. Per-message resolvers can override environment defaults.

### 50.5 Icons

42. Templates can insert explicitly named icons.
43. Role resolvers can supply context-dependent icon identifiers.
44. Automatic icons resolve from the nearest enclosing role span.
45. Multiple role-provided icons follow deterministic declaration-order selection.
46. Missing automatic icons do not prevent content rendering.
47. Icon identifiers remain independent of particular graphical assets.
48. Informative icons can supply localized accessible equivalents.
49. Icon resolution does not require TM to mandate an icon vocabulary.

### 50.6 ParaCharts integration

50. Authors can customize datapoint popups without JavaScript.
51. ParaCharts supplies documented semantic contexts.
52. Internal and external consumers use the same TM implementation.
53. Language switching preserves semantic navigation position.
54. Existing charts retain default presentation without customization.
55. Custom templates do not remove independent semantic inspection.
56. Existing localization, styling, and icon infrastructure is reused where appropriate.
57. Role-associated styling respects user accessibility preferences.
58. Essential information remains understandable without color.
59. Presentation roles do not require misuse of structural heading levels.

### 50.7 Subsequent implementation criteria

60. Parameterized messages can be reused across unrelated templates.
61. Structured submessages preserve markup, roles, icons, and semantic provenance.
62. Circular references are detected safely.
63. Publisher catalogs provide shared terminology.
64. External applications can supply resource providers.
65. Translation coverage can be inspected.
66. Multiple languages can appear within one graphic.
67. Axis formatting detects indistinguishable labels.
68. Translation resources can be exchanged without changing semantic bindings.
69. TM supports consumers outside the Fizz application ecosystem.

## 51. Testing requirements

### 51.1 Syntax

Tests shall cover:

- Empty messages.
- Heading levels.
- Nested emphasis.
- Emphasis spanning MF2 expressions.
- Comma delimiters.
- Literal delimiters.
- Actual newlines.
- Blank lines.
- Whitespace around delimiters.
- Mixed compact and multiline authoring.
- Platform-specific line endings.
- Complex MF2 messages.
- Native MF2 markup.
- Invalid markup nesting.
- Substituted values containing markup-like text.

### 51.2 Role syntax

Tests shall cover:

- Single roles.
- Multiple roles.
- Nested roles.
- Roles containing literal text.
- Roles containing MF2 expressions.
- Roles containing emphasis.
- Roles containing explicit and automatic icons.
- Ordinary square brackets.
- Escaped or quoted bracket characters.
- Invalid role identifiers.
- Unclosed role spans.
- Invalid role placement.
- Role spans crossing prohibited structural boundaries.

### 51.3 Role resolution

Tests shall cover:

- Roles requiring no operands.
- Roles requiring one operand.
- Roles accepting multiple operands.
- Operand order.
- Nested span operand association.
- Repeated variable occurrences.
- Missing and qualified values.
- Invalid operand types.
- Zero, negative zero, and non-finite numbers.
- Values rounded to zero.
- Unknown roles.
- Resolver failures.
- Different resolvers for identical messages.
- Per-message resolver overrides.
- Independent repeated role occurrences.
- MF2 local variables.
- Selected and unselected message variants.
- Custom formatting functions.
- Referenced message composition.

### 51.4 Icon resolution

Tests shall cover:

- Explicit icon identifiers.
- Automatic icon placeholders.
- Multiple role-provided icon candidates.
- Nested role spans.
- Missing automatic icons.
- Automatic icons outside role spans.
- Unknown explicit icons.
- Localized icon equivalents.
- Icon placement.
- Decorative and informative icon treatment.
- Text-only rendering.

### 51.5 Formatting

Tests shall cover:

- Positive and negative values.
- Negative zero.
- Large and small magnitudes.
- Decimal rounding.
- Significant digits.
- Currency-specific precision.
- Percentage scaling.
- Scientific notation.
- Missing and qualified values.
- Partial dates.
- Temporal intervals.
- Calendar differences.
- Time-zone differences.

### 51.6 Localization

Representative test languages should include English, Spanish, German, French, Mandarin Chinese, Arabic, and Hindi.

Coverage should include:

- Decimal and grouping conventions.
- Numbering systems.
- Currency placement.
- Plural categories.
- Variable reordering.
- Script-specific locale matching.
- Mixed-language content.
- Right-to-left content.
- Missing translations.
- Name fallback.
- Catalog precedence.
- Separate grammatical and formatting locales.
- Language switching.
- Localized icon equivalents.
- Role and icon preservation through translation.

### 51.7 Resource composition

Tests shall cover:

- Literal resources.
- Complete-message references.
- Parameterized references.
- Missing arguments.
- Invalid argument types.
- Nested references.
- Circular references.
- Structured output preservation.
- Resource revisions.
- Resource fallback.
- Role and icon resolution within referenced messages.

### 51.8 Renderer equivalence

Equivalent semantic content should be tested across supported renderers.

Visual, plain-text, accessible, and spoken representations need not be identical.

They must preserve relevant semantic information.

Tests should specifically verify:

- Meaningful presentation without color.
- Appropriate heading semantics.
- User typography overrides.
- Informative icon alternatives.
- Avoidance of redundant spoken announcements.
- Graceful degradation when role vocabularies differ.

### 51.9 Standards conformance

The implementation should incorporate MF2 conformance tests appropriate to the pinned specification revision.

TM-specific syntax and extensions shall have independent test coverage.

Golden-output tests for localized formatting should identify relevant locale-data and runtime versions where exact reproducibility matters.

### 51.10 Security and performance

Tests shall cover:

- Markup injection through variables.
- Markup injection through translations.
- Unauthorized resource access.
- Invalid role and icon identifiers.
- Excessive nesting.
- Circular references.
- Oversized output.
- Repeated evaluation.
- Formatter caching.
- Role-resolution caching.
- Context changes.
- Resource invalidation.
- Standalone operation.

## 52. Open design questions

### 52.1 Templum integration

- Which parts of the existing Templum implementation can be reused?
- Should TM extend Templum or operate as a companion library?
- Which existing conventions should be retained?
- Should compilation and rendering utilities be shared?
- What package and repository organization is appropriate?

### 52.2 Standards and dependencies

- Which MF2 implementation should be selected?
- Which specification revision should be pinned?
- Which MF2 formatting functions are adequately implemented?
- Which options require TM adapters?
- How should LDML patterns and skeletons be implemented?
- How should partial temporal values be represented?
- How should independent grammatical and formatting locales be supported?

### 52.3 Localization

- How much of the resource infrastructure already exists in ParaCharts?
- What resource-provider contract would minimize integration work?
- How should resource namespaces and permissions be represented?
- Which function options should be reserved for message resolution rather than message arguments?
- How should stale translations and resource revisions be tracked?
- Which translation-exchange formats should be supported?

### 52.4 Semantic values and operand provenance

- What generic value-descriptor contract should TM use?
- How should semantic provenance be represented?
- Which name-variant conventions should be standardized?
- How should qualified and missing values interact with native MF2 functions?
- Which formatting metadata should accompany structured output?
- Can the selected MF2 implementation expose original typed operands reliably?
- How should operand associations survive local variables, custom functions, and structured submessages?

### 52.5 Role and icon contracts

- What are the final TypeScript interfaces for role and icon resolution?
- How should host resolvers return structured diagnostics?
- How should unresolved roles be distinguished from incompatible operands?
- What minimal metadata should role and icon descriptors expose?
- How should application-provided role registries integrate with existing style systems?
- Which initial role and icon vocabulary should ParaCharts provide?

These are implementation questions, not reasons to define a universal TM role or icon vocabulary.

### 52.6 Compilation and rendering

- Should structured output directly extend MF2 formatted parts or use a separate rich-content model?
- Can the selected MF2 implementation preserve structured submessages?
- Which additional Markdown-derived constructs are useful?
- How should unknown native markup be represented?
- How should renderer capabilities be declared?
- What should be the precise grammar for nested emphasis, role spans, and mixed structural delimiters?

### 52.7 ParaCharts integration

- Which semantic variables should be reserved across chart types?
- How should supplementary metadata be bound?
- How should formatting profiles interact with existing configuration and preferences?
- Which default chart presentations should migrate to TM?
- How should popup templates interact with self-voicing?
- Which components should support rich SVG content?
- How should domain-specific role vocabularies be organized?

### 52.8 JIM interoperability

- How should TM definitions be associated with JIM semantic objects?
- Which parts of TM should JIM recognize?
- Should JIM support alternative message-formatting systems?
- How should compatible applications discover supported TM extensions?
- Which conventions should remain application-specific?

## 53. Deferred capabilities and non-goals

### 53.1 Intentionally deferred capabilities

The following shall not be required by the initial implementation:

- Distributed role evaluation.
- Named evaluation groups.
- Implicit operand grouping across spans.
- Position-sensitive role declarations.
- Cross-span role dependencies.
- Multiline role spans.
- Dedicated block-level role syntax.
- Author-defined executable role rules.

These capabilities may be reconsidered when justified by concrete use cases.

### 53.2 Non-goals

TM is not intended to provide:

- A general-purpose programming language.
- A competing replacement for MF2.
- A complete Markdown implementation.
- An arbitrary HTML templating system.
- A CSS replacement.
- A separate stylesheet language.
- A separate presentation-class mechanism.
- A universal semantic role ontology.
- A universal icon vocabulary.
- Arbitrary data transformation.
- Statistical analysis.
- Semantic inference from datasets.
- A replacement for JIM.
- A replacement for ParaActions.
- A replacement for deterministic chart descriptions.
- Automatic translation of arbitrary content.
- A general-purpose translation-management platform.
- Arbitrary runtime network requests.
- Automatic currency conversion.
- Automatic correction of inaccurate translations.

TM may integrate with independently developed systems providing these capabilities.

## 54. References

Unicode MessageFormat 2:

https://messageformat.unicode.org/

Unicode Technical Standard #35, Part 9: MessageFormat:

https://www.unicode.org/reports/tr35/tr35-messageFormat.html

Unicode CLDR 49 MessageFormat specification:

https://www.unicode.org/reports/tr35/49/tr35-messageFormat.html

Unicode CLDR 49:

https://cldr.unicode.org/downloads/cldr-49

Unicode LDML Dates:

https://www.unicode.org/reports/tr35/tr35-dates.html

Unicode LDML Numbers:

https://www.unicode.org/reports/tr35/tr35-numbers.html

ECMAScript Internationalization API:

https://tc39.es/ecma402/

Unicode MessageFormat for JavaScript:

https://messageformat.github.io/

MF2 JavaScript and TypeScript integration:

https://messageformat.unicode.org/docs/integration/js/

MF2 markup:

https://messageformat.unicode.org/docs/reference/markup/

TC39 Intl.MessageFormat proposal:

https://github.com/tc39/proposal-intl-messageformat

CommonMark:

https://spec.commonmark.org/

BCP 47 language tags:

https://www.rfc-editor.org/info/bcp47

Mozilla Fluent:

https://projectfluent.org/

XLIFF:

https://www.oasis-open.org/committees/xliff/

## 55. Longer-term architectural role

Templum Messages should establish an independent mechanism for expressing structured semantic information across languages, formatting conventions, presentation contexts, and modalities.

Within the Fizz architecture:

- JIM represents the meaning and organization of a graphic.
- TM determines how supplied information is formatted, localized, composed, and annotated for presentation.
- Host-defined role resolvers interpret presentation significance within particular contexts.
- ParaActions describes actions and behaviors.
- Presentation modes and styles determine concrete presentation characteristics.
- ParaSmith provides authoring and editing facilities.
- ParaCharts and Parasol resolve and present domain-specific semantic information.

This separation allows the expression of information to vary independently of underlying data, semantic structure, interaction behavior, rendering technology, and domain-specific interpretation.

For ParaCharts, the immediate objective is customizable, localized, consistently formatted, context-sensitive chart information.

For TM, the broader objective is reusable messaging infrastructure that can support any application requiring rich, localized presentation of structured information.

The role and icon mechanisms are particularly important to this objective. They allow applications to introduce new forms of presentation significance without requiring TM to understand the application domain.

TM should standardize the mechanisms through which semantic presentation intent is expressed and resolved, without attempting to standardize every possible meaning of that intent.

TM should be useful without ParaCharts, Parasol, or JIM, while substantially increasing the capabilities of all three.