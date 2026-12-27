---
id: rhodes
site: inst
cat: I5
title: 电钢琴 Rhodes
title_en: Rhodes Electric Piano
summary: 槌击金属音叉条再经拾音器放大，温暖带钟声的音色定义了七十年代
summary_en: Hammers strike metal tines and pickups carry the tone — a warm, bell-like voice that defined the 1970s
level: core
tags: [乐器, 键盘, 西洋, 电子]
tags_en: [instrument, keyboard, western, electric]
alias: [电钢琴, Rhodes, Fender Rhodes, 罗兹电钢琴, 电钢]
order: 403
links:
  - "[[concept:interval]]"
  - "[[concept:register]]"
  - "[[concept:timbre]]"
  - "[[concept:dynamics]]"
  - "[[concept:improvisation]]"
  - "[[concept:articulation]]"
  - "[[instrument:piano]]"
  - "[[instrument:hammond-organ]]"
  - "[[instrument:digital-piano]]"
  - "[[instrument:dx7-fm]]"
instances:
  - mutopia-000280 | 巴赫《二部创意曲第一首》含两个发音通道，可对照电钢琴的复调触键与力度层次
  - giantmidi-006222 | 钢琴练习文件含 CC64 延音踏板消息，可比较电钢琴的踏板与音头衰减
  - musicnet-000039 | 三个弦乐音色程序与音量控制消息，可比较同一份 MIDI 怎样为多个声部分配音色
sources:
  - "https://rhodesmusic.com/the-history-of-rhodes/"
  - "https://rhodesmusic.com/rhodes-anthology-plugin/"
  - "https://britannica.com/art/electronic-instrument/Post-World-War-II-electronic-instruments"
  - "https://midi.org/specs"
  - 结构依通行制琴资料：小槌敲击金属叉齿（tine），叉齿与音条（tone bar）构成类似音叉的振子，电磁拾音器拾取振动后送放大器
  - 「Rhodes 由 Harold Rhodes 创制，先后经 Pre-Piano、Fender Rhodes、Mark I、Mark II 等阶段；MK1 Stage 73 为经典型号」依制造商沿革资料
  - "https://en.wikipedia.org/wiki/Special:Search?search=Rhodes%20Electric%20Piano · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
电钢琴 Rhodes 做的事情比"把钢琴放大"简单得多：它把钢琴的弦换成金属叉齿，用小槌敲响，再用拾音器把振动变成电信号。声音于是变得温暖、带一点钟声，还能靠前级与效果器塑形。它不需要像钢琴那样调音、也不怕潮，很快成了爵士、灵魂与流行录音里的常客。

| 分类 | 归属 |
|---|---|
| HS 分类 | 体鸣 —— 振源是金属叉齿与音条；拾音器与音箱只负责放大（也常归入电鸣类） |
| 次级类型 | 小槌击金属叉齿 · 音条延长振动 · 电磁拾音 · 外接音箱 |
| 所属族 | 西洋 · 键盘（机电键盘支系） |
| 八音 | 不适用 —— 周代八音是中国乐器的体系，电钢琴不在其中 |

## 结构：音叉、拾音器与音箱

