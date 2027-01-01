# `mp3_audio` — Pure Blood ISO/IEC 11172-3 & 13818-3 MP3 Audio Decoder

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/mp3-audio/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/mp3-audio/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/mp3-audio@v0.1.0 --name mp3_audio`
> **Docs & Benchmarks:** [blood-libs.github.io/mp3-audio/](https://blood-libs.github.io/mp3-audio/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 10.135 ms | 16.081 ms | **Blood 1.59× faster** |
| WASM32 `Oz` gz | 22.9 KiB | 32.8 KiB | -30% |
| Native ELF / RSS | 245.7 KiB / 1912 KiB | 376.7 KiB / 2936 KiB | -35% ELF |
| LLVM Tests | 31/31 passed (0.90s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation-per-frame **ISO/IEC 11172-3 (MPEG-1 Audio Layer III)** and
**ISO/IEC 13818-3 (MPEG-2 / MPEG-2.5 Audio Layer III)** frame parser, stream prober,
bit-reservoir manager, and complete PCM audio decoder in pure **Blood `v0.0.26`**, inspired
by `Herschel/puremp3` (`puremp3 0.1.0`).

## Features

- **Zero-Alloc Frame Sync, Header, Tags & VBR Probing (`header.blood`):**
  - Full 4-byte header decoding across **MPEG-1, MPEG-2, and MPEG-2.5** and **Layers I, II, III**
    (all standardized sample rates `8000..48000 Hz`, bitrates `8..320 kbps`, padding, private,
    channel modes `Stereo`/`JointStereo`/`DualChannel`/`Mono`, M/S & Intensity mode extensions,
    copyright, original, emphasis, exact `frame_size_bytes` & `samples_per_frame`).
  - Optional strict **ISO/IEC 11172-3 CRC-16 (`0x8005` MSB-first)** verification on protected
    frames (`verify_frame_crc`, `Mp3Decoder.set_verify_crc`).
  - Safe **ID3v2** skip (synchsafe 28-bit size, stacked tags, ID3v2.4 footer flag) and **ID3v1**
    128-byte `"TAG"` trailer detection (`parse_id3v2_header`, `skip_id3v2`, `has_id3v1_tail`,
    `audio_byte_range`).
  - **Xing / Info (+ LAME encoder delay & padding + 100-byte TOC)** and **Fraunhofer VBRI** VBR
    header parsing (`parse_vbr_header`, `read_xing_toc_entry`).
  - `@derive(Copy)` zero-allocation `Mp3FrameIter` and `probe_mp3_stream(data)` (exact frame
    count, total samples, duration in ms, CBR vs VBR, average/min/max bitrate) — proven at
    **`@budget(max_heap_allocs: 0)`**.
- **Complete MPEG-1/2/2.5 Layer III Audio Decoder (`tables.blood`, `huffman.blood`, `imdct.blood`, `decoder.blood`):**
  - Side Information parsing (17B/32B MPEG-1, 9B/17B MPEG-2/2.5), 4 KiB reusable bit reservoir
    (`main_data_begin`), MPEG-1 `scfsi` granule reuse, and MPEG-2/2.5 LFS / LFS-IS scalefactors.
  - Fast 64-bit MSB `BitReader` and all **34 ISO/IEC 11172-3 Huffman tables** (`0..=31`
    `big_values` with `linbits` escapes + `count1` quad Tables A & B) encoded as branchless
    preorder binary trees with compile-time **6-bit root LUT acceleration**.
  - LUT-accelerated requantization (`POW43_LUT[1024]` + exact quarter-power IEEE-754
    `exp2_quarter` hoisted once per scale-factor band), short-block reordering, **Mid-Side (M/S)**
    and **MPEG-1 / MPEG-2 / MPEG-2.5 Intensity Stereo**, antialias butterflies, hybrid IMDCT
    (half-symmetric 36-point Long/Start/Stop + ISO overlap-add 12-point Short + Mixed blocks +
    zero-subband fast path + frequency inversion), and **Byeong Gi Lee 32-point fast DCT-II**
    (in `f64` for `<= 1 ULP` `f32` precision) with a 1024-float ring buffer and fused single-pass
    ISO Table B.3 `SYNTH_WINDOW[512]` polyphase synthesis.
  - Reusable `Mp3Decoder` with `decode_frame_into` (interleaved `f32` PCM) and
    `decode_frame_planar_into` (planar L/R `f32` PCM) executing **zero heap allocations per
    frame** after initialization — proven at **`@budget(max_heap_allocs: 0)`**.
- **Spec-Compliant MP3 Frame Synthesizer (`synth_writer.blood`):**
  - Builds valid ISO/IEC 11172-3 / 13818-3 Layer III frames (with Huffman encoding, optional
    CRC-16, bit reservoir pairs, ID3v2/ID3v1 tags, Xing/LAME, and VBRI frames) readable by both
    `mp3_audio` and `puremp3 0.1.0`.

## Parity & Coverage vs `puremp3 0.1.0`

| Feature | `puremp3 0.1.0` (Rust) | `mp3_audio v0.1.0` (Blood) |
|---|---|---|
| MPEG-1 / 2 / 2.5 Layer III decoding | Yes | Yes |
| Layer I / II header parsing | Header parsed (decode unsupported) | Header parsed (decode returns `UnsupportedLayer`) |
| ID3v2 skip & ID3v1 tail detection | Scans past byte-by-byte | Dedicated synchsafe ID3v2 + ID3v1 range parser |
| Xing / Info / LAME & VBRI probe | No | Yes (`parse_vbr_header`, `probe_mp3_stream`) |
| CRC-16 (`0x8005`) verification | Skips CRC bytes | Full table-driven verification (opt-in on decoder) |
| Bit reservoir (`main_data_begin`) | Yes (4 KiB buffer) | Yes (4 KiB reusable buffer) |
| MPEG-1 `scfsi` granule-0 -> granule-1 copy | Upstream copies gr1 into gr0 | Spec-compliant ISO 11172-3 copy gr0 -> gr1 |
| Short-block IMDCT-12 overlap-add | Upstream overwrites (`=`) | Spec-compliant ISO 11172-3 overlap-add (`+=`) |
| Mixed blocks (`mixed_block_flag`) | Upstream assertion panic | Spec-compliant (2 long + 30 short subbands) |
| Intensity stereo scalefactors | Upstream reads ch0 | Spec-compliant ISO 11172-3/13818-3 ch1 positions |
| MPEG-2 / 2.5 scale-factor bands | MPEG-2 reuses MPEG-1 table | Exact ISO 13818-3 SFB tables |
| Free-format bitrate | Unsupported | Unsupported (`UnsupportedFreeBitrate`) |
| Zero heap allocs per decoded frame | Stack-based | Proven `@budget(max_heap_allocs: 0)` |

## Purity & Portability

- `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only).
- Runs identically on Native LLVM x86_64, Blood BIR VM, and freestanding
  `wasm32-unknown-unknown` (**0 host imports**).

