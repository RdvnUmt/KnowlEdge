# KnowlEdge

An edge AI app that detects drones by their sound, with no internet connection. It classifies audio from a USB microphone in real time on a T3 Gemstone O1 board (TI AM67A) and raises an alarm when it hears a drone.

[Demo video](https://youtu.be/7eFiA2c9zL8) · [Full project document](takimlar/knowledge/README.md) · [Measurements](takimlar/knowledge/docs/olcum.md) · [Training log](takimlar/knowledge/training/README.md) (these three documents are in Turkish)

```text
USB microphone → 0.5 s window → log-mel (CPU) → MobileNetV3 (C7x/MMA accelerator) → average of last 2 s > 0.90 → alarm
```

## Results

All measured on the board, offline.

| Measurement | Result |
|---|---|
| Clip F1 (410 clips: 176 with a drone, 234 without) | **0.934** |
| Precision / recall | 0.937 / 0.932 |
| Time per window | **27 ms** |
| First alarm (median) | 2 s |
| Sites and drone types never seen in training | 72 of 72 clips detected |

Weak points: it misses most drones more than 100 meters away, and detection drops sharply when traffic noise is as loud as the drone. See the [project document](takimlar/knowledge/README.md#sonuçlar) for details.

## How it evolved

| Stage | What changed? | Test F1 |
|---|---|---:|
| 1 | Openly licensed data only, plus noise and wind samples | 0.853 |
| 2 | Everyday sounds as negatives, data from a new site, shorter decision time | 0.928 |
| 3 (v3a) | New drone types, speech removed from the recordings | 0.940 |
| Submission (v6) | More unseen drone types, threshold of 0.90 | 0.934 |

The test sets differ slightly between stages (402, 412, 412 and 410 clips). F1 dropped a little in v6, but on 73 clips of drone types never heard in training, detections rose from 27 to 53. That is why we submitted it. Approaches we tried and dropped are also in the [training log](takimlar/knowledge/training/README.md).

## Repo layout

| Path | Contents |
|---|---|
| [`takimlar/knowledge/src`](takimlar/knowledge/src) | The app that runs on the board, and the live panel |
| [`takimlar/knowledge/training`](takimlar/knowledge/training) | Data preparation and training |
| [`takimlar/knowledge/derleme`](takimlar/knowledge/derleme) | Compiling the model for the accelerator |
| [`takimlar/knowledge/test-seti`](takimlar/knowledge/test-seti) | The 410-clip test set |
| `olcum/`, `sablon/` | The competition's own evaluation tools |

## Team

[yunuseozcelik](https://github.com/yunuseozcelik) (captain) and [RdvnUmt](https://github.com/RdvnUmt). Built for the [T3 Gemstone Challenge · Edge AI](https://github.com/t3gemstone/challenge-01) competition (December 2026). The code is [MIT](takimlar/knowledge/LICENSE) licensed. Data and model licenses are listed in the [project document](takimlar/knowledge/README.md#takım-ve-lisans).
