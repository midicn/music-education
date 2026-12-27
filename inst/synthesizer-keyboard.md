---
id: synthesizer-keyboard
site: inst
cat: I5
title: 合成器键盘
title_en: Synthesizer Keyboard
summary: 键盘只是操作界面，声音由振荡器、滤波器与包络现场生成或塑形
summary_en: The keyboard is only an interface — oscillators, filters and envelopes build or shape the sound in real time
level: core
tags: [乐器, 键盘, 西洋, 电子]
tags_en: [instrument, keyboard, western, electronic]
alias: [合成器键盘, synthesizer keyboard, 合成器, 键盘合成器, synth]
order: 404
links:
  - "[[concept:sound]]"
  - "[[concept:pitch]]"
  - "[[concept:register]]"
  - "[[concept:timbre]]"
  - "[[concept:dynamics]]"
  - "[[concept:articulation]]"
  - "[[instrument:dx7-fm]]"
  - "[[instrument:minimoog]]"
  - "[[instrument:roland-juno]]"
  - "[[instrument:midi-controller]]"
instances:
  - mutopia-000280 | 巴赫《二部创意曲第一首》含两个发音通道，可比较单音与多音音源怎样处理同时进行的声部
  - musicnet-000039 | 三个弦乐音色程序与音量控制消息，可观察同一份 MIDI 怎样为多个声部分配接收音色
  - groove-000001 | 鼓组文件在 MIDI 第 10 通道发音，可对照音符编号在鼓映射与旋律音色中的不同用途
sources:
  - "https://britannica.com/art/music-synthesizer"
  - "https://britannica.com/art/electronic-instrument/Post-World-War-II-electronic-instruments"
  - "https://midi.org/specs"
  - 结构依通行电子乐器资料：键盘/控制器发出音高与力度信息，音源中的振荡器、滤波器、包络与调制器决定音色
  - https://www.britannica.com/ · 「合成器是用电子方法产生并修改声音的乐器，波形可在强度、时值、频率与音色上被改变」依 Britannica 乐器条目
  - 「合成器多带钢琴式键盘，但操控方式也包含触后、弯音轮与调制轮」依通行演奏资料
  - "https://en.wikipedia.org/wiki/Special:Search?search=Synthesizer%20Keyboard · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
合成器键盘把键盘与发声体彻底分开：按下的键只发出一条信息，声音由另一套电路现场生成。于是"这件乐器是什么音色"不再由材料决定，而由振荡器、滤波器与包络的设置决定。它既能模仿钢琴，也能造出从来没有过的声音。

| 分类 | 归属 |
|---|---|
| HS 分类 | 电鸣 —— 声音由电子电路产生；键盘只是控制界面 |
| 次级类型 | 振荡器发声 · 滤波器与包络塑形 · 键盘/控制器触发 |
| 所属族 | 西洋 · 键盘（电子支系）· 电子乐器 |
| 八音 | 不适用 —— 周代八音是中国乐器的体系，合成器键盘不在其中 |

## 结构：键盘与音源分离

