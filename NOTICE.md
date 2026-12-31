# Third-Party Notices & Attribution

`mp3_audio` (`Blood-Libs/mp3-audio`) is an independent, clean-room implementation
written in pure Blood (`v0.0.26`, `caps: []`, `0 unsafe`, zero external dependencies).

## Reference Implementations & Specifications Studied

1. **`Herschel/puremp3` (`puremp3 0.1.0`)**
   - Repository: `https://github.com/Herschel/puremp3`
   - Commit studied: `eeb913d6f61cd3ae77aa4d8cb38c6cb3f0f58602` (published `puremp3 0.1.0` crate)
   - License: MIT OR CC0-1.0
   - Author / Copyright: Mike Welsh (`<mwelsh@gmail.com>`)
2. **ISO/IEC 11172-3 (MPEG-1 Audio Layer III)**
   - Frame synchronization, header bitfields, CRC-16 (`0x8005` MSB-first), side information,
     bit reservoir, scalefactors (`scfsi`), Huffman tables B.7 (`0..=31` + `count1` A/B),
     requantization (`x^(4/3)`), short-block reordering, M/S and Intensity Stereo, antialias
     butterflies, hybrid IMDCT (36-point and 12-point with overlap-add), frequency inversion,
     and 32-subband polyphase synthesis filterbank (Table B.3 window `D[512]`).
3. **ISO/IEC 13818-3 (MPEG-2 Audio Layer III) & Fraunhofer MPEG-2.5 Extension**
   - Single-granule frames (576 samples/frame), low-frequency sampling rates (`8..24 kHz`),
     9-bit `scalefac_compress` LFS / LFS-IS scalefactor partitioning, and MPEG-2/2.5 intensity
     stereo ratio ladders.
4. **ID3v2 / ID3v1 & Xing / Info / LAME / VBRI VBR Metadata Conventions**
   - ID3v2 synchsafe 28-bit tag skip, ID3v1 128-byte `"TAG"` tail detection, Xing/Info frames,
     bytes, TOC, quality, LAME encoder delay/padding, and Fraunhofer VBRI header parsing.

No source code was copied verbatim from the reference repository; all Blood modules, fast
preorder Huffman trees with 6-bit root acceleration, Lee 32-point fast DCT-II polyphase
synthesis with ring-buffered windowing, quarter-power LUT requantization, and zero-allocation
iterators/decoders were authored from scratch for Blood `v0.0.26`.
