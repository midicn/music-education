---
id: keyboard-range-selection
site: inst
cat: I5
title: 键盘音域与编制选择
title_en: Keyboard Range and Ensemble Selection
summary: 键盘音域决定它在合奏里站哪个位置，选琴先看声部需要而不是键数多少
summary_en: A keyboard's compass decides its place in an ensemble — choose by the part required, not by the number of keys
level: core
tags: [乐器, 键盘, 西洋, 编制]
tags_en: [instrument, keyboard, western, scoring]
alias: [键盘音域与编制选择, keyboard range selection, 键盘音域选择, 音域与编制]
order: 407
links:
  - "[[concept:pitch]]"
  - "[[concept:octave]]"
  - "[[concept:register]]"
  - "[[concept:chord-voicing]]"
  - "[[concept:voice-leading]]"
  - "[[concept:dynamics]]"
  - "[[instrument:piano]]"
  - "[[instrument:organ]]"
  - "[[instrument:harpsichord]]"
  - "[[instrument:celesta]]"
instances:
  - pdmx-000071 | 贝多芬 F 大调圆号奏鸣曲 Op.17 —— 原为圆号与钢琴而作，可听键盘在室内乐里如何为另一件乐器让出音区
  - pdmx-002767 | 赖希《Six Marimbas》设有六个同族声部，可观察多声部怎样分配音区
  - mutopia-000280 | 巴赫《二部创意曲第一首》两个发音通道，可比较两条旋律线怎样在有限音域中避开彼此
sources:
  - "https://britannica.com/art/Hornbostel-and-Sachs-system"
  - "https://www.yamaha.com/en/musical_instrument_guide/celesta/play/"
  - "https://www.vsl.co.at/academy/percussion/timpani"
  - "https://midi.org/specs"
  - 音域写法依科学音高记号：中央 C 为 C4，相邻八度数字加一
  - 「钢琴 88 键，音域 A0–C8」依通行制琴规格，作为键盘族的公共标尺
  - "https://en.wikipedia.org/wiki/Special:Search?search=Keyboard%20Range%20and%20Ensemble%20Selection · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
选键盘乐器时最常被问"多少个键"，其实键数只是结果，真正的问题是"这段音区谁弹"。钢琴有 88 键，不代表每首曲子都要用满；管风琴有脚键盘，是因为低音声部需要独立；钢片琴音域不宽，却能在高音区点亮整支乐队。音域是编制问题，不是参数竞赛。

| 分类 | 归属 |
|---|---|
| HS 分类 | 横跨弦鸣、气鸣、体鸣、电鸣 —— 本条讨论音域与编制，不针对单件分类 |
| 判据 | 看振源与音域：先定声部需要，再选键盘乐器 |
| 所属族 | 西洋 · 键盘（跨件议题） |
| 八音 | 不适用 —— 周代八音是中国乐器的体系，键盘族不在其中 |

## 结构：把音域画在同一把尺上

```svg
<svg viewBox="0 0 640 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="键盘音域对照：把大键琴、击弦古钢琴、钢片琴与管风琴的音域标在钢琴 88 键这把公共尺上">
  <g font-family="system-ui,sans-serif" font-size="11.5" fill="#A9A49B">
    <text x="20" y="22">键盘音域对照 · 以钢琴 88 键为公共尺</text>
  </g>
  <rect x="60" y="52" width="520" height="26" rx="4" fill="#17171A" stroke="#6E6A64" stroke-width="1.4"/>
  <g stroke="#343439" stroke-width="1">
    <path d="M125,52 L125,78"/><path d="M190,52 L190,78"/><path d="M255,52 L255,78"/>
    <path d="M320,52 L320,78"/><path d="M385,52 L385,78"/><path d="M450,52 L450,78"/>
    <path d="M515,52 L515,78"/>
  </g>
  <g font-family="system-ui,sans-serif" font-size="9.5" fill="#6E6A64">
    <text x="60" y="46">A0</text><text x="320" y="46">C4</text><text x="555" y="46">C8</text>
  </g>
  <rect x="88" y="96" width="464" height="14" rx="3" fill="#5B7FA8"/>
  <text x="60" y="108" font-size="10" fill="#5B7FA8">钢琴</text>
  <rect x="145" y="128" width="382" height="14" rx="3" fill="#9C7A3C"/>
  <text x="60" y="140" font-size="10" fill="#9C7A3C">管风琴</text>
  <rect x="170" y="160" width="310" height="14" rx="3" fill="#E07A3F"/>
  <text x="60" y="172" font-size="10" fill="#E07A3F">大键琴</text>
  <rect x="222" y="192" width="220" height="14" rx="3" fill="#6E6A64"/>
  <text x="60" y="204" font-size="10" fill="#A9A49B">击弦古钢琴</text>
  <rect x="320" y="224" width="195" height="14" rx="3" fill="#5B7FA8"/>
  <text x="60" y="236" font-size="10" fill="#5B7FA8">钢片琴</text>
  <text x="20" y="268" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">同一把尺上，各件键盘占据的区段一目了然：选琴先看你需要的音区落在哪一段。</text>
  <text x="20" y="290" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">音域宽不等于更适合 —— 一条低音线用 30 个踏板键就够了，88 键反而多余。</text>
</svg>
```