```svg
<svg viewBox="0 0 640 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="电钢琴 Rhodes 的结构：小槌敲击金属叉齿，音条延长振动，电磁拾音器把振动变成电信号送往音箱">
  <g font-family="system-ui,sans-serif" font-size="11.5" fill="#A9A49B">
    <text x="20" y="22">电钢琴 Rhodes · 结构（击叉齿、拾音、放大）</text>
  </g>
  <rect x="40" y="156" width="170" height="28" rx="4" fill="#17171A" stroke="#6E6A64" stroke-width="1.4"/>
  <g stroke="#6E6A64" stroke-width="1.2">
    <path d="M56,156 L56,184"/><path d="M74,156 L74,184"/><path d="M92,156 L92,184"/>
    <path d="M110,156 L110,184"/><path d="M128,156 L128,184"/><path d="M146,156 L146,184"/>
    <path d="M164,156 L164,184"/><path d="M182,156 L182,184"/>
  </g>
  <path d="M128,152 L180,116" stroke="#5B7FA8" stroke-width="3" stroke-linecap="round"/>
  <ellipse cx="186" cy="112" rx="10" ry="7" fill="#5B7FA8"/>
  <path d="M196,112 L196,152" stroke="#9C7A3C" stroke-width="3"/>
  <path d="M186,152 L206,152" stroke="#9C7A3C" stroke-width="4"/>
  <path d="M238,112 L238,150" stroke="#9C7A3C" stroke-width="2.6" stroke-dasharray="4 3"/>
  <rect x="226" y="150" width="24" height="16" rx="4" fill="#17171A" stroke="#E07A3F" stroke-width="1.4"/>
  <path d="M250,158 L330,158" stroke="#E07A3F" stroke-width="2.2" stroke-dasharray="5 3"/>
  <rect x="330" y="140" width="56" height="36" rx="4" fill="#17171A" stroke="#E07A3F" stroke-width="1.4"/>
  <path d="M386,158 C400,142 400,174 414,158" fill="none" stroke="#E07A3F" stroke-width="2"/>
  <g font-family="system-ui,sans-serif" font-size="11" fill="#A9A49B">
    <text x="20" y="212">键盘</text>
    <text x="150" y="104">小槌</text>
    <text x="196" y="176">叉齿与音条</text>
    <text x="226" y="194">拾音器</text>
    <text x="330" y="134">前级与音箱</text>
  </g>
  <text x="20" y="238" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">叉齿与音条构成类似音叉的振子：音条负责延长振动，波形比钢琴弦更单纯。</text>
  <text x="20" y="260" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">拾音器离叉齿的远近会改变音色 —— 靠近时更亮、更带钟声，这就是所谓音色调节。</text>
  <text x="20" y="284" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">声音是机械产生的，但被听见的样子由前级、合唱与音箱决定。</text>
</svg>
```

三处要点：

1. 振源是金属叉齿，不是弦。小槌敲击后，叉齿与音条像音叉一样振动，波形比钢琴弦更纯。
2. 拾音器决定音色。振动被转换成电信号，拾音器的位置与前级设置直接改变亮度与钟声感。
3. 力度可控。触键速度改变敲击力度，所以它仍然是一件能表达强弱的键盘乐器，而不是固定音量的电子琴。

## 发声原理：机电，不是电子

它常被叫作"电子琴"，但严格说是机电乐器：声音由机械振动产生，电路只负责拾取与放大。这一点与 电击弦古钢琴 同类，与 [[instrument:dx7-fm|FM 合成器]] 不同 —— 后者的声音从振荡器里算出来。

正因为信号是电的， chorus（合唱）、相位、延迟与过载可以直接接在后面。七十年代那些著名的 Rhodes 音色，很多是琴与效果链共同完成的，而不是琴本身单独发出的。

## 音域：随型号变化的键盘宽度

```range
{"range":"A0–C8","common":"C2–C6","caption":"电钢琴 Rhodes 的音域","caption_en":"Rhodes electric piano range","note":"电钢琴 Rhodes 属体鸣乐器（机电拾音放大）。常见 73 键与 88 键两种型号，音域随型号变化；这里以 88 键型号标注，与钢琴同为 A0–C8。实际演奏的旋律多落在 C2–C6。"}
```

- 常见 73 键与 88 键两种型号，音域随型号变化；这里以 88 键型号标注。
- 常用区 C2–C6：爵士与流行的和声铺垫、独奏句大多在这里。
- 高音区的钟声感最明显，低音区偏厚而短；写编配时通常把低音交给贝斯，让 Rhodes 留在中音区。

## 音色与听辨：温暖、带钟声、会呼吸

四条线索：

1. 起音柔和。音头的"咔"比钢琴小，像被包了一层，所以很容易融进乐队。
2. 带钟声。叉齿的泛音结构让它有一种清澈的金属光泽，高音区尤其明显。
3. 余音会变化。踏板与拾音器位置一起决定音能持续多久、有多亮。
4. 效果器是签名。合唱与轻过载几乎成了它的标准声音，脱离效果链反而认不出来。