```svg
<svg viewBox="0 0 640 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="合成器键盘的结构：键盘发出音高与力度信息，振荡器产生波形，滤波器与包络塑形，经放大器输出">
  <g font-family="system-ui,sans-serif" font-size="11.5" fill="#A9A49B">
    <text x="20" y="22">合成器键盘 · 结构（控制与发声分离）</text>
  </g>
  <rect x="30" y="150" width="140" height="30" rx="4" fill="#17171A" stroke="#6E6A64" stroke-width="1.4"/>
  <g stroke="#6E6A64" stroke-width="1.2">
    <path d="M46,150 L46,180"/><path d="M62,150 L62,180"/><path d="M78,150 L78,180"/>
    <path d="M94,150 L94,180"/><path d="M110,150 L110,180"/><path d="M126,150 L126,180"/>
    <path d="M142,150 L142,180"/><path d="M158,150 L158,180"/>
  </g>
  <path d="M170,165 L204,165" stroke="#5B7FA8" stroke-width="2.2" stroke-dasharray="4 3"/>
  <path d="M200,160 L208,165 L200,170 Z" fill="#5B7FA8"/>
  <rect x="210" y="138" width="86" height="54" rx="6" fill="#17171A" stroke="#5B7FA8" stroke-width="1.6"/>
  <text x="253" y="158" text-anchor="middle" font-size="10.5" fill="#5B7FA8">振荡器</text>
  <text x="253" y="178" text-anchor="middle" font-size="9.5" fill="#A9A49B">波形与音高</text>
  <path d="M296,165 L316,165" stroke="#9C7A3C" stroke-width="2.2"/>
  <rect x="318" y="138" width="86" height="54" rx="6" fill="#17171A" stroke="#9C7A3C" stroke-width="1.6"/>
  <text x="361" y="158" text-anchor="middle" font-size="10.5" fill="#9C7A3C">滤波器</text>
  <text x="361" y="178" text-anchor="middle" font-size="9.5" fill="#A9A49B">音色的塑形</text>
  <path d="M404,165 L424,165" stroke="#E07A3F" stroke-width="2.2"/>
  <rect x="426" y="138" width="86" height="54" rx="6" fill="#17171A" stroke="#E07A3F" stroke-width="1.6"/>
  <text x="469" y="158" text-anchor="middle" font-size="10.5" fill="#E07A3F">包络与放大</text>
  <text x="469" y="178" text-anchor="middle" font-size="9.5" fill="#A9A49B">音量随时间</text>
  <g font-family="system-ui,sans-serif" font-size="11" fill="#A9A49B">
    <text x="30" y="200">键盘：音高与力度信息</text>
  </g>
  <text x="20" y="236" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">传统乐器的材料决定音色；这里波形、滤波与包络决定音色，键盘只负责说"弹哪个音、多重"。</text>
  <text x="20" y="258" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">同一组参数可以造出钢琴、弦乐，也可以造出不对应任何原声乐器的声音。</text>
  <text x="20" y="282" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">键盘与音源分开之后，它们可以各自升级 —— 这正是 MIDI 存在的理由。</text>
</svg>
```

三处要点：

1. 键盘只是输入设备。它输出音高、力度、触后等信息，本身不发声。
2. 音源决定一切。振荡器给出波形，滤波器削去不需要的泛音，包络决定音量随时间怎么变。
3. 参数可以保存与调用。预设让一件乐器在一秒之内从钢琴变成弦乐，这是原声乐器做不到的事。

## 发声原理：减法是起点，不是终点

最经典的办法叫减法合成：先让振荡器产生泛音丰富的锯齿波或方波，再用滤波器去掉一部分泛音，用包络控制音量随时间的变化。声音从"多"变"少"，所以叫减法。

后来出现了别的路径：FM 用振荡器去调制另一个振荡器的频率，加法和波表从波形片段直接构造声音，采样则把真实录音放进音源。它们共用同一套键盘与 MIDI 控制，差别在音源内部。

## 音域：看键盘，也看音源

```range
{"range":"C2–C7","common":"C3–C6","caption":"合成器键盘的音域","caption_en":"Synthesizer keyboard range","note":"合成器键盘属电鸣乐器。常见 61 键键盘约 C2–C7；76 与 88 键型号更宽。音源本身通常可覆盖全部 MIDI 音高，键盘长度只决定一次能直接弹到多少音。"}
```

- 常见 61 键约 C2–C7，76 与 88 键型号更宽。
- 常用区 C3–C6：预设音色与演奏句大多在这里。
- 与声学乐器不同，音源本身往往覆盖全部 MIDI 音高；键盘长度只限制手指一次能直接触及的范围，可以通过移调或八度键扩展。

## 音色与听辨：先听包络

四条线索：

1. 起音形状最有辨识度。钢琴音头立刻衰减，弦乐慢慢进来，合成器可以任意设定 —— 这一条比泛音更容易听出来。
2. 泛音的"塑料感"来自滤波器。截止频率扫动时，声音像被打开一扇窗。
3. 调制制造运动。LFO 加在音量、音高或滤波上，就得到颤音、哇音或类似磁带抖动的效果。
4. 同音不同音色。同一段 MIDI 换了预设就完全变样，这是它与原声乐器最根本的听辨差异。

