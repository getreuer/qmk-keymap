# @getreuer's QMK keymap

(This is not an officially supported Google product.)

![ZSA Voyager](doc/voyager.jpg)

This is my [Quantum Mechanical Keyboard (QMK)](https://docs.qmk.fm) keymap for
the Dactyl Ergodox, ZSA Moonlander, ZSA Voyager, and ZSA Wireless Voyager
keyboards. Who knew a keyboard [could do so
much?](https://getreuer.info/posts/keyboards/tour/index.html)


## License

This repo uses the Apache License 2.0 except where otherwise indicated. See the
[LICENSE file](LICENSE.txt) for details.


## Community modules

Several features are developed as QMK community modules in
[getreuer/qmk-modules](https://github.com/getreuer/qmk-modules/), a git
submodule of this repo. Detailed documentation can be found in the links below.
For developers, see also my post [developing QMK
features](https://getreuer.info/posts/keyboards/developing-qmk-features/index.html)
for general tips on writing modules and contributing to QMK.

* [Custom shift
  keys](https://getreuer.info/posts/keyboards/custom-shift-keys/index.html)
  &ndash; customize what keycode is produced when shifted

* [Cyclotab](https://getreuer.info/posts/keyboards/cyclotab/index.html) &ndash;
  a swapper implementation for easier Alt+Tabbing

* [Lumino](https://getreuer.info/posts/keyboards/lumino/index.html) &ndash; a
  minimal, opinionated control scheme for RGB matrix lighting

* [Mouse Turbo
  Click](https://getreuer.info/posts/keyboards/mouse-turbo-click/index.html)
  &ndash; macro that clicks the mouse rapidly

* [Orbital
  Mouse](https://getreuer.info/posts/keyboards/orbital-mouse/index.html) &ndash;
  a polar approach to mouse key control

* [PaletteFx](https://getreuer.info/posts/keyboards/palettefx/index.html) &ndash;
  palette-based animated RGB matrix lighting effects

* [Select Word](https://getreuer.info/posts/keyboards/select-word/index.html)
  &ndash; macro for convenient word or line selection

* [Sentence Case](https://getreuer.info/posts/keyboards/sentence-case/index.html)
  &ndash; automatically capitalize the first letter of sentences

* [SOCD Cleaner](https://getreuer.info/posts/keyboards/socd-cleaner/index.html)
  &ndash; enhance WASD for fast inputs for gaming

* [Super Leader](https://getreuer.info/posts/keyboards/super-leader/index.html)
  &ndash; a snappy leader key with concise definitions

The following were originally developed here and have since graduated to become
QMK core features. It is recommended to use the QMK core implementations, but
perhaps for sake of customization or curiosity, you may continue to use these
module versions:

* [Achordion](https://getreuer.info/posts/keyboards/achordion/index.html)
  &ndash; module predecessor of [QMK's Chordal
  Hold](https://docs.qmk.fm/tap_hold#chordal-hold)

* [Autocorrection](https://getreuer.info/posts/keyboards/autocorrection/index.html)
  &ndash; module version of [QMK's
  Autocorrect](https://docs.qmk.fm/features/autocorrect)

* [Caps Word](https://getreuer.info/posts/keyboards/caps-word/index.html)
  &ndash; module version of [QMK's Caps
  Word](https://docs.qmk.fm/features/caps_word)

* [Keycode
  String](https://getreuer.info/posts/keyboards/keycode-string/index.html)
  &ndash; module version of [QMK's Keycode
  String](https://docs.qmk.fm/unit_testing#keycode-string)

* [Layer Lock key](https://getreuer.info/posts/keyboards/layer-lock/index.html)
  &ndash; module version of [QMK's Layer
  Lock](https://docs.qmk.fm/features/layer_lock)

* [Repeat Key](https://getreuer.info/posts/keyboards/repeat-key/index.html)
  &ndash; module version of [QMK's Repeat
  Key](https://docs.qmk.fm/features/repeat_key)

* [Speculative
  Hold](https://getreuer.info/posts/keyboards/speculative-hold/index.html)
  &ndash; module version of [QMK's Speculative
  Hold](https://docs.qmk.fm/tap_hold#speculative-hold)

* [Tap Flow](https://getreuer.info/posts/keyboards/tap-flow/index.html) &ndash;
  module predecessor of [QMK's Flow
  Tap](https://docs.qmk.fm/tap_hold#flow-tap)


## My keymap

Here is a visualization of my keymap. See [getreuer.c](getreuer.c) for full
details. Beware, much of this keymap is arbitrary and bespoke. I don't recommend
it to anyone. Rather, you might find useful bits here for inspiration in
refining your own keymap.

### Layers

**Base layer** ([Magic
Sturdy](https://getreuer.info/posts/keyboards/alt-layouts/index.html#magic-sturdy) with home row mods)

![Base layer](doc/layout-0-base.png)

**Symbol layer**

![Symbol layer](doc/layout-1-symbol.png)

**Navigation layer**

![Nav layer](doc/layout-2-nav.png)

**Numpad layer**

![Num layer](doc/layout-3-num.png)

**Game layer**

![Game layer](doc/layout-4-game.png)

**Window management and board functions**

![Win layer](doc/layout-5-win.png)

**Funky fun layer**

![Fun layer](doc/layout-6-fun.png)

**Mouse keys and extras**

![Ext layer](doc/layout-7-ext.png)

**Automouse layer**

![Mou layer](doc/layout-8-mou.png)


### Magic key

The magic key &bigstar; is implemented in QMK using the [Alternate Repeat
Key](https://docs.qmk.fm/features/repeat_key#alternate-repeating). I use this
key for typing shortcuts and to remove the main SFBs in my layout.

<table>
<tr><td><kbd>A</kbd> <kbd>&bigstar;</kbd> = <tt>O</tt>&nbsp;&nbsp;</td>
  <td><kbd>I</kbd> <kbd>&bigstar;</kbd> = <tt>ON</tt></td>
  <td><kbd>P</kbd> <kbd>&bigstar;</kbd> = <tt>Y</tt></td>
  <td><kbd>U</kbd> <kbd>&bigstar;</kbd> = <tt>E</tt></td>
</tr>
<tr><td><kbd>C</kbd> <kbd>&bigstar;</kbd> = <tt>Y</tt></td>
  <td><kbd>L</kbd> <kbd>&bigstar;</kbd> = <tt>K</tt></td>
  <td><kbd>Q</kbd> <kbd>&bigstar;</kbd> = <tt>UEN</tt></td>
  <td><kbd>Y</kbd> <kbd>&bigstar;</kbd> = <tt>P</tt></td>
</tr>
<tr><td><kbd>D</kbd> <kbd>&bigstar;</kbd> = <tt>Y</tt></td>
  <td><kbd>M</kbd> <kbd>&bigstar;</kbd> = <tt>ENT</tt>&nbsp;&nbsp;</td>
  <td><kbd>R</kbd> <kbd>&bigstar;</kbd> = <tt>L</tt></td>
  <td><kbd>&#9141;</kbd> <kbd>&bigstar;</kbd> = <tt>THE</tt></td>
</tr>
<tr><td><kbd>E</kbd> <kbd>&bigstar;</kbd> = <tt>U</tt></td>
  <td><kbd>N</kbd> <kbd>&bigstar;</kbd> = <tt>ION</tt></td>
  <td><kbd>S</kbd> <kbd>&bigstar;</kbd> = <tt>K</tt></td>
  <td><kbd>.</kbd> <kbd>&bigstar;</kbd> = <tt>./</tt></td>
</tr>
<tr><td><kbd>G</kbd> <kbd>&bigstar;</kbd> = <tt>Y</tt></td>
  <td><kbd>O</kbd> <kbd>&bigstar;</kbd> = <tt>A</tt></td>
  <td><kbd>T</kbd> <kbd>&bigstar;</kbd> = <tt>MENT</tt>&nbsp;&nbsp;</td>
  <td><kbd>#</kbd> <kbd>&bigstar;</kbd> = <tt>INCLUDE</tt></td>
</tr>
</table>


### Leader sequences

My comma key is also the [Super
Leader](https://getreuer.info/posts/keyboards/super-leader/index.html) key. I
use it followed by a short mnemonic key sequence to perform infrequent actions.

<table>
<tr><th>Input</th><th>Output</th><th>Input</th><th>Output</th></tr>
<tr><td><kbd>LEADER</kbd>&nbsp;&nbsp;</td><td><tt>,</tt></td><td colspan="2"><i>Unicode characters.</i></td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>LEADER</kbd>&nbsp;&nbsp;</td><td>Mouse wheel down</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>C</kbd> <kbd>H</kbd>&nbsp;&nbsp;</td><td>✅</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>.</kbd>&nbsp;&nbsp;</td><td>GUI+Tab</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>G</kbd> <kbd>R</kbd>&nbsp;&nbsp;</td><td>😁</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>P</kbd>&nbsp;&nbsp;</td><td>Ctrl+V</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>P</kbd> <kbd>A</kbd>&nbsp;&nbsp;</td><td>🥳</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>Y</kbd>&nbsp;&nbsp;</td><td>Ctrl+C</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>R</kbd> <kbd>O</kbd>&nbsp;&nbsp;</td><td>🚀</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>A</kbd> <kbd>P</kbd>&nbsp;&nbsp;</td><td>Ctrl+A, Ctrl+V</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>S</kbd> <kbd>T</kbd>&nbsp;&nbsp;</td><td>🤩</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>A</kbd> <kbd>Y</kbd>&nbsp;&nbsp;</td><td>Ctrl+A, Ctrl+C</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>S</kbd> <kbd>W</kbd>&nbsp;&nbsp;</td><td>😅</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>G</kbd>&nbsp;&nbsp;</td><td>Type "<tt>getreuer</tt>"</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>T</kbd> <kbd>H</kbd>&nbsp;&nbsp;</td><td>🙏</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>N</kbd>&nbsp;&nbsp;</td><td>Ctrl+A, Esc (Enter Tmux copy mode)</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>U</kbd> <kbd>P</kbd>&nbsp;&nbsp;</td><td>🙃</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>D</kbd> <kbd>F</kbd> <kbd>U</kbd>&nbsp;&nbsp;</td><td>DFU mode</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>X</kbd>&nbsp;&nbsp;</td><td>❌</td></tr>
<tr><td colspan="2"><i>HTML typing shortcuts.</i></td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>E</kbd> <kbd>N</kbd>&nbsp;&nbsp;</td><td>– (en dash)</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>H</kbd> <kbd>A</kbd>&nbsp;&nbsp;</td><td>Type "<tt>&lt;a&gt;&lt;/a&gt;</tt>" HTML tags</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>E</kbd> <kbd>M</kbd>&nbsp;&nbsp;</td><td>— (em dash)</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>H</kbd> <kbd>D</kbd>&nbsp;&nbsp;</td><td>Type "<tt>&lt;div&gt;&lt;/div&gt;</tt>" HTML tags</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>L</kbd> <kbd>E</kbd>&nbsp;&nbsp;</td><td>≤</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>H</kbd> <kbd>K</kbd>&nbsp;&nbsp;</td><td>Type "<tt>&lt;kbd&gt;&lt;/kbd&gt;</tt>" HTML tags</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>G</kbd> <kbd>E</kbd>&nbsp;&nbsp;</td><td>≥</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>H</kbd> <kbd>T</kbd>&nbsp;&nbsp;</td><td>Type "<tt>&lt;table&gt;&lt;/table&gt;</tt>" HTML tags</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>N</kbd> <kbd>E</kbd>&nbsp;&nbsp;</td><td>≠</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>H</kbd> <kbd>U</kbd>&nbsp;&nbsp;</td><td>Type "<tt>&lt;ul&gt;&lt;/ul&gt;</tt>" HTML tags</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>A</kbd> <kbd>E</kbd>&nbsp;&nbsp;</td><td>≈</td></tr>
<tr><td colspan="2"><i>Lighting control.</i></td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>L</kbd> <kbd>A</kbd>&nbsp;&nbsp;</td><td>←</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>L</kbd> <kbd>L</kbd>&nbsp;&nbsp;</td><td>Lumino key</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>R</kbd> <kbd>A</kbd>&nbsp;&nbsp;</td><td>→</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>L</kbd> <kbd>A</kbd>&nbsp;&nbsp;</td><td>Lighting preset A</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>U</kbd> <kbd>A</kbd>&nbsp;&nbsp;</td><td>↑</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>L</kbd> <kbd>B</kbd>&nbsp;&nbsp;</td><td>Lighting preset B</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>D</kbd> <kbd>A</kbd>&nbsp;&nbsp;</td><td>↓</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>L</kbd> <kbd>R</kbd>&nbsp;&nbsp;</td><td>Pick a random palette</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>I</kbd> <kbd>M</kbd> <kbd>P</kbd>&nbsp;&nbsp;</td><td>⇒</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>L</kbd> <kbd>P</kbd>&nbsp;&nbsp;</td><td>Next palette</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>I</kbd> <kbd>N</kbd> <kbd>F</kbd>&nbsp;&nbsp;</td><td>∞</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>L</kbd> <kbd>E</kbd>&nbsp;&nbsp;</td><td>Next lighting effect</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>P</kbd> <kbd>M</kbd>&nbsp;&nbsp;</td><td>±</td></tr>
<tr><td colspan="2"><i>Sentence case.</i></td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>C</kbd> <kbd>C</kbd>&nbsp;&nbsp;</td><td>ℂ</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>S</kbd> <kbd>Y</kbd>&nbsp;&nbsp;</td><td>Enable Sentence Case</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>Q</kbd> <kbd>Q</kbd>&nbsp;&nbsp;</td><td>ℚ</td></tr>
<tr><td><kbd>LEADER</kbd> <kbd>S</kbd> <kbd>N</kbd>&nbsp;&nbsp;</td><td>Disable Sentence Case</td><td><kbd>LEADER</kbd> <kbd>C</kbd> <kbd>R</kbd> <kbd>R</kbd>&nbsp;&nbsp;</td><td>ℝ</td></tr>
</table>


## Installation

This repo works as an [External QMK
Userspace](https://docs.qmk.fm/newbs_external_userspace) and makes use of the
[Community Modules](https://docs.qmk.fm/features/community_modules).

### Dactyl Ergodox, Moonlander, Voyager

1. [Set up QMK](https://docs.qmk.fm/newbs) or [update your QMK set
   up](https://docs.qmk.fm/newbs_git_using_your_master_branch#updating-your-master-branch)
   to get the latest.

2. Clone this repo locally

   ```sh
   git clone --recurse-submodules https://github.com/getreuer/qmk-keymap
   ```

3. Run the following shell command, replacing "`path/to/qmk-keymap`" with the
   relative path to your clone of `qmk-keymap` from the previous step:

   ```sh
   qmk config user.overlay_dir="$(realpath path/to/qmk-keymap)"
   ```

Compile and flash the keymap with

```sh
# Dactyl Ergodox
qmk flash -kb handwired/dactyl_promicro -km getreuer
# Moonlander
qmk flash -kb zsa/moonlander -km getreuer
# Voyager
qmk flash -kb zsa/voyager -km getreuer
```

### Wireless Voyager

For the Wireless Voyager ("Woyager"), set up ZSA's fork instead of QMK mainline
with this command:

```sh
qmk setup zsa/qmk_firmware -b firmware25
```

As in steps 2 and 3 above, clone this repo and use `qmk config` to set
`user.overlay_dir`.

Compile and flash the keymap with

```sh
# Woyager (+ dual Navigators)
qmk flash -kb zsa/wireless_voyager -km getreuer
```

