# G'day, Kia Ora

I'm Zane, from NZ. I like me a cuppa tea and a splash of assembler. I usually dabble with computers several years older than me and occasionally I produce something quite useful. I've been a collector of older manuals since 2021, I've even gotten a few of them scanned too, and it's how I got into low level programming.

Everything is built from primary sources, original manuals, and the occasional declassified document.

The full list of projects, and the write ups explaining them, lives at [zanehambly.com](https://zanehambly.com). This page is the short version.

I like to be as transparent as possible in how I work. If you'd like to see my notes, assembly dumps and a mishmash of human and generated tests feel free to visit [bits and bobs](https://github.com/Zaneham/bits-and-bobs).

---

## Upstream Contributions

Everything I've sent upstream is [in one search](https://github.com/search?q=author%3AZaneham+is%3Apr+-user%3AZaneham&type=pullrequests&s=created&o=desc).

- **[OCaml](https://github.com/ocaml/ocaml/pulls?q=is%3Apr+author%3AZaneham)** - Native code compiler backend. Atomics across all five architectures, square root, fused multiply-add, rounding and bit counting as single instructions, and bulk operations on float arrays
- **[LLVM](https://github.com/llvm/llvm-project/pulls?q=is%3Apr+author%3AZaneham)** - X86 backend and MC layer, mostly the Intel syntax matcher and the encoder. Also, HLASM too!
- **[LFortran](https://github.com/lfortran/lfortran/pulls?q=is%3Apr+author%3AZaneham)** - Legacy F77 intrinsics and GPU offloading for `do concurrent`
- **[Solo5](https://github.com/Solo5/solo5/pulls?q=is%3Apr+author%3AZaneham)** - riscv64 support for the spt target
- **[z390](https://github.com/z390development/z390/pulls?q=is%3Apr+author%3AZaneham)** - Core contributor to the IBM mainframe assembler/emulator, including COBOL macros, VSAM enhancements, and NIST test suite work

---

## Key Projects

**[Booth](https://github.com/Zaneham/Booth)** - GPU compiler. CUDA, HIP and Triton in, AMD, NVIDIA, Tenstorrent and plain CPUs out, so GPU code runs on machines with no GPU. Zero LLVM, binary is `kath`, after Kathleen Booth

**[Takahe](https://github.com/Zaneham/Takahe)** - Digital synthesis tool. SystemVerilog, VHDL and ABEL-HDL down to gates on four open PDKs and the 74LS series, where area is counted in packages rather than micrometres

**[Voyager FDS](https://github.com/Zaneham/voyager-fds-emulator)** - Emulator for the computer that's leaving the solar system, built from documentation tracked down at Wichita State University, since the machine itself is 24 billion kilometres away and cannot be consulted. Also synthesised to SKY130 in 58 cells

**[Moa](https://github.com/Zaneham/Moa)** - Monte Carlo neutron transport. I'm not an actual nuclear scientist, I just read the papers and there was enough example code lying around. Validated on the Godiva, Jezebel and Flattop benchmarks anyway

**[Halmat](https://github.com/Zaneham/Halmat)** - A reconstructed spec of the intermediate language every line of Shuttle flight software passed through. Nobody documented it, so the grammar is a hypothesis and Menhir is the interrogator

**[Reeve](https://github.com/Zaneham/reeve)** - Slatec and some LAPACK for good measure in OCaml ported from the original Fortran. Validated against it too because my brain doesn't work when a bessel function looks at me funny

---

Based in New Zealand, GMT+12/13

**zanehambly@gmail.com**

My profile picture for the next wee while is a lovely black bear cub caught on a trail cam!

---

<p align="center">
  <img src="images/four48.jpg" alt="Four 48 Motorcycle Club badge, drawn with fern wings" width="200">
  <img src="images/grandtour.jpg" alt="Grand Tour NZ 2021 patch" width="200">
  <img src="images/rangitoto.png" alt="Pen sketch of Rangitoto Island from across the harbour" width="200">
  <img src="images/desk.jpg" alt="Sketch of a desk with dual monitors, headphones, and a mug" width="200">
</p>
<p align="center">
  <img src="images/voyager-spacecraft.png" alt="Line drawing of the Voyager spacecraft" width="200">
  <img src="images/voyager-fds-layout.png" alt="Voyager flight data subsystem chip layout" width="200">
  <img src="images/space-shuttle.png" alt="Pen and ink drawing of the Space Shuttle" width="200">
  <img src="images/moa.png" alt="Moa logo" width="200">
</p>

<p align="center"><sub>Some images from the files</sub></p>