```audiolab
{"type":"instrument","gm":"Electric Piano 1","synth":"struck","phrase":["C3","E3","G3","B3","D4"],"label":"电钢琴 Rhodes 的常用区：C3 到 D4","label_en":"The Rhodes' working register — C3 up to D4","hint":"注意音头柔和、带一点钟声 —— 这是它和原声钢琴最容易分辨的地方","hint_en":"Hear the soft attack and bell-like edge — the clearest difference from an acoustic piano."}
```

## 演奏技法：触键、踏板与音色旋钮

- 触键直接控制力度，但键盘比钢琴轻，快速乐句更容易演奏。
- 延音踏板与制音器配合，钢琴式的和声叠置完全可以做到。
- 音色靠旋钮与效果链塑造：拾音器切换、前级驱动、合唱与相位都是演奏的一部分。
- 它既能铺和声也能弹主旋律，常在爵士与灵魂乐里同时承担两种角色。

## 家族与近亲：三件机电键盘

| 乐器 | 振源 | 放大方式 | 典型音色 | 常见场合 |
|---|---|---|---|---|
| [[instrument:piano\|钢琴]] | 弦（毡槌） | 音板 | 丰满、动态极大 | 古典、室内乐 |
| 电击弦古钢琴 | 弦（橡胶头） | 拾音器 | 干、硬、会咬字 | 放克、雷鬼 |
| 电钢琴 Rhodes | 金属叉齿 | 拾音器 | 温暖、带钟声 | 爵士、灵魂、流行 |
| [[instrument:digital-piano\|数码钢琴]] | 采样或建模 | 音箱 | 尽量接近原声钢琴 | 家庭、教学、舞台 |

Rhodes 与电击弦古钢琴共用信号链，与数码钢琴共用舞台角色 —— 但音色目标正相反：前者追求自己的声音，后者追求模仿钢琴。

## 历史演变：从战地到录音棚

| 时期 | 状态 |
|---|---|
| 1942 年 | Harold Rhodes 用轰炸机剩余铝管做出 29 键膝上钢琴，用于伤病员音乐治疗 |
| 1946 年 | Rhodes Pre-Piano 推出，带内置放大器的 38 键键盘 |
| 1959 年 | 与 Leo Fender 合作推出 Piano Bass |
| 1965—1970 年代 | Fender Rhodes Mark I 量产，73 键与 88 键型号成为经典 |
| 1979 年 | Mark II 推出 |
| 1980 年代 | 受复音合成器与数码钢琴冲击，产量下降 |
| 1990 年代至今 | 复古风潮带来复兴，软件采样与现代复刻型号延续其音色 |

它的出发点不是音色美学，而是一个实际约束：给卧床的伤员一件能弹的乐器。约束催生的结构，后来定义了整整一代流行音乐的和声底色。

## 常见误解

- "电钢琴就是电子琴。" 声音来自机械振动，电路只负责拾取与放大。
- "它的声音就是钢琴的缩小版。" 振源不同，泛音结构不同，钟声感是它自己的身份。
- "它不需要维护。" 叉齿会走音，橡胶与毡部件会老化，它仍然需要调音与检修。
- "它只能弹柔和的音。" 前级推大后可以很亮、很有咬力，甚至接近失真吉他。
- "MIDI 里的电钢琴音色就等于真 Rhodes。" 采样只是近似，力度层次与踏板响应仍有差别。

## 下一步

可以读 [[instrument:digital-piano|数码钢琴]]，看后来怎样用采样取代机械结构；也可以读 电击弦古钢琴，看同样接上拾音器的另一件键盘怎样走向完全不同的音色。
:::

::: en
The Rhodes electric piano does something simpler than amplifying a piano: it replaces the strings with metal tines, strikes them with small hammers, and sends the vibration through pickups. The tone becomes warm and slightly bell-like, and can be shaped by a preamp and effects. Needing no tuning in the piano sense and unafraid of humidity, it became a fixture of jazz, soul and pop recordings.