```audiolab
{"type":"instrument","gm":"Lead 2 (sawtooth)","synth":"bowed","phrase":["C3","E3","G3","B3","C4"],"label":"合成器键盘的常用区：C3 到 C4","label_en":"The synthesizer keyboard's working register — C3 up to C4","hint":"注意锯齿波的明亮与持续的音量 —— 起音形状由包络决定，而不是由材料决定","hint_en":"Hear the bright sawtooth and sustained level — the envelope, not the material, shapes the attack."}
```

## 演奏技法：键盘之外的控制器

- 键盘负责音高与力度，弯音轮、调制轮与触后负责连续变化。
- 演奏常在预设之间切换，音色管理因此成为演奏准备的一部分。
- 复音数决定能同时响多少个音；超出时早期的合成器会悄悄丢掉先按下的音。
- 作为控制器使用时，它可以完全不发声，只驱动另一台音源或软件。

## 家族与近亲：从单音到复音

| 乐器 | 发声方式 | 键盘 | 音色来源 |
|---|---|---|---|
| [[instrument:minimoog\|Minimoog]] | 模拟减法合成 | 单音为主 | 振荡器与滤波器现场生成 |
| [[instrument:roland-juno\|Roland Juno]] | 模拟减法合成 | 复音 | 振荡器加合唱效果 |
| [[instrument:dx7-fm\|DX7]] | FM 数字合成 | 复音 | 调制指数算法 |
| 合成器键盘（通用） | 视音源而定 | 61—88 键 | 预设或现场编程 |

这张表说明"合成器键盘"是一个类别而不是一件琴：同一排键后面可以是完全不同的发声原理。

## 历史演变：从整屋机器到一人乐队

| 时期 | 状态 |
|---|---|
| 1950 年代 | RCA 等机构做出大型电子音乐合成器，用打孔纸带控制 |
| 1960 年代 | Moog 与 Buchla 推出较紧凑的合成器，多数仍带钢琴式键盘 |
| 1970 年代 | 模拟合成器量产，复音与预设开始普及 |
| 1980 年代 | 数字合成与 FM 兴起，MIDI 让键盘与音源分离成为标准 |
| 1990 年代至今 | 软件合成器把整个音源搬进电脑，键盘常只作控制器 |

它从实验室走进录音棚，再走进每个人的电脑 —— 改变的不是键盘，而是键盘后面那部分。

## 常见误解

- "合成器键盘本身就是乐器。" 键盘是控制器；声音来自后面的音源，两者可以分开。
- "合成器只能模仿别的乐器。" 模仿只是用途之一，它也能造出没有原声对应物的声音。
- "音色是固定的。" 预设可以改，参数可以实时调制，同一个音每次都可能不同。
- "它不需要乐理。" 音高、和声与音区依然适用，只是材料从木材与金属换成了参数。
- "所有合成器都用同一种合成法。" 减法、FM、波表与采样差别很大，键盘相同不等于原理相同。

## 下一步

可以读 [[instrument:minimoog|Minimoog]] 看减法合成的经典实现，或读 [[instrument:dx7-fm|DX7]] 看数字 FM 怎样改变了八十年代的音色。若关心键盘与音源怎样分离，[[instrument:midi-controller|MIDI 控制器]] 是直接的延伸。
:::

::: en
A synthesizer keyboard separates the keys from the sound source completely. A pressed key only sends information; the sound is built by circuitry in real time. Timbre is no longer decided by material but by the settings of oscillators, filters and envelopes. The same instrument can imitate a piano or make a sound that never existed.

| Classification | Assignment |
|---|---|
| HS class | Electrophone — sound is generated by electronic circuits; the keyboard is only the interface |
| Sub-type | Oscillators generate · filter and envelope shape · keyboard or controller triggers |
| Family | Western · keyboard (electronic branch) · electronic instrument |
| Bayin | Not applicable — a Chinese system; the synthesizer keyboard is outside it |