三处要点：

1. 88 键是一把尺。把其他键盘的音域画在它上面，差别立刻可见。
2. 低音端差别最大。钢琴到 A0，击弦古钢琴通常只到 C2 —— 这不是缺陷，是用途不同。
3. 高音端更"亮"也更薄。钢片琴与短笛一样，高音区是用来点色的，不是用来铺底的。

## 发声原理：音域由什么决定

音域不是随便定的，它由三件事决定：振源的物理尺寸、放大方式、以及这件乐器要承担什么声部。音管越长音越低，弦越长音越低，金属片越大音越低 —— 物理限制先划出边界。然后看放大：音板与音箱决定低音能不能被听见。最后看用途：教学琴不需要 88 键，剧院管风琴却要覆盖极宽的音区。

## 音域：记法与读法

```range
{"range":"A0–C8","common":"A0–C7","caption":"键盘音域的参照标尺（钢琴 88 键）","caption_en":"Reference keyboard range (88-key piano)","note":"键盘音域与编制选择以钢琴 88 键（A0–C8）为公共标尺。音名按科学音高记号：中央 C 为 C4，相邻八度数字加一。其他键盘乐器的音域可在此尺上标出位置。"}
```

- 音名按科学音高记号：中央 C 是 C4，往上 C5、C6，往下 C3、C2。
- 钢琴 88 键覆盖 A0–C8，是键盘族的公共标尺。
- 常用区 A0–C7：最上面那个八度多留给独奏与炫技，绝大多数合奏写作不需要。

## 音色与听辨：音区本身就是音色

四条线索：

