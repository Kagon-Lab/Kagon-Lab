# Kagon Lab

弦を弾く位置を変えると、同じ音程でもなぜ音色が変わるのか。そんな演奏中の疑問を出発点に、楽器の物理モデリングと音響信号処理を個人で研究しています。

I’m an independent audio software developer in Japan. I build physical models of musical instruments and study how to make their sound reproducible and their computation efficient.

## [Strings∀lter · Open Research](https://github.com/Kagon-Lab/StringsAlter-OSS)

**同じ110 Hzの音を、基音だけのときと、32の振動モードを使ったときで聴き比べる。**  
公開版は、弦の振動から直接WAVを合成する小さなPython実装です。弾いた直後と、余韻に移る頃の音色の違いに耳を傾けてみてください。

**What do the higher modes add to a plucked note?** Render the same A2 twice, first with the fundamental alone, then with 32 modes. Listen for how the difference changes as the note fades.

From the [project root](https://github.com/Kagon-Lab/StringsAlter-OSS#quick-start), run with Python 3.9+ and the standard library.

```sh
python3 -m src.modal_string --frequency 110 --modes 1 --output fundamental.wav
python3 -m src.modal_string --frequency 110 --modes 32 --output string.wav
```

[日本語ガイド](https://github.com/Kagon-Lab/StringsAlter-OSS/blob/main/docs/README.ja.md) · [Model and limitations](https://github.com/Kagon-Lab/StringsAlter-OSS/blob/main/docs/model.md) · [Offline benchmark](https://github.com/Kagon-Lab/StringsAlter-OSS/blob/main/src/benchmark.py) · [Roadmap](https://github.com/Kagon-Lab/StringsAlter-OSS/blob/main/ROADMAP.md)
