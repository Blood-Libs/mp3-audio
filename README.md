# `mp3_audio` — Pure Blood ISO/IEC 11172-3 & 13818-3 MP3 Audio Decoder

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/mp3-audio@v0.1.0 --name mp3_audio` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## License

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream and
ISO/IEC specification credits.