1. 同一件乐器，低音厚、高音薄。选音区就是选音色。
2. 高音区的音更容易被听见。钢片琴和钢钟琴能在整个乐队上方点亮一句，正是这个道理。
3. 低音区的音更容易互相糊。和声在低音区要写得更疏，否则听起来是一片浑浊。
4. 上下端的差别也影响力度。极端音区往往更难控制强弱，中段最灵活。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["A0","A2","A4","C6","C8"],"label":"参考标尺：从最低 A0 到最高 C8","label_en":"The reference ruler — from A0 up to C8","hint":"注意低音的厚与高音的亮 —— 同一件乐器的音区本身就是音色差异","hint_en":"Hear the depth at the bottom and the brightness at the top — register is timbre."}
```

## 演奏技法：按声部分配，而非按键数分配

- 写室内乐时，先定谁来承担低音、谁承担和声、谁承担旋律，再决定需要哪几件键盘。
- 两件键盘同时演奏时，要错开音区，让彼此的声部都能被听见。
- 管风琴的脚键盘解决的是低音独立问题；钢琴的踏板解决的是和声叠加问题 —— 两者不可互换。
- 音域窄的键盘更适合"点色"，宽音域键盘更适合"打底"。

## 家族与近亲：按音区给出的选择表

| 需要 | 优先键盘 | 理由 |
|---|---|---|
| 覆盖完整和声与低音 | [[instrument:piano\|钢琴]] | 88 键、力度可控、通用 |
| 独立低音声部 + 持续 | [[instrument:organ\|管风琴]] | 脚键盘与长音管 |
| 高音点色、明亮短促 | [[instrument:celesta\|钢片琴]] | 金属片音色突出 |
| 巴洛克通奏低音与清楚音型 | [[instrument:harpsichord\|大键琴]] | 拨弦起音清楚、音型不糊 |
| 小型教学与私人演奏 | [[instrument:clavichord\|击弦古钢琴]] | 音域窄、音量小，但力度可控 |

这张表把"选琴"变成了一个声部问题，而不是品牌或键数问题。

## 历史演变：从固定编制到自由选择

| 时期 | 状态 |
|---|---|
| 巴洛克 | 通奏低音以大键琴与管风琴为主，音区由声部功能决定 |
| 古典 | 早期钢琴逐步取代大键琴，音域随作品向上向下扩展 |
| 19 世纪 | 钢琴定为 88 键，成为独奏与室内乐的通用键盘 |
| 20 世纪 | 电钢琴与合成器提供可变的音区与音色，键盘成为通用界面 |
| MIDI 之后 | 音源覆盖全部 MIDI 音高，键盘长度只限制手指一次能触及的范围 |
| 今天 | 选琴先问"需要什么声部"，再问"需要多少键" |

编制的历史，是从"有什么琴写什么曲"走向"需要什么声部选什么琴"的历史。

## 常见误解

- "键数越多越好。" 键数跟随用途；多出来的音区若用不上，反而增加体积与成本。
- "音域宽就能弹所有曲子。" 音色、触键与持续能力同样重要，钢琴不能替代管风琴的脚键盘。
- "高音区只是更响。" 高音区更薄、更亮，也更容易被听见，作用与低音区完全不同。
- "MIDI 音源覆盖全部音高，所以键盘长度无所谓。" 音源能发声不等于手指能演奏，键盘长度仍影响可演奏性。
- "低音区写密一点更厚。" 低音区泛音密集，写得太密只会糊；和声越往下越要疏。

## 下一步

先读键盘乐器族对照，建立振源与触发方式的坐标；再回到 [[instrument:piano|钢琴]] 与 [[instrument:organ|管风琴]]，看两件键盘怎样用不同方式覆盖同一个音区。
:::

::: en
The question people ask most when choosing a keyboard is how many keys it has. Keys are only the result; the real question is which part needs which register. A piano has 88 keys, but no piece uses all of them; an organ has a pedal board because a bass voice needs independence; a celesta has a modest compass yet can light up an entire orchestra from above. Range is a scoring question, not a contest of specifications.

| Classification | Assignment |
|---|---|
| HS class | Spans chordophones, aerophones, idiophones and electrophones — this entry is about range and scoring, not a single instrument |
| Criterion | Look at source and compass: define the part first, then choose the keyboard |
| Family | Western · keyboard (a cross-instrument topic) |
| Bayin | Not applicable — a Chinese system; the keyboard family is outside it |

## Structure: plot the ranges on one ruler

```svg
<svg viewBox="0 0 640 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Keyboard range comparison: harpsichord, clavichord, celesta and organ plotted against the 88-key piano as a shared ruler">
  <g font-family="system-ui,sans-serif" font-size="11.5" fill="#A9A49B">
    <text x="20" y="22">Keyboard range — the 88-key piano as a shared ruler</text>
  </g>
  <rect x="60" y="52" width="520" height="26" rx="4" fill="#17171A" stroke="#6E6A64" stroke-width="1.4"/>
  <g stroke="#343439" stroke-width="1">
    <path d="M125,52 L125,78"/><path d="M190,52 L190,78"/><path d="M255,52 L255,78"/>
    <path d="M320,52 L320,78"/><path d="M385,52 L385,78"/><path d="M450,52 L450,78"/>
    <path d="M515,52 L515,78"/>
  </g>
  <g font-family="system-ui,sans-serif" font-size="9.5" fill="#6E6A64">
    <text x="60" y="46">A0</text><text x="320" y="46">C4</text><text x="555" y="46">C8</text>
  </g>
  <rect x="88" y="96" width="464" height="14" rx="3" fill="#5B7FA8"/>
  <text x="60" y="108" font-size="10" fill="#5B7FA8">Piano</text>
  <rect x="145" y="128" width="382" height="14" rx="3" fill="#9C7A3C"/>
  <text x="60" y="140" font-size="10" fill="#9C7A3C">Organ</text>
  <rect x="170" y="160" width="310" height="14" rx="3" fill="#E07A3F"/>
  <text x="60" y="172" font-size="10" fill="#E07A3F">Harpsichord</text>
  <rect x="222" y="192" width="220" height="14" rx="3" fill="#6E6A64"/>
  <text x="60" y="204" font-size="10" fill="#A9A49B">Clavichord</text>
  <rect x="320" y="224" width="195" height="14" rx="3" fill="#5B7FA8"/>
  <text x="60" y="236" font-size="10" fill="#5B7FA8">Celesta</text>
  <text x="20" y="268" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">On one ruler, the stretch each keyboard occupies is immediately visible — choose by the register you need.</text>
  <text x="20" y="290" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">A wider compass is not automatically better — a bass line needs only thirty pedal keys; 88 would be surplus.</text>