## Structure: controller and sound source apart

```svg
<svg viewBox="0 0 640 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Synthesizer keyboard structure: the keyboard sends pitch and velocity information, oscillators generate waveforms, filters and envelopes shape them, and an amplifier outputs the sound">
  <g font-family="system-ui,sans-serif" font-size="11.5" fill="#A9A49B">
    <text x="20" y="22">Synthesizer keyboard — structure (control and sound apart)</text>
  </g>
  <rect x="30" y="150" width="140" height="30" rx="4" fill="#17171A" stroke="#6E6A64" stroke-width="1.4"/>
  <g stroke="#6E6A64" stroke-width="1.2">
    <path d="M46,150 L46,180"/><path d="M62,150 L62,180"/><path d="M78,150 L78,180"/>
    <path d="M94,150 L94,180"/><path d="M110,150 L110,180"/><path d="M126,150 L126,180"/>
    <path d="M142,150 L142,180"/><path d="M158,150 L158,180"/>
  </g>
  <path d="M170,165 L204,165" stroke="#5B7FA8" stroke-width="2.2" stroke-dasharray="4 3"/>
  <path d="M200,160 L208,165 L200,170 Z" fill="#5B7FA8"/>
  <rect x="210" y="138" width="86" height="54" rx="6" fill="#17171A" stroke="#5B7FA8" stroke-width="1.6"/>
  <text x="253" y="158" text-anchor="middle" font-size="10.5" fill="#5B7FA8">Oscillator</text>
  <text x="253" y="178" text-anchor="middle" font-size="9.5" fill="#A9A49B">wave and pitch</text>
  <path d="M296,165 L316,165" stroke="#9C7A3C" stroke-width="2.2"/>
  <rect x="318" y="138" width="86" height="54" rx="6" fill="#17171A" stroke="#9C7A3C" stroke-width="1.6"/>
  <text x="361" y="158" text-anchor="middle" font-size="10.5" fill="#9C7A3C">Filter</text>
  <text x="361" y="178" text-anchor="middle" font-size="9.5" fill="#A9A49B">shaping the tone</text>
  <path d="M404,165 L424,165" stroke="#E07A3F" stroke-width="2.2"/>
  <rect x="426" y="138" width="86" height="54" rx="6" fill="#17171A" stroke="#E07A3F" stroke-width="1.6"/>
  <text x="469" y="158" text-anchor="middle" font-size="10.5" fill="#E07A3F">Envelope and amp</text>
  <text x="469" y="178" text-anchor="middle" font-size="9.5" fill="#A9A49B">volume over time</text>
  <g font-family="system-ui,sans-serif" font-size="11" fill="#A9A49B">
    <text x="30" y="200">Keys: pitch and velocity information</text>
  </g>
  <text x="20" y="236" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">In an acoustic instrument material decides the tone; here waveforms, filters and envelopes do.</text>
  <text x="20" y="258" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">The same settings can produce a piano, a string section, or something with no acoustic counterpart.</text>
  <text x="20" y="282" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">Once keys and sound source are separate, they can be upgraded separately — the reason MIDI exists.</text>
</svg>
```

Three points:

1. The keyboard is an input device. It outputs pitch, velocity and aftertouch; it makes no sound by itself.
2. The sound source does everything. Oscillators give a waveform, filters remove partials, and envelopes decide how volume changes over time.
3. Settings can be saved and recalled. A preset turns one instrument into another in a second — something no acoustic instrument can do.

## Sound production: subtraction is a start, not the end

The classic method is subtractive synthesis: an oscillator produces a partial-rich sawtooth or square wave, a filter removes some partials, and an envelope controls volume over time. The sound goes from more to less, hence subtractive.

Other paths followed. FM uses one oscillator to modulate another's frequency; additive and wavetable synthesis build sound from waveform fragments; sampling puts recordings inside the source. They share the same keyboard and MIDI control — the difference is inside.

## Range: look at the keys and at the source

