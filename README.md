# Decomp toolchains

Toolchain packs for the decompilation workspace: the exact compilers, headers, libraries and tools the original games were built with.
They are attached to this repository's releases, one zip per component. Nothing here is meant to be installed by hand.

`ws toolchain install` downloads the packs it needs from the release named in the toolkit, checks each zip against `SHA256SUMS`,
then checks every extracted file against the component manifest in `toolkit/toolchains/`. A file that doesn't match is refused.

| Pack | Contents |
|---|---|
| `vc5-rtm-compiler` | Visual C++ 5.0 compiler (RTM) |
| `vc5-headers` | Visual C++ 5.0 headers |
| `vc5-crt` | Visual C++ 5.0 runtime libraries and sources |
| `vc5-sp3-linker` | Visual C++ 5.0 SP3 linker (optional) |
| `vc6-compiler` | Visual C++ 6.0 compiler |
| `vc6-headers` | Visual C++ 6.0 headers |
| `vc6-build-tools` | Visual C++ 6.0 linker, librarian, nmake, resource tools |
| `vc6-sdk` | VC98 runtime, Win32 and DirectX link inputs |
| `vc6-rtm-compiler` | Visual C++ 6.0 compiler and linker, original release without a service pack |
| `vc6-rtm-headers` | Visual C++ 6.0 headers of the original release |
| `vc6-rtm-build-tools` | Librarian, nmake and resource tools of the original release, with the VC6 assembler |
| `vc6-rtm-sdk` | VC98 runtime and import libraries of the original release |
| `tasm-4.0` | Turbo Assembler 4.0 |
| `directx52-sdk` | DirectX 5.2 import libraries, `dxguid.lib` and headers |
| `directx61-dxguid` | DirectX 6.1 `dxguid.lib` |
| `diffzilla` | The diffzilla comparison tool |
| `diffzilla-mcp-venv` | Python 3.13 packages for the diffzilla MCP adapter |
| `psx-probe` | GCC 2.8.1 for PlayStation, maspsx and GNU as, for the Dune 2000 comparisons (optional) |