</svg>
```

Three points:

1. 88 keys are a ruler. Plot the other keyboards on it and the differences appear at once.
2. The low end differs most. The piano reaches A0, the clavichord usually only C2 — not a defect, but a different purpose.
3. The top is brighter and thinner. The celesta's high register colours a line; it does not lay a foundation.

## Sound production: what sets a compass

A compass is not arbitrary. Three things set it: the physical size of the source, the means of amplification, and the part the instrument must play. Longer pipes and strings sound lower; larger metal plates sound lower — physics draws the boundary. Amplification then decides whether the low notes can be heard at all. Finally, purpose matters: a teaching instrument does not need 88 keys, while a theatre organ covers an enormous span.

## Range: notation and reading

```range
{"range":"A0–C8","common":"A0–C7","caption":"键盘音域的参照标尺（钢琴 88 键）","caption_en":"Reference keyboard range (88-key piano)","note":"键盘音域与编制选择以钢琴 88 键（A0–C8）为公共标尺。音名按科学音高记号：中央 C 为 C4，相邻八度数字加一。其他键盘乐器的音域可在此尺上标出位置。"}
```

- Scientific pitch notation: middle C is C4, then C5 and C6 upward, C3 and C2 downward.
- The 88-key piano spans A0–C8 and serves as the keyboard family's shared ruler.
- The working range is A0–C7: the top octave is mostly for solo and display; most ensemble writing does not need it.

## Timbre and how to hear it

Four cues:

1. On the same instrument, the bass is thick and the treble thin. Choosing a register is choosing a timbre.
2. High notes carry more easily. The celesta or tubular bells can light a single line above the whole orchestra.
3. Low notes blur into each other. Harmony must be spaced more widely down there or it turns muddy.
4. The extremes are harder to control dynamically; the middle is most flexible.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["A0","A2","A4","C6","C8"],"label":"参考标尺：从最低 A0 到最高 C8","label_en":"The reference ruler — from A0 up to C8","hint":"注意低音的厚与高音的亮 —— 同一件乐器的音区本身就是音色差异","hint_en":"Hear the depth at the bottom and the brightness at the top — register is timbre."}
```

## Playing techniques: assign by part, not by key count

- In chamber music, decide who carries the bass, who the harmony and who the melody, then choose the keyboards.
- When two keyboards play together, offset their registers so both parts can be heard.
- An organ's pedal board solves the problem of an independent bass; a piano's pedal solves harmonic layering — they are not interchangeable.
- A narrow compass suits colouring; a wide one suits foundation.

## The family and its relatives

| Need | Preferred keyboard | Reason |
|---|---|---|
| Full harmony and bass | [[instrument:piano\|Piano]] | 88 keys, dynamic control, universal |
| Independent bass that sustains | [[instrument:organ\|Organ]] | pedal board and long pipes |
| High colour, bright and brief | [[instrument:celesta\|Celesta]] | metal plates stand out |
| Baroque continuo and clear figuration | [[instrument:harpsichord\|Harpsichord]] | clear plucked attack |
| Small-scale teaching and private play | [[instrument:clavichord\|Clavichord]] | narrow, quiet, yet dynamic |

The table turns choosing an instrument into a question about parts, not about brands or key counts.

## History: from fixed ensembles to free choice

| Period | State |
|---|---|
| Baroque | Continuo centred on harpsichord and organ; register followed the part's function |
| Classical | The early piano gradually replaced the harpsichord, and ranges widened with the writing |
| 19th c. | The piano settles at 88 keys and becomes the universal keyboard for solo and chamber music |
| 20th c. | Electric pianos and synthesizers add variable range and timbre; the keyboard becomes a general interface |
| After MIDI | Sources cover the full MIDI compass; key count only limits what the fingers reach directly |
| Today | Choose by the part required first, then by the number of keys |

The history of scoring is the move from writing for whatever instruments exist to choosing instruments for the parts needed.

## Common misconceptions

- "More keys is always better." Key count follows purpose; unused range adds size and cost.
- "A wide compass can play anything." Tone, touch and sustaining ability matter too; a piano cannot replace an organ's pedal board.
- "The high register is simply louder." It is thinner, brighter and more audible — a different function from the bass.
- "A MIDI source covers all pitches, so key count does not matter." A source can sound a note that the fingers cannot reach comfortably.
- "Dense writing sounds thicker in the bass." Low partials crowd each other; harmony must be spaced wider as it descends.

## Next

Read the keyboard family comparison first to build the coordinate system of source and trigger, then return to [[instrument:piano|piano]] and [[instrument:organ|organ]] to see two keyboards cover the same span in entirely different ways.
:::
