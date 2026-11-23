# μSX TOOLS

## はじめに

μSXを楽しむためのμSX専用ツール（オマケツール）を複数用意しています。
μSX独自機能やPICO9918の拡張機能を活かしたツールを継続してリリースしていく予定です。
ご期待ください。

尚、IOEμ本体は人力100％で開発していますが、ここで公開するμSX向けのツール（オマケツール）類はAI100%（目標）で開発しています。

### 1. CAS-IF

カセットテープ向けの便利ツールを複数用意（Digital-RAW BACKUP、RAW/CAS変換、CAS/RAW逆変換等のツール）しています。こちらは、[OptionBoardのReadme](/MuSX_OptionBoard/readme_musx_optionboard.md)を参照ください。

### 2. μSX MIDI Player

GroveポートをUARTとして使用します。GroveポートにMIDI I/FモジュールやMIDI音源モジュールを接続してください。
DOSコマンド「MUSXMIDI.COM」を使用してMIDIデータを再生出来ます。

詳細、「MUSXMIDI.COM」の使用方法は、[ツール](/MuSX_TOOLS/MuSX_MIDI_Player/)に同梱するREADMEを参照してください。

以下、使用例です。※ Xへのリンクです。

* [MIDI再生](https://x.com/kickstate7/status/2111589666428440759)

以下のMIDIモジュール等が使用できます。
* [M5Stack Unit-Synth](https://docs.m5stack.com/ja/unit/Unit-Synth)
* [M5Stack MIDI Unit](https://docs.m5stack.com/ja/unit/Unit-MIDI)
* [necobit MIDI Unit Mini for GROVE](https://necobit.com/denshi/midi-unit-mini-for-grove/)
* [necobit MIDI Unit for GROVE](https://necobit.com/denshi/grove-midi-unit/)
* [IoTメディアラボラトリ MIDIアダプタ ver 2.0](https://www.kadenken.com/view/item/000000001837)


![MIDI with SS for Grove port](image/Grove_uart_midi-unit_2.jpg)

![MIDI for Grove port](image/Grove_uart_midi-unit.jpg)

### 3. μSX STATION-X

μSX専用のTerminalソフトです。GroveポートをUARTとして使用します。

Clock Boost時は115.2Kbpsの高速シリアル通信を使用できます。Noramlモード時でも31.25kbpsでの通信が可能です。
ファイル転送として、YMODEM、XMODEM、RAW等に対応します。
また、PICO9918の拡張機能を利用し、80文字/行表示を実現しています。HEXダンプ表示も可能です。

使用方法等の詳細は、[ツール](/MuSX_TOOLS/MuSX_STATION-X/)に同梱するREADMEを参照してください。

適宜、OptionBoard の X-Conveter基板、USB-Serial Converter基板 と併用すると便利かと思います。[OptionBoardのReadme](/MuSX_OptionBoard/readme_musx_optionboard.md)を参照ください。

![STATION-X](image/station-x.jpg)

以下、使用例（開発時のバージョンです）です。※ Xへのリンクです。

* [高速スクロール](https://x.com/kickstate7/status/2113569612780716156)
* [多機能](https://x.com/kickstate7/status/2116412953335636097)




