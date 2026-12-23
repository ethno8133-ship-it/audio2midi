# 録音をMIDIに

録音した音声 (wav / mp3 / m4a など) や、その場でマイク録音した音を、ブラウザの中だけで MIDI (.mid) に変換するツールです。音声はどこにも送信されません。

- 音程検出: [Spotify basic-pitch](https://github.com/spotify/basic-pitch-ts) (Apache-2.0)。`bp/` と `model/` は同パッケージ由来で、ライセンスは `bp/LICENSE.txt`。
- 実行: TensorFlow.js
