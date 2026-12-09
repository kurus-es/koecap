# こえきゃぷ (KoeCap) for OBS

声で話した「いまやっていること」を字幕として出すOBS拡張機能です。

## できること

- 字幕の操作が声でできます。
- キーワードでOBSの操作もできます。
- 字幕が変わるときの動きや文字の色を、プラグインで変えられます（プラグインの機能は β 版です）。
- 話した言葉に、このパソコンの中の LLM（話し相手）が返事をして、字幕に出せます。

## ダウンロード

- [**はじめての方**　こえきゃぷをダウンロード](https://github.com/kurus-es/koecap/releases/latest/download/KoeCap.zip)
- [**使っている方**　最新の版に更新](https://github.com/kurus-es/koecap/releases/latest/download/KoeCap-update.zip)
- [**ソースコード**　最新のソース](https://github.com/kurus-es/koecap/releases/latest/download/KoeCap-source.zip)

0.4.0 より前の版を使っている方は、先に [0.4.0 の更新の zip](https://github.com/kurus-es/koecap/releases/tag/v0.4.0) で 0.4.0 にするか、「はじめての方」の zip を使ってください。

## インストール

1. **zip を展開する**  
   `KoeCap` フォルダを好きな場所に置きます。
2. **OBS にスクリプトを足す**  
   OBS の「ツール」→「スクリプト」→「＋」→ `KoeCap` フォルダの `koecap.lua` を選びます。
3. **OBS にドックを足す**  
   OBS の「ドック」→「カスタムブラウザドック」で  
   ドック名： `こえきゃぷ`  
   URL： `http://localhost:8765/`  
   と書いて「適用」を押します。

くわしい使い方は zip の中の `README.txt` にあります。

## 動作環境

- Windows 10 / 11 64bit
- OBS Studio 30 以降
- メモリ 8GB以上、推奨 16GB以上
- ディスク 空き容量 1GB以上推奨
- LLM（話し相手）を使うときは、選んだモデルに合わせて、さらにメモリとディスクが要ります（目安は zip の中の `README.txt`）

## インターネットとの通信

音声モデルと LLM（話し相手）のモデルを取りに行くときだけ、インターネットにつなぎます。

- キーワード検出用 Vosk small-ja 0.22… alphacephei.com
- 高精度認識用 ReazonSpeech… github.com/k2-fsa/sherpa-onnx
- LLM（話し相手）のモデル… huggingface.co（「LLM設定」で選んで［ダウンロード］を押した物だけ）

利用状況・新しい版の確認は送っていません。ドックとアプリのやり取りと、LLM に渡す言葉と返事は、このパソコンの中だけです。

## ライセンス

### こえきゃぷ本体

こえきゃぷは [**GNU General Public License version 3**](LICENSE.txt) で配布します。
同梱の pykakasi が同じライセンスのためです。ソースコードは、各版のソースの zip です。

タイマーの音（zip の中の `app\plugins_std\std\` の 9 つの音）は、こえきゃぷのために作った音で、こえきゃぷ本体と同じ GPL-3.0 です。
この 9 つの音が配信や録画に入っても、その配信や録画に GPL-3.0 の条件は付きません。
自分で sounds フォルダやプラグインのフォルダに入れた音は、こえきゃぷの物ではありません。使ってよいか・配信に流してよいかは、その音を作った人や配っている所の決まりに従ってください。

こえきゃぷの HTML ソースのページが、決まった呼び口（koecapPlugin.register と、そこから渡す値）で読み込む、自分で入れたプラグインのスクリプトと CSS は、こえきゃぷとは別の作品として扱います。呼び口だけを使うプラグインは、作った人が選んだライセンスで配れます（GPL-3.0 にする必要はありません）。
こえきゃぷに最初から入っている物（ページ・動きなどを動かすスクリプト・最初から入っているプラグイン）は、こえきゃぷ本体と同じ GPL-3.0 です。これらを写して入れたプラグインには、GPL-3.0 が付きます。
zip の plugins_extra フォルダのプラグインも、こえきゃぷ本体と同じ GPL-3.0 です。
plugin_guide.txt の例は、自由に写して使えます。

こえきゃぷは無保証です。使ったこと・使えなかったことで起きたことについて、作成者は責任を負いません。

### ソフトウェア・ライブラリ他

**Python 本体**

| ソフトウェア | ライセンス |
|---|---|
| Python 3.12.10 | PSF License |
| Microsoft Visual C++ のランタイム | Microsoft の再頒布可能コード |
| OpenSSL 3.0.16 | Apache-2.0 |
| bzip2 1.0.8 | bzip2 License |
| libffi | MIT |
| zlib 1.3.1 | zlib License |
| Expat 2.7.1 | MIT 系 |
| libmpdec 2.5.1 | BSD 系 2 か条 |
| SQLite 3.49.1 | パブリックドメイン |
| liblzma | パブリックドメイン |
| HACL\* | MIT |

**ライブラリ**

| ライブラリ | 版 | ライセンス |
|---|---|---|
| pykakasi | 2.3.0 | GPL-3.0 |
| vosk | 0.3.45 | Apache-2.0 |
| Kaldi | ※vosk 同梱 | Apache-2.0 |
| libgcc・libstdc++ | ※vosk 同梱 | GPL 3 ＋ GCC Runtime Library Exception 3.1 |
| libwinpthread | ※vosk 同梱 | MIT 系 ＋ BSD 系 3 か条 |
| sherpa-onnx・sherpa-onnx-core | 2.0.1 | Apache-2.0 |
| ONNX Runtime | ※sherpa-onnx 同梱 | MIT |
| sounddevice | 0.5.6 | MIT |
| PortAudio | ※sounddevice 同梱 | MIT 系 |
| requests | 2.34.2 | Apache-2.0 |
| certifi | 2026.10.23 | MPL-2.0 |
| tqdm | 4.70.1 | MIT と MPL-2.0 |
| urllib3 | 2.8.0 | MIT |
| charset-normalizer | 3.5.2 | MIT |
| srt | 3.5.3 | MIT |
| jaconv | 0.5.0 | MIT |
| deprecated | 3.0.0 | MIT |
| cffi | 2.1.1 | MIT No Attribution |
| colorama | 0.4.6 | BSD-3-Clause |
| idna | 3.20 | BSD-3-Clause |
| websockets | 17.3 | BSD-3-Clause |
| pycparser | 3.12 | BSD-3-Clause |
| wrapt | 2.5.1 | BSD-2-Clause |

libgcc・libstdc++・libwinpthread の元のソースは https://gcc.gnu.org/ と https://www.mingw-w64.org/ で手に入ります。

**LLM（話し相手）の部品**

| ソフトウェア | 版 | ライセンス |
|---|---|---|
| llama.cpp（Vulkan 版・ggml を含む） | b13056 | MIT |
| cpp-httplib | ※llama.cpp 同梱 | MIT |
| BoringSSL | 0.20261105.0 ※llama.cpp 同梱 | Apache-2.0 ほか |
| nlohmann/json | ※llama.cpp 同梱 | MIT |
| llamafile の sgemm | ※llama.cpp 同梱 | MIT |
| stb_image | ※llama.cpp 同梱 | MIT かパブリックドメイン |
| miniaudio | ※llama.cpp 同梱 | パブリックドメインか MIT No Attribution |
| xxHash | ※llama.cpp 同梱 | BSD-2-Clause |
| rotate-bits | ※llama.cpp 同梱 | MIT |
| sha1・sha256・subprocess.h | ※llama.cpp 同梱 | パブリックドメイン |
| LLVM OpenMP | ※llama.cpp 同梱 | Apache-2.0 with LLVM Exceptions ほか |
| Vulkan-Headers | ※llama.cpp 同梱 | MIT |
| llama-server の画面の部品 | ※llama.cpp 同梱 | MIT ほか |
| llama-brand のロゴ | ※llama.cpp 同梱 | CC BY-NC 4.0（ggml-org の配り物の許しによる） |
| フォント LlamaSans・LlamaMono | ※llama.cpp 同梱 | SIL Open Font License 1.1 |

## 使用する際にダウンロードされるファイル

次のファイルは zip に入っていません。使うときに、こえきゃぷが使う人のパソコンへ配布元から直接ダウンロードします（LLM のモデルは「LLM設定」で選んで［ダウンロード］を押した物だけ）。ライセンスは配布元の表示によります。

| モデル | 配布元 | ライセンス |
|---|---|---|
| Vosk の日本語モデル small-ja 0.22 | alphacephei.com | Apache-2.0 |
| ReazonSpeech の k2 モデル | github.com/k2-fsa/sherpa-onnx | Apache-2.0 |
| Gemma 4 E2B（Google。ggml-org が変換） | huggingface.co | Apache-2.0 |
| Sarashina2.2-3B（SB Intuitions。mmnga が変換） | huggingface.co | MIT |
| llm-jp-4.1 32B（llm-jp〔国立情報学研究所〕） | huggingface.co | Apache-2.0（安全の学習に、独自の規約があるデータ AnswerCarefully を使っています） |
| Qwen4 35B-A3B 日本語（Aikimi。元は Qwen・変換は unsloth） | huggingface.co | Apache-2.0（学習のデータの一部は CC BY-SA 3.0） |
| Qwen4 35B-A3B＋日本語の直し（ggml-org。元は Qwen。直しの LoRA は LPFchan） | huggingface.co | Apache-2.0 |

## 最新の版と問い合わせ

最新の版: 0.5.0

困ったときは [Issues](../../issues) へ。報告用の zip には聞こえた言葉やキーワードの言葉が入るので、人に見せてよいか確かめてから添えてください。
