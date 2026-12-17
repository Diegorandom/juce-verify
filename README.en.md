[Español](README.md) · **English**

# juce-verify

**Measures what a JUCE plugin claims you can hear.** It packages nothing and does not need the Projucer: it builds with CMake and runs real audio processing, through actual `juce::AudioProcessor` classes, to answer with numbers questions that are usually answered from memory.

> The rule of this repository: **no audible effect is claimed without a measured number.** If a claim cannot be measured here, the README says it cannot be measured.

I wrote this for a plugin course: each command verifies the audio claim of one specific cell, and the "cell" column in the table is the reason each measurement exists.

## Subcommands

| Command | What it measures | Course cell |
|---|---|---|
| `passthrough` | that the signal leaves as it enters (bit-exact) and how many times the host calls the processor | W3.3b · *introduction to Projucer* |
| `zipper` | maximum jump between samples, with and without smoothing, against a reference | W3.4a · W3.4b |
| `blocksize` | that the output does not depend on block size (16 → 2048) | W3.3b |
| `deadline` | worst block against its own deadline: clean vs 1 MB touched per block | W3.4b · *processing and real time* |
| `latency` | latency in samples, measured with an impulse | W3.4b |

`todo` runs all five in sequence and returns a non-zero exit code if any of the key checks fails.

## Reference results

JUCE 8.0.16-security · 48 kHz · 1 kHz sine · macOS. Raw output is in [RESULTS.md](RESULTS.md).

| Measure | Result |
|---|---|
| **passthrough** | difference **0.000e+00** · 1× `prepareToPlay` · **94×** `processBlock` for 1 s in blocks of 512 |
| **zipper** | reference **−23.7 dBFS** · without smoothing **−9.0 dBFS** (**+14.7 dB**) · 20 ms ramp **−23.7 dBFS** (**0.0 dB**) |
| **blocksize** | maximum difference **0.000e+00** between blocks of 16 and 2048 samples |
| **deadline** | 1 MB per block: **79.6 %** of the deadline at 32 samples, 14.3 % at 64, 5.5 % at 128, 3.0 % at 256, 1.1 % at 512, **0.7 %** at 1024 · clean: 5.0 % · 2.0 % · 1.8 % · 0.6 % · 0.1 % · 0.2 % |
| **latency** | impulse peak at sample **240** → **5.000 ms** at 48 kHz |

## Usage

Requires CMake 3.22+ and a C and C++ compiler.

```bash
cmake -S . -B build -DJUCE_DIR=/path/to/JUCE -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 8
./build/juce-verify_artefacts/Release/juce-verify todo
```

`JUCE_DIR` is a parameter on purpose: the harness survives the next JUCE version bump without touching a line. Tested with **JUCE 8.0.16-security**.

## How this was built

This repository is the artifact of an **agentic workflow**, and the interesting part is not that the code compiles: it is the loop.

```
human decision  →  the agent measures  →  the measurement contradicts the agent
                →  the agent corrects and measures again  →  the figure is published
```

The human set the four non-technical decisions: what to write, where, how it is verified in class, and **how much had to be verified**. The agent built the environment, wrote the harness, ran it, and — this is the auditable part — **was wrong three times and caught itself.**

### The three corrections, in order

**1 · I simulated with `float` when the code declares `double`.** While verifying a phase defect in a wave generator, the 32-bit simulation gave *zero cents* of error and the document claimed *+11.82*. I was about to publish "the document is wrong". The code declares `double`; with `double` it gives exactly 146 samples and +11.82 cents. **The error was in my instrument, not in the object measured.** Lesson written into the harness: the declared type is part of the fact.

**2 · The first deadline measurement was noise.** The `deadline` command allocated a vector the size of the block — a few hundred bytes — and measured 2.12 % of the deadline against 3.01 %, with cases where allocating came out *faster* than not allocating. The signal was below scheduler noise. It was changed to **1 MB per block, touched**, which forces page faults; then the contrast became monotonic. **A real-time violation is not shown with a stopwatch over a small allocation.**

**3 · A finding that was not looked for.** Fixing the above made the table show something that was not in the design: **the deadline breaks sooner with small blocks.** 79.6 % of the deadline at 32 samples, 0.7 % at 1024 — same code. The reason is that the deadline *is* the block duration, so the margin is shared across more blocks. That did not come from reading documentation: it came from measuring.

## What this repository does not claim

Honesty is part of the artifact, not a footnote:

- **It does not verify the GUI.** That a knob changes the audio without recompiling is a DAW check, with eyes and ears.
- **It does not build the packaged plugin.** There is no `.vst3` or `.au` here: that is a Projucer and a project, not this harness.
- **It does not reproduce a real host.** The harness *is* the host: it calls `prepareToPlay` once and `processBlock` N times, as the documentation describes, but it does not imitate the quirks of a particular DAW.
- **It does not measure the absolute performance of a machine**, but the proportion of the deadline consumed. The `deadline` percentages depend on hardware and serve for comparison, not as a universal figure.
- **CI has not run yet.** The workflow is written and builds on one machine; the first real run will be the one that confirms it.

## Why CMake and not the Projucer

Because the object of the verification is **the audio behaviour**, and the Projucer is a packaging tool. Adding the Projucer would have put a manual step — and a compiled binary — between the measurement and the result. With CMake the loop is `edit → build → measure` and can be automated end to end.

## License

Not decided yet. If you are going to use it, open an issue.