| Classification | Assignment |
|---|---|
| HS class | Idiophone — the source is the metal tine and tone bar; pickups and amp only magnify it (also grouped with electrophones) |
| Sub-type | Small hammer on a metal tine · tone bar sustains · electromagnetic pickups · external amplifier |
| Family | Western · keyboard (electromechanical branch) |
| Bayin | Not applicable — a Chinese system; the electric piano is outside it |

## Structure: tine, pickup and speaker

```svg
<svg viewBox="0 0 640 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Rhodes electric piano structure: a hammer strikes a metal tine, the tone bar sustains the vibration, and pickups send a signal to an amplifier">
  <g font-family="system-ui,sans-serif" font-size="11.5" fill="#A9A49B">
    <text x="20" y="22">Rhodes electric piano — structure (strike, pickup, amplify)</text>
  </g>
  <rect x="40" y="156" width="170" height="28" rx="4" fill="#17171A" stroke="#6E6A64" stroke-width="1.4"/>
  <g stroke="#6E6A64" stroke-width="1.2">
    <path d="M56,156 L56,184"/><path d="M74,156 L74,184"/><path d="M92,156 L92,184"/>
    <path d="M110,156 L110,184"/><path d="M128,156 L128,184"/><path d="M146,156 L146,184"/>
    <path d="M164,156 L164,184"/><path d="M182,156 L182,184"/>
  </g>
  <path d="M128,152 L180,116" stroke="#5B7FA8" stroke-width="3" stroke-linecap="round"/>
  <ellipse cx="186" cy="112" rx="10" ry="7" fill="#5B7FA8"/>
  <path d="M196,112 L196,152" stroke="#9C7A3C" stroke-width="3"/>
  <path d="M186,152 L206,152" stroke="#9C7A3C" stroke-width="4"/>
  <path d="M238,112 L238,150" stroke="#9C7A3C" stroke-width="2.6" stroke-dasharray="4 3"/>
  <rect x="226" y="150" width="24" height="16" rx="4" fill="#17171A" stroke="#E07A3F" stroke-width="1.4"/>
  <path d="M250,158 L330,158" stroke="#E07A3F" stroke-width="2.2" stroke-dasharray="5 3"/>
  <rect x="330" y="140" width="56" height="36" rx="4" fill="#17171A" stroke="#E07A3F" stroke-width="1.4"/>
  <path d="M386,158 C400,142 400,174 414,158" fill="none" stroke="#E07A3F" stroke-width="2"/>
  <g font-family="system-ui,sans-serif" font-size="11" fill="#A9A49B">
    <text x="20" y="212">Keyboard</text>
    <text x="150" y="104">Hammer</text>
    <text x="196" y="176">Tine and tone bar</text>
    <text x="226" y="194">Pickup</text>
    <text x="330" y="134">Preamp and speaker</text>
  </g>
  <text x="20" y="238" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Tine and tone bar form a tuning-fork oscillator; the bar sustains and the waveform is pure.</text>
  <text x="20" y="260" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Pickup distance changes the tone — closer means brighter and more bell-like.</text>
  <text x="20" y="284" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">The sound is made mechanically, but what you hear is shaped by the preamp, chorus and speaker.</text>
</svg>
```

Three points:

1. The source is a metal tine, not a string. After the hammer strikes, the tine and tone bar vibrate like a tuning fork, with a purer waveform than a piano string.
2. Pickups set the tone. The vibration becomes current, and pickup placement and preamp settings directly change brightness and bell character.
3. Dynamics still work. Key speed changes striking force, so it remains an expressive keyboard rather than a fixed-volume electric instrument.

## Sound production: electromechanical, not electronic

It is often called an electronic piano, but strictly it is electromechanical: vibration is made mechanically and the circuit only picks it up and amplifies it. That puts it with the Clavinet, and apart from the [[instrument:dx7-fm|FM synthesizer]], whose sound is calculated by oscillators.

Because the signal is electrical, chorus, phase, delay and overdrive can be placed directly after the instrument. Many famous 1970s Rhodes sounds are the instrument and its effects chain together, not the piano alone.

## Range: keyboard width varies by model

