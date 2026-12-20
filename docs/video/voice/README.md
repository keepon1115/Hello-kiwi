# ハローキウイ マスコットの声のつくり方

`C:\dev\claft-voice` と同じ方式で作ります（手順は Notion の「claft-voice 音声の作り方」を参照）。セリフを1本ずつ Gemini の音声生成（`gemini-3.1-flash-tts-preview`）に送り、wav（24kHz・16bit・モノラル）で保存します。字幕は音声とは別に、動画編集のときに入れます。

## このフォルダのファイル

- `narration.json`：マスコットのセリフ 35本（#1〜#5 の33本＋つなげた版のつなぎ2本）
  - `id`：`動画番号-セリフ番号`（台本 `../shorts-script-v1.md` の行の順）。`J-34`・`J-45` は5本をつなげた版でだけ使うつなぎ
  - `read`：AIに読ませる文。数字は英単語で書き、TOEIC は `toe-ick`、Keepon Labo は `Keep On Labo` と書いて読み間違いを防いでいる（CLAFT→クラフトと同じ考え方）
  - `text`：画面に出す英語（字幕で英語も出す場合）
  - `ja`：日本語字幕
- ノブ先生のセリフ（#2）は本人が話すので入っていません

## claft-voice との違い（ここだけ変える）

1. **声の指示を英語のマスコット向けにする。** `make_voice.py` の指示は「日本語ナレーションを女性アナウンサーとして読む」なので、次に差し替える。

   ```txt
   Read the following English line aloud as a cute, friendly kiwi bird mascot of a small English school in Japan: cheerful, warm and a little playful, with clear, natural pronunciation, slightly slower than usual so Japanese learners can follow. Read only the line.
   ```

   音声が返らなかったときの短い指示：

   ```txt
   Read aloud in a cheerful, friendly tone:
   ```

2. **試す声を変える。** PR動画で使った Kore・Erinome・Despina は落ち着いたナレーション向け。マスコット向けに、明るめの声から聴き比べる。
   - 候補：Puck、Leda、Zephyr、Achird、Laomedeia
   - 聴き比べには、名前の入らない `1-03`、`3-01`、`5-07` の3本を使うと違いが分かりやすい

3. **名前が決まるまで `1-02` は作らない。** `read` の `{NAME}` を名前に置き換えてから、この1本だけ作る。

## 手順（案）

claft-voice を直接書き換えずに、コピーして使う。

1. `C:\dev\claft-voice` を `C:\dev\hellokiwi-voice` にコピーし、`out` の中身を空にする
2. この `narration.json` を上書きで置く
3. `make_voice.py` の声の指示を上の文に差し替える
4. 声を聴き比べる（候補ごとに `--voice` を付けて、上の3本だけ作る）
5. 声を決めたら、`1-02` 以外をまとめて作る
6. 気になるセリフは `--takes 3` で作り直して選ぶ
7. 動画編集で、全セリフの音量をそろえる（PR動画と同じく -16 LUFS が目安）

## まだ確かめていないこと

- `make_voice.py` が `id`・`read` 以外の項目（`text`・`ja`）を無視するかどうか。エラーになる場合は、その2つを消した版を使う
- `--sample` で試す声が、スクリプトの中で固定されているかどうか
- `--only` に `1-03` のようなハイフン入りの番号を渡せるかどうか
