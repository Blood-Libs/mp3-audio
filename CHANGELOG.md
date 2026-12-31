# Changelog

## `v0.1.0` — 2026-12-31

Initial pure-Blood (`v0.0.26`) release of `mp3_audio`:

- Zero-allocation MPEG-1/2/2.5 frame header parser (`FrameHeader`), ISO/IEC 11172-3 CRC-16
  (`0x8005` MSB-first) verifier (`verify_frame_crc`), ID3v2 synchsafe skip & ID3v1 tail
  detector, Xing/Info/LAME & Fraunhofer VBRI header parser (`parse_vbr_header`), `@derive(Copy)`
  frame iterator (`Mp3FrameIter`), and stream prober (`probe_mp3_stream`), proven under
  `@budget(max_heap_allocs: 0)`.
- Complete MPEG-1/2/2.5 Audio Layer III PCM decoder (`Mp3Decoder` with `decode_frame_into`,
  `decode_frame_planar_into`, `decode_frame`, `decode_all`, `reset`, and `set_verify_crc`):
  side information, 4 KiB bit reservoir, MPEG-1 (`scfsi`) and MPEG-2/2.5 (`LFS`/`LFS-IS`)
  scalefactors, all 34 ISO Huffman tables with preorder binary trees and compile-time 6-bit
  root acceleration, `POW43_LUT[1024]` + exact quarter-power IEEE-754 requantization,
  short-block reordering, M/S & Intensity Stereo, antialias butterflies, half-symmetric
  IMDCT-36 and ISO overlap-add IMDCT-12 (Long/Start/Short/Stop/Mixed blocks), Byeong Gi Lee
  32-point fast DCT-II in `f64`, and ring-buffered fused 512-tap Table B.3 polyphase synthesis.
- Spec-compliant Layer III frame, bit-reservoir, ID3v2/ID3v1, Xing/LAME, and VBRI synthesizer
  (`synth_writer.blood`) for round-trip verification and cross-decoder interoperability with
  `puremp3 0.1.0`.
- 31 unit, `@budget(max_heap_allocs: 0)`, `std.Tape` property, and zero-trap fuzz tests passing
  on BIR VM with `0` lint findings, `caps: []`, and `0 unsafe`.