```range
{"range":"A0–C8","common":"C2–C6","caption":"电钢琴 Rhodes 的音域","caption_en":"Rhodes electric piano range","note":"电钢琴 Rhodes 属体鸣乐器（机电拾音放大）。常见 73 键与 88 键两种型号，音域随型号变化；这里以 88 键型号标注，与钢琴同为 A0–C8。实际演奏的旋律多落在 C2–C6。"}
```

- 73-key and 88-key models are both common; the compass varies. The 88-key model is shown here.
- The working register is C2–C6: jazz and pop harmony, and most solo lines, sit there.
- The bell character is strongest in the upper register and the bass is thick but short; in practice the bass is usually given to a bassist and the Rhodes stays in the middle.

## Timbre and how to hear it

Four cues:

1. A soft attack. The click is smaller than a piano's, as if wrapped, which is why it blends so easily into a band.
2. A bell-like edge. The tine's partials give a clear metallic sheen, most obvious high up.
3. A living tail. Pedal and pickup position together decide how long a note lasts and how bright it stays.
4. Effects as signature. Chorus and light overdrive are almost standard; without them the sound is hard to recognise.

```audiolab
{"type":"instrument","gm":"Electric Piano 1","synth":"struck","phrase":["C3","E3","G3","B3","D4"],"label":"电钢琴 Rhodes 的常用区：C3 到 D4","label_en":"The Rhodes' working register — C3 up to D4","hint":"注意音头柔和、带一点钟声 —— 这是它和原声钢琴最容易分辨的地方","hint_en":"Hear the soft attack and bell-like edge — the clearest difference from an acoustic piano."}
```

## Playing techniques: touch, pedal and tone controls

- Touch controls dynamics directly, but the keyboard is lighter than a piano's, so fast lines come easily.
- The sustain pedal works with the dampers, so piano-like harmonic layering is fully possible.
- Tone is shaped by controls and effects: pickup switching, preamp drive, chorus and phase are all part of performance.
- It can lay down harmony and play the lead at once, often doing both in jazz and soul.

## The family and its relatives

| Instrument | Source | Amplification | Typical tone | Usual setting |
|---|---|---|---|---|
| [[instrument:piano\|Piano]] | string (felt hammer) | soundboard | full, huge dynamic span | classical, chamber |
| Clavinet | string (rubber tip) | pickups | dry, hard, articulate | funk, reggae |
| Rhodes | metal tine | pickups | warm, bell-like | jazz, soul, pop |
| [[instrument:digital-piano\|Digital piano]] | samples or modelling | speaker | as close to an acoustic piano as possible | home, teaching, stage |

The Rhodes shares its signal chain with the Clavinet and its stage role with the digital piano — but its tonal goal is the opposite of the latter's: it wants to sound like itself, not like a piano.

## History: from the ward to the studio

| Period | State |
|---|---|
| 1942 | Harold Rhodes builds a 29-key lap piano from surplus bomber tubing for therapy with injured servicemen |
| 1946 | The Rhodes Pre-Piano appears, a 38-key instrument with built-in amplification |
| 1959 | A partnership with Leo Fender produces the Piano Bass |
| 1965–1970s | The Fender Rhodes Mark I goes into mass production; 73- and 88-key models become classics |
| 1979 | The Mark II is released |
| 1980s | Polyphonic synths and digital pianos cut into production |
| 1990s–today | A vintage revival brings samples and modern reissues |

Its starting point was not a tonal ideal but a practical constraint: an instrument a bedridden soldier could play. The structure born of that constraint went on to define the harmonic background of a generation of popular music.

## Common misconceptions

- "An electric piano is an electronic keyboard." The sound comes from mechanical vibration; the circuit only picks it up.
- "It is a scaled-down piano." Different source, different partials — the bell character is its own identity.
- "It needs no maintenance." Tines go out of tune and rubber and felt parts age; it still needs regulation.
- "It can only play softly." Push the preamp and it gets bright and biting, even close to a distorted guitar.
- "A GM electric piano sample equals a real Rhodes." A sample is an approximation; velocity layers and pedal response still differ.

## Next

Read [[instrument:digital-piano|digital piano]] to see how sampling replaced the mechanism, or Clavinet for another pickup-equipped keyboard that ended up with a completely different tone.
:::