## Installation

Add `mp3_audio` to your `package.blood`:

```blood
Package {
    name: "my_player"
    src: "."
    deps: [
        Dep { name: "mp3_audio", git: "https://github.com/Blood-Libs/mp3-audio", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

```blood
// 1. Zero-allocation stream probe (ID3v2, Xing/LAME/VBRI, duration, CBR vs VBR)
let info: mp3_audio.Mp3StreamInfo = mp3_audio.probe_mp3_stream(mp3_bytes)?

// 2. Reusable zero-alloc-per-frame PCM decoding loop
let dec: mp3_audio.Mp3Decoder = mp3_audio.Mp3Decoder.new()
let pcm: [f32; 2304] = [0.0f32; 2304]
let it: mp3_audio.Mp3FrameIter = mp3_audio.Mp3FrameIter.new(mp3_bytes)
loop {
    let .Some(frame) = it.next() else { break }
    let decoded: mp3_audio.DecodedFrame = dec.decode_frame_into(frame.bytes, mut pcm)?
    // Interleaved f32 PCM lives in pcm[0..decoded.pcm_len]
    let _ = (info.duration_ms, decoded.sample_rate_hz, decoded.channels)
}
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `puremp3` 0.1.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`1135606126885649014`), ABBA interleaving, and `5×` liveness gates. Full harness and all 228 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 221-mp3-audio Benchmark Workload (MPEG-1 Layer III `.mp3` Full PCM Audio Decoding)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 10.135 ms/call | 16.081 ms/call | **Blood 1.59× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1912 KiB | 2936 KiB | -35% |
| **Native ELF binary** (stripped release) | 245.7 KiB | 376.7 KiB | -35% |
| **Release build time** (cold) | 2.8s | 3.6s | 1.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 15.062 ms/call | 23.505 ms/call | **Blood 1.56× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 79.5 KiB / **32.5 KiB** | 100.4 KiB / 39.1 KiB | -17% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 43.4 KiB / **22.9 KiB** | 76.2 KiB / 32.8 KiB | -30% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=31 executed=31 passed=31 failed=0 skipped=0 refused=0` (0.90s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.59× faster natively** (`10.135 ms` vs `16.081 ms`) and **Blood is 1.56× faster in WASM32** (-30% `Oz` gz), with `0 unsafe`, `caps: []`, -35% native ELF, and -35% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream and
ISO/IEC specification credits.
