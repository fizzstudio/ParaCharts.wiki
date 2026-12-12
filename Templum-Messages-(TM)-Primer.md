# Templum Messages (TM)
### A primer on semantic formatting, localization, and presentation

## What is Templum Messages?

Templum Messages (TM) is a proposed lightweight, declarative language and library for presenting structured information in a human-readable form.

It builds upon Unicode MessageFormat 2 (MF2), an international standard for message formatting and localization, adding a compact Markdown-inspired syntax for organizing, emphasizing, and presenting information.

TM is intended to be independently useful across applications. Its initial application will be customizing popups, tooltips, labels, and other informational content in ParaCharts.

An author can specify what information to present, how to format it, and what significance it has, without writing JavaScript, HTML, or CSS.

## A simple example

Consider a chart containing automobile sales figures. An author might write the following template:

```
# {$seriesName}
**Units sold:** {$units :integer}
**Revenue:** {$revenue :currency currency=USD}
```

This produces:

# Toyota

**Units sold:** 3,442  
**Revenue:** $564,330.00

The template is reusable. As the user navigates between datapoints, the application supplies different values, and TM generates the corresponding content.

## Building on existing standards

Rather than invent a new formatting language, TM adopts Unicode MessageFormat 2 for:

- Variable substitution.
- Number formatting.
- Rounding and precision.
- Currency and percentage formatting.
- Date and time formatting.
- Localization.
- Pluralization.
- Conditional message selection.

TM supplements these capabilities with lightweight presentation syntax, localized resource references, extended semantic formatting, context-sensitive roles, and icons.

## Formatting values

The same underlying value can be expressed in different ways depending on the author's intentions or the user's preferences.

Given a value of 1234.5678:

| Expression | Result |
|---|---|
| `{$value :number maximumFractionDigits=2}` | 1,234.57 |
| `{$value :integer}` | 1,235 |
| `{$value :number maximumSignificantDigits=3}` | 1,230 |
| `{$value :currency currency=USD}` | $1,234.57 |
| `{$value :tm:number notation=compact}` | 1.2K |

TM also supports Unicode date formatting conventions, including LDML patterns and locale-sensitive skeletons.

Given a date in December 2026:

| Expression | Result |
|---|---|
| `{$date :tm:date pattern=yyyy}` | 2026 |
| `{$date :tm:date pattern=|MMM yyyy|}` | Dec 2026 |
| `{$date :tm:date pattern=|MMMM yyyy|}` | December 2026 |
| `{$date :tm:date pattern=|QQQ yyyy|}` | Q4 2026 |

Formatting changes the expression of a value, not the underlying data.

## Organizing information

TM uses familiar Markdown conventions for structural organization and emphasis.

```
# Primary heading
## Secondary heading
### Tertiary heading
**Strong emphasis**
*Emphasis*
```

Actual newlines introduce line breaks. Blank lines introduce paragraph breaks.

For compact authoring, TM also introduces two punctuation conventions:

- `,,` for a line break.
- `,,,` for a paragraph break.

This allows a multiline template to be expressed on a single line:

```
# {$seriesName},,{$category},,,**Value:** {$value}
```

The double comma was chosen because it visually separates components without occupying the full height of surrounding text, making compact templates easier to scan.

## Semantic presentation roles

Sometimes an author wants to make a value particularly prominent without incorrectly identifying it as a heading.

TM introduces CSS-inspired syntax for assigning semantic presentation roles:

```
[.primary-value {$value}]
```

The role tells the application that this is the primary value in the presentation. The application determines how to express that significance.

For example, it might use larger text, heavier typography, a distinct color, or greater spacing.

A template may assign multiple roles:

```
[.primary-value .change {$change :percent}]
```

Unlike CSS, TM does not define the visual properties of these roles.

Unlike a fixed semantic vocabulary, TM does not prescribe which roles applications must support.

The host application defines the vocabulary appropriate to its context.

## Value-sensitive presentation

Semantic roles can respond to the actual values being presented.

Consider:

```
[.change {$change :percent signDisplay=always}]
```

A financial application might evaluate the underlying value and render positive changes in green, negative changes in red, and unchanged values in a neutral color.

The author does not need to write conditional logic or specify individual colors.

The same role can have different interpretations in different contexts. An increase in revenue may be favorable, an increase in mortality unfavorable, and an increase in atmospheric pressure neither.

TM supplies the original typed value to the application's role resolver, rather than asking it to interpret a formatted string.

Roles can also inspect multiple values within the same span:

```
[.comparison {$referenceValue} versus {$observedValue}]
```

The application determines what comparison means in that context.

## Icons

TM allows authors to insert named icons using a compact notation:

```
[@calendar] {$date}
[@info] {$description}
[@warning] {$warningMessage}
```

Icon names are logical identifiers. The application determines their graphical representation and accessible equivalents.

An icon may also be selected automatically according to a semantic role:

```
[.change [@auto] {$change :percent}]
```

An increase might receive an upward arrow, a decrease a downward arrow, and an unchanged value a horizontal arrow.