```range
{"range":"C2–C7","common":"C3–C6","caption":"合成器键盘的音域","caption_en":"Synthesizer keyboard range","note":"合成器键盘属电鸣乐器。常见 61 键键盘约 C2–C7；76 与 88 键型号更宽。音源本身通常可覆盖全部 MIDI 音高，键盘长度只决定一次能直接弹到多少音。"}
```

- A common 61-key board spans about C2–C7; 76- and 88-key models go further.
- The working register is C3–C6, where most presets and playing figures sit.
- Unlike an acoustic instrument, the sound source usually covers the full MIDI compass; key count only limits what the fingers reach directly, and octave or transpose buttons extend it.

## Timbre and how to hear it

Four cues:

1. The envelope is the most identifiable feature. A piano decays at once, a string enters slowly, a synthesizer can do either — this is often easier to hear than the partials.
2. The "plastic" quality comes from the filter. Sweeping the cutoff opens a window in the sound.
3. Modulation creates motion. An LFO on volume, pitch or filter gives vibrato, wah or tape-like wobble.
4. The same note can be many timbres. Change the preset and the same MIDI file sounds completely different — the fundamental difference from acoustic instruments.

```audiolab
{"type":"instrument","gm":"Lead 2 (sawtooth)","synth":"bowed","phrase":["C3","E3","G3","B3","C4"],"label":"合成器键盘的常用区：C3 到 C4","label_en":"The synthesizer keyboard's working register — C3 up to C4","hint":"注意锯齿波的明亮与持续的音量 —— 起音形状由包络决定，而不是由材料决定","hint_en":"Hear the bright sawtooth and sustained level — the envelope, not the material, shapes the attack."}
```

## Playing techniques: controllers beyond the keys

- Keys give pitch and velocity; pitch and mod wheels and aftertouch give continuous change.
- Performance often involves switching presets, so sound management becomes part of preparation.
- Polyphony sets how many notes can sound at once; early synths quietly dropped the earliest note when exceeded.
- As a controller it can make no sound at all, driving another source or a piece of software.

## The family and its relatives

| Instrument | Sound production | Keyboard | Source of tone |
|---|---|---|---|
| [[instrument:minimoog\|Minimoog]] | analogue subtractive | mostly mono | oscillators and filter in real time |
| [[instrument:roland-juno\|Roland Juno]] | analogue subtractive | polyphonic | oscillators plus chorus |
| [[instrument:dx7-fm\|DX7]] | digital FM | polyphonic | modulation-index algorithms |
| Synthesizer keyboard (generic) | depends on the source | 61–88 keys | presets or live programming |

The table shows that "synthesizer keyboard" is a category, not one instrument: entirely different sound engines can sit behind the same row of keys.

## History: from a room of machines to a one-person band

| Period | State |
|---|---|
| 1950s | Institutions such as RCA build large synthesizers controlled by punched tape |
| 1960s | Moog and Buchla produce more compact instruments, most still with piano-like keyboards |
| 1970s | Analogue synths go into mass production; polyphony and presets spread |
| 1980s | Digital synthesis and FM rise; MIDI makes the key/source split a standard |
| 1990s–today | Software synths move the whole source into the computer; keys often serve only as controllers |

It moved from the laboratory into the studio and then into every computer. What changed was not the keyboard but the part behind it.

## Common misconceptions

- "The synthesizer keyboard is itself the instrument." The keys are a controller; the sound comes from a separate source, and the two can be split.
- "A synthesizer can only imitate other instruments." Imitation is one use; it can also make sounds with no acoustic counterpart.
- "Its sounds are fixed." Presets can be edited and parameters modulated in real time, so the same note can differ each time.
- "It does not need music theory." Pitch, harmony and register still apply; only the material has become parameters.
- "All synthesizers use the same method." Subtractive, FM, wavetable and sampling differ greatly; identical keys do not mean identical principles.

## Next

Read [[instrument:minimoog|Minimoog]] for a classic subtractive implementation, or [[instrument:dx7-fm|DX7]] for the digital FM sound that reshaped the 1980s. For how keys and source are separated, [[instrument:midi-controller|MIDI controller]] is the direct continuation.
:::
