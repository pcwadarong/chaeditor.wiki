KO [[데이터 블록으로 도표와 차트 그리기]] | EN Drawing diagrams and charts with data blocks

A data block is a fenced code block with one item per line that `chaeditor` draws as a diagram or a chart. Viewers that do not support it still show readable text.

> Not released yet. Data blocks ship in the version after `0.2.0`.

````md
```bars
title: Novels were most of my reading this year
unit: books
! Novels: 24
Essays: 15
Comics: 9
```
````

## Which block to use

Pick a block by the question your reader has. If a sentence or a table answers it, do not use a block.

| Reader's question | Block |
| --- | --- |
| Who sends what to whom? | [`sequence`](#sequence) |
| What happens in which order, and what does each step do? | [`steps`](#steps) |
| Which stages does it go through? | [`flow`](#flow) |
| How do two or three procedures differ? | [`compare`](#compare) |
| Which amount is bigger, and by how much? | [`bars`](#bars) |
| Which way is a number moving? | [`trend`](#trend) |
| How much of the whole does each part take? | [`share`](#share) |
| What are the few results to read first? | [`stats`](#stats) |

Some cases are easy to mix up:

| Situation | Use | Why |
| --- | --- | --- |
| Only one or two numbers | a sentence | there is nothing to compare |
| Properties without an order, such as size or weight | a table | `compare` reads as ordered steps |
| A survey where people pick several answers | `bars` | the percentages do not add up to 100, so `share` cannot draw them |
| The amount of each month matters | `bars` with `layout: column` | `trend` shows direction more than amount |
| Six lines or more | a table, or several charts | the lines are hard to tell apart |

## Rules for every block

Write one item per line, and put settings above the first item.

| Syntax | Meaning |
| --- | --- |
| `title: text` | Title above the block. |
| `color: green` | Block color: `red`, `orange`, `yellow`, `green`, `blue`, `purple`, or `gray`. Without it, the block uses the theme color. |
| `! ` | Goes at the start of the line to highlight. One line per block, and not in `flow`. |
| `%%` | A line that starts with this is a comment and is not shown. |

- Do not use Markdown or HTML inside a block.
- A text can be up to 120 characters, and a block up to 40 content lines. Some blocks have lower limits.
- If one line is wrong, nothing is drawn. The source is shown with the line number and the reason, so nobody mistakes a partial diagram for a complete one.

## Blocks for processes

### sequence

Shows requests and responses between several parties in time order.

````md
```sequence
title: A book my library lacks comes from the next town
actors: Me, My library, Next town library
Me -> My library: Ask for a book
My library: Check the shelves
! My library -> Next town library: Ask to borrow it
Next town library --> My library: Book arrives
```
````

- `A -> B: text` is a request, and `A --> B: text` is a response.
- Write what one party does alone as `A: text`. `A -> A` is an error.
- `actors:` lists 2 to 5 names in the order they appear on screen. Every listed name must be used at least once.

### steps

Use it for a procedure whose steps need a description.

````md
```steps
1. Touch the soil | Check if it is dry one knuckle deep
! 2. Water it | Pour until water comes out below
3. Give it air | Let the surface dry by the window
loop: Touch the soil again a week later
```
````

- Write 2 to 6 steps as `number. title | description`. The description is optional. Number from 1 without gaps.
- `loop:` means the last step leads back to the first. It can also be the last line.

### flow

Joins stage names in one line, without descriptions. It takes 2 to 7 stages.

````md
```flow
Seed -> Sprout -> Flower -> Fruit
```
````

### compare

Puts 2 or 3 ordered procedures side by side.

````md
```compare
title: The two coffees take different time
## Pour-over
1. Grind the beans | Medium
2. Pour the water | Hot, for 3 minutes
## Cold brew
1. Grind the beans | Coarse
2. Soak them | 12 hours in the fridge
```
````

- `## Name` starts a column. Each column has 1 to 6 items and numbers them from 1 again.

## Blocks for numbers

The chart blocks share one way to write numbers. Only `stats` takes its values as text.

| Syntax | Meaning |
| --- | --- |
| `label: 1,240` | Write only the number, up to 15 digits. |
| `label: -` | A missing value. Writing 0 would claim a value nobody measured. It is an error in `share` and in stacked bars. |
| `unit: books` | The unit, up to 12 characters. |
| `note: text` | Text under the chart. It can also be the last line. A bare number or a `\|` in it is an error. |
| `series: Last year, ! This year` | Names for several numbers in one line. Works in `bars` and `trend`. |

With `series:`, the highlight mark `!` goes before a name instead of a line.

### bars

Compares amounts. Bars always start at 0, so negative numbers are an error.

````md
```bars
title: I walked more than last year in every season
unit: km
series: Last year, ! This year
Spring: 42 | 58
Summer: 51 | 64
Fall: 48 | 79
Winter: 60 | 92
```
````

| Shape | How | Limit |
| --- | --- | --- |
| Horizontal bars | default | 2 to 20 lines |
| Vertical bars | `layout: column` | 2 to 12 lines |
| Grouped bars | `series: A, B` | 2 or 3 names. Vertical by default, and `layout: row` lays them down. |
| Stacked bars | `layout: stacked` with `series:` | 2 to 5 names. The total is added for you. |

- Put the largest first, unless the labels have an order of their own, such as months or age groups.
- Vertical and stacked bars lie down when their text does not fit the width.
- A stacked part that is too thin does not show its number on screen. The total is always shown.

### trend

Shows where a number measured at even intervals is heading. With fewer than four values, a sentence is better.

````md
```trend
title: The tomato by the window grows faster
unit: cm
series: ! By the window, Inside the room
Week 1: 5 | 5
Week 2: 9 | 7
Week 3: 15 | 10
Week 4: 24 | 13
```
````

- Write 2 to 20 lines, oldest first. Negative numbers are allowed.
- Keep a date without a value as a line with `-`, so the line shows a gap.
- `series:` draws up to 5 lines. From 4 lines on, one name must start with `!`, and the others turn gray.

> The vertical axis starts at the lowest value, not at 0. Small changes look large, so write the size of the change in the text, such as "from 5 cm to 24 cm".

### share

Shows 2 to 5 parts of one whole as a donut.

````md
```share
title: Almost half of a day off is sleep
unit: %
! Sleep: 46
Walking: 28
Cooking: 17
Other: 9
```
````

- With `unit: %`, the parts must add up to 100. A difference of up to 1 from rounding is fine.
- With amounts in any other unit, the percentage is added next to them.
- `layout: bar` draws one flat bar instead of a donut.
- Merge small parts into `Other` and put it last. 4 parts or fewer are easier to tell apart.

### stats

Shows 2 to 4 results in large type near the top of a document.

````md
```stats
title: One month of running
! Longest run: 8.2 km | last month 5.0 km
Pace per km: 5:40 | last month 6:30
Days out: 14 | last month 9
```
````

- Each line is `label: value | description`. The value can be up to 12 characters with its unit, and the label and the description up to 40.
- Use the description for the value to compare with. A number alone does not say whether it got better.

## How colors are chosen

A block follows the theme color, and `color:` replaces it. Charts that color each part or line follow neither and use fixed colors, because a theme color could look like the part next to it.

The fixed colors are ordered so that neighboring parts stay apart with red-green color blindness. A part named `Other` or `기타` is gray.

> In the light theme with all five colors, the third and the fifth look almost the same with deuteranopia. The names always follow the order of the parts.

## Letting a model write them

Put the syntax guide in the prompt, and check the result before saving.

```ts
import { DATA_BLOCK_SYNTAX_GUIDE, validateDataBlocks } from 'chaeditor/core';

const prompt = `${DATA_BLOCK_SYNTAX_GUIDE}\n\n${task}`;
const markdown = await writeWithModel(prompt);

const errors = validateDataBlocks(markdown);
// [{ language: 'steps', line: 12, message: 'expected number 2, found 3' }]
```

`writeWithModel` is your app's own call to a model. `line` counts from the start of the document, so you can hand `errors` back to the model and ask for a fix.

> `validateDataBlocks` checks the syntax only. A person still has to check that the numbers are right and the chart fits.

To parse a single block, use `parseDataBlock(language, body)` from the same path.

## Before you upgrade

Search your stored content for code blocks that already use these names. Fences tagged `sequence`, `steps`, `flow`, `compare`, `bars`, `trend`, `share`, or `stats` are now read as data blocks instead of code. If the text does not match the syntax, an error appears above the source.

## See also

- [[Markdown syntax and custom directives]]: toggles, galleries, embeds, and the rest of the syntax.
- [[Styling and CSS setup]]: how to load the package CSS that the charts need.