The same role evaluation can therefore determine both the presentation of the value and the appropriate icon.

## Localization

Localization is a foundational capability of TM.

It distinguishes between:

- Formatting values according to local conventions.
- Translating labels and terminology.
- Localizing the names of semantic entities.
- Translating complete messages and templates.

Rather than embedding English labels directly, an author can reference localized resources:

```
**{|label.revenue| :tm:msg}:** {$revenue :currency currency=USD}
```

This might produce:

| Language | Result |
|---|---|
| English | Revenue: $564.33 |
| German | Umsatz: 564,33 $ |
| Spanish | Ingresos: 564,33 US$ |

The underlying currency remains US dollars regardless of language.

An entire template can also have localized variants, allowing translators to reorganize its wording, emphasis, and structure to suit their language.

## Reusable messages

Common information structures can be defined once and reused across many templates.

For example, a publisher could define a standardized message for presenting revenue, including its localized label and currency formatting.

An author could reference it as follows:

```
{|field.revenue| :tm:msg amount=$revenue currency=$currency}
```

More complex templates could combine several reusable messages:

```
# {$seriesName}

{|field.revenue| :tm:msg amount=$revenue currency=$currency}
{|field.marketShare| :tm:msg ratio=$marketShare}
{|field.yoyChange| :tm:msg change=$annualChange}
```

Updating a shared message could update its presentation across an entire collection of graphics without changing each individual template.

## Different applications, different vocabularies

TM is not intrinsically a chart templating language.

Different applications, graphic types, and subject domains can expose their own variables, roles, icons, and localized resources.

| Context | Example semantic roles |
|---|---|
| Finance | `.change`, `.variance`, `.performance` |
| Clinical data | `.classification`, `.critical`, `.reference` |
| Statistics | `.outlier`, `.uncertainty`, `.significance` |
| Education | `.definition`, `.hint`, `.answer` |
| Chemistry | `.reactant`, `.product`, `.catalyst` |
| Geography | `.destination`, `.boundary`, `.hazard` |
| Process diagrams | `.completed`, `.pending`, `.blocked` |

These are illustrative application-defined roles, not a standardized TM vocabulary.

A new application can introduce its own concepts without requiring modifications to TM itself.

## Beyond visual presentation

TM produces structured content rather than simply generating HTML or a formatted string.

The structured output preserves the information needed to express content through different modalities, including:

- Original semantic values.
- Formatted representations.
- Structural hierarchy.
- Emphasis.
- Semantic roles and resolved states.
- Icon identities and accessible equivalents.
- Language metadata.
- Semantic source associations.

A visual renderer might present a change using colored text and an arrow. A speech renderer might express the same information verbally. A monochrome renderer might retain the arrow but omit the color.

This also allows users' accessibility preferences to override visual choices without changing the underlying message.

## Applications in ParaCharts

The initial application of TM will be customizable popups and tooltips. The same infrastructure could subsequently support:

- Axis labels and titles.
- Legends.
- Datapoint labels.
- Statistical summaries.
- Trend-segment descriptions.
- Reference markers.
- Annotations.
- Narrative tours.
- Self-voicing.
- Tactile and braille presentation.
- Video and presentation exports.
- External application interfaces.

All these components could use consistent formatting and localization services.

Authors could customize their charts without modifying the underlying data or interfering with ParaCharts' independently generated semantic descriptions.

## A multilingual publishing model

TM also supports a broader approach to accessible and multilingual publishing.

Instead of producing separately authored graphics for each language, a publisher could distribute one semantically structured graphic with multiple language resource bundles.

Titles, labels, annotations, terminology, descriptions, numerical conventions, and spoken presentation could change dynamically while the underlying information and navigation structure remain the same.

A student could switch between languages without losing their place in a graphic.

A bilingual presentation could provide mathematical terminology in one language alongside definitions or explanations in another.

## Architectural independence

Within the Fizz ecosystem, the different technologies have complementary responsibilities.

| Technology | Responsibility |
|---|---|
| JIM | What the graphic means |
| ParaActions | What the graphic does |
| Templum Messages | How its information is expressed |
| Host role resolvers | What contextual significance the information has |
| Styles and presentation modes | How the expression is rendered |
| ParaSmith | How authors create and customize it |
| ParaCharts and Parasol | How users explore it |

TM does not require JIM, ParaCharts, or Parasol to operate. It can receive structured information from any compatible application.

## What makes TM different?

TM combines several capabilities that are commonly addressed by separate systems:

- Internationalized message formatting.
- Semantic value representation.
- Lightweight rich-text authoring.
- Localized resource composition.
- Context-sensitive presentation.
- Multimodal structured output.

Rather than creating a separate language for each capability, TM uses MF2 as its foundation and adds a small, composable presentation vocabulary.

The objective is to give authors substantial control over the expression of structured information while keeping templates compact, portable, localizable, accessible, and safe.

**Author the expression once. Adapt its presentation to the data, language, context, modality, and user.**