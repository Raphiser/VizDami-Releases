# VizDami 외부 구성요소와 라이선스

이 문서는 Apple Silicon Mac과 Windows x64 대상의 의존성 목록이다. [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)에 패키지가 제공하는 고지문, 글꼴 라이선스, 일부 상위 저장소의 고지문과 MPL 적용 소스를 수록했다. 같은 내용은 한 번만 싣고 해당 패키지와 파일명을 함께 표시했다.

## 네이티브 라이브러리와 배포 도구

| 구성요소 | 포함 방식과 확인 사항 |
|---|---|
| [DuckDB 2.0.1](https://github.com/duckdb/duckdb/blob/v2.0.1/LICENSE) | MIT. `libduckdb-sys 1.20001.0`의 릴리스 고정값에 따라 Mac은 `libduckdb.dylib`, Windows는 `duckdb.dll`을 포함한다. [DuckDB 내장 구성요소의 고지](notices/DUCKDB.txt)와 아래 Rust 바인딩 목록을 함께 확인한다. |
| [SQLite 3.50.2](https://www.sqlite.org/copyright.html) | SQLite 원본은 퍼블릭 도메인으로 제공된다. `libsqlite3-sys`의 SQLite 소스를 컴파일해 프로젝트 저장에 사용한다. |
| [Microsoft Visual C++ 런타임](https://learn.microsoft.com/en-us/cpp/windows/deployment-in-visual-cpp) | 0.7.2부터 Windows x64 실행 파일에 릴리즈용 C 런타임을 정적으로 연결한다. Visual C++ 재배포 패키지와 별도 런타임 DLL을 동봉하거나 다운로드하지 않는다. 이 앱에 포함된 런타임의 수정 사항은 새 빌드로 제공한다. |
| [Inno Setup](https://jrsoftware.org/files/is/license.txt) | Windows 설치 파일 생성에 사용한다. [제작자와 사용 조건](notices/INNO.txt)을 확인할 수 있다. 제작사는 [상업용 사용자의 구매를 요청](https://jrsoftware.org/inno-setup/purchase)하고 있다. |
| [option-ext 0.2.0](https://crates.io/api/v1/crates/option-ext/0.2.0/download) | MPL-2.0. 위 링크에서 원본 패키지를 받을 수 있다. 폐쇄망에서도 읽을 수 있도록 고지문 파일에 해당 패키지의 원본 매니페스트와 Rust 소스를 포함했다. [MPL 안내](https://www.mozilla.org/en-US/MPL/2.0/FAQ/) |

## Rust 표준 라이브러리

[컴파일러의 표준 라이브러리 고지](notices/RUST.txt)는 빌드에 사용한 버전의 Rust 배포본에서 가져왔다. Cargo 패키지별 고지와 함께 제공한다.

## 글꼴

기본 글꼴 네 종은 `epaint_default_fonts 0.31.1`을 통해 실행 파일에 포함한다. 글꼴별 상세 조건은 고지문에서 아래 파일명으로 찾을 수 있다.

| 글꼴 | 라이선스 | 패키지 내 원문 |
|---|---|---|
| Hack Regular | MIT, Bitstream Vera, DejaVu 퍼블릭 도메인 기여분 | `fonts/Hack-Regular.txt` |
| Noto Emoji Regular | SIL Open Font License 1.1 | `fonts/OFL.txt` |
| Ubuntu Light | Ubuntu Font Licence 1.0 | `fonts/UFL.txt` |
| emoji-icon-font | MIT | `fonts/emoji-icon-font-mit-license.txt` |

한글은 macOS의 Apple SD Gothic Neo 또는 Windows의 맑은 고딕을 설치된 운영체제에서 읽는다. 시스템 글꼴 파일은 패키지에 복사하지 않는다. 대체 폰트를 번들로 넣을 때는 해당 파일의 배포 권한과 고지문을 별도로 확인한다.

## 배포 시 확인 사항

- 아래 표는 `cargo metadata`가 각 대상에서 해석한 전체 패키지를 표시한다. 빌드 도구, 플랫폼 조건과 선택 기능에 따른 간접 의존성이 포함될 수 있다. 최종 앱에 실제로 링크하거나 복사한 항목은 각 환경의 빌드 로그와 배포물에서 대조한다.
- 라이선스 식은 Cargo 매니페스트 표기를 유지한다. 개별 패키지 사이트에는 원본 소스 링크가 있다. 패키지에 고지문이 빠져 있거나 소스 파일에만 별도 조건이 있으면 상위 저장소와 비교한다. DuckDB 내장 구성요소와 플랫폼 SDK에 적용되는 조건도 배포 전에 확인한다.
- LICENSE, 두 고지 파일과 notices 폴더를 설치 파일, 포터블 ZIP과 Mac 앱에 포함한다. 의존성 변경 시 수동으로 관리하는 이 안내와 고지문 상단을 검토하고, 특히 DuckDB 릴리스·새 글꼴·런타임 DLL 변경 여부를 확인한다.

## 재생성

개발 환경에서 Python 3.11 이상과 Cargo를 사용한다. 앱 실행에는 Python이 필요 없다. 두 대상의 패키지를 Cargo 캐시에 준비한 뒤 다음 명령을 실행한다.

```sh
python3 scripts/licenses.py
python3 scripts/licenses.py --check
```

스크립트는 잠금 파일을 유지하며 오프라인으로 동작한다. 캐시에 누락된 패키지가 있으면 네트워크가 가능한 개발 환경에서 해당 대상의 메타데이터를 먼저 준비한다.

```sh
cargo metadata --locked --filter-platform aarch64-apple-darwin --format-version 1
cargo metadata --locked --filter-platform x86_64-pc-windows-msvc --format-version 1
```

<!-- generated Cargo inventory -->

## Rust 패키지

macOS 356개, Windows 345개이며 중복을 제외한 이름·버전 조합은 387개다.

| 패키지 | 버전 | 대상 | 라이선스 식 |
|---|---|---|---|
| [ab_glyph](https://crates.io/crates/ab_glyph/0.2.33) | 0.2.33 | macOS, Windows | `Apache-2.0` |
| [ab_glyph_rasterizer](https://crates.io/crates/ab_glyph_rasterizer/0.1.10) | 0.1.10 | macOS, Windows | `Apache-2.0` |
| [adler2](https://crates.io/crates/adler2/2.0.1) | 2.0.1 | macOS, Windows | `0BSD OR MIT OR Apache-2.0` |
| [ahash](https://crates.io/crates/ahash/0.8.17) | 0.8.17 | macOS, Windows | `MIT OR Apache-2.0` |
| [aho-corasick](https://crates.io/crates/aho-corasick/1.1.5) | 1.1.5 | macOS, Windows | `Unlicense OR MIT` |
| [anyhow](https://crates.io/crates/anyhow/1.0.105) | 1.0.105 | macOS, Windows | `MIT OR Apache-2.0` |
| [arboard](https://crates.io/crates/arboard/3.7.0) | 3.7.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [arrayvec](https://crates.io/crates/arrayvec/0.7.9) | 0.7.9 | macOS, Windows | `MIT OR Apache-2.0` |
| [arrow](https://crates.io/crates/arrow/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0` |
| [arrow-arith](https://crates.io/crates/arrow-arith/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0` |
| [arrow-array](https://crates.io/crates/arrow-array/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0 AND MIT` |
| [arrow-buffer](https://crates.io/crates/arrow-buffer/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0` |
| [arrow-cast](https://crates.io/crates/arrow-cast/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0` |
| [arrow-cmp](https://crates.io/crates/arrow-cmp/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0` |
| [arrow-data](https://crates.io/crates/arrow-data/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0` |
| [arrow-ord](https://crates.io/crates/arrow-ord/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0` |
| [arrow-row](https://crates.io/crates/arrow-row/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0` |
| [arrow-schema](https://crates.io/crates/arrow-schema/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0` |
| [arrow-select](https://crates.io/crates/arrow-select/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0` |
| [arrow-string](https://crates.io/crates/arrow-string/60.2.0) | 60.2.0 | macOS, Windows | `Apache-2.0` |
| [ash](https://crates.io/crates/ash/0.38.0+1.3.281) | 0.38.0+1.3.281 | macOS, Windows | `MIT OR Apache-2.0` |
| [async-trait](https://crates.io/crates/async-trait/0.1.92) | 0.1.92 | macOS, Windows | `MIT OR Apache-2.0` |
| [atoi](https://crates.io/crates/atoi/3.1.1) | 3.1.1 | macOS, Windows | `MIT` |
| [atoi_simd](https://crates.io/crates/atoi_simd/0.16.1) | 0.16.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [autocfg](https://crates.io/crates/autocfg/1.5.2) | 1.5.2 | macOS, Windows | `Apache-2.0 OR MIT` |
| [aws-lc-rs](https://crates.io/crates/aws-lc-rs/1.20.0) | 1.20.0 | macOS, Windows | `ISC AND (Apache-2.0 OR ISC)` |
| [aws-lc-sys](https://crates.io/crates/aws-lc-sys/0.48.0) | 0.48.0 | macOS, Windows | `ISC AND (Apache-2.0 OR ISC) AND Apache-2.0 AND MIT AND BSD-3-Clause AND (Apache-2.0 OR ISC OR MIT) AND (Apache-2.0 OR ISC OR MIT-0)` |
| [base64](https://crates.io/crates/base64/0.22.1) | 0.22.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [base64](https://crates.io/crates/base64/0.23.1) | 0.23.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [bit-set](https://crates.io/crates/bit-set/0.8.0) | 0.8.0 | macOS, Windows | `Apache-2.0 OR MIT` |
| [bit-vec](https://crates.io/crates/bit-vec/0.8.0) | 0.8.0 | macOS, Windows | `Apache-2.0 OR MIT` |
| [bitflags](https://crates.io/crates/bitflags/1.3.2) | 1.3.2 | macOS | `MIT/Apache-2.0` |
| [bitflags](https://crates.io/crates/bitflags/2.13.2) | 2.13.2 | macOS, Windows | `MIT OR Apache-2.0` |
| [blake3](https://crates.io/crates/blake3/1.8.9) | 1.8.9 | macOS, Windows | `CC0-1.0 OR Apache-2.0 OR Apache-2.0 WITH LLVM-exception` |
| [block](https://crates.io/crates/block/0.1.6) | 0.1.6 | macOS | `MIT` |
| [block-buffer](https://crates.io/crates/block-buffer/0.12.3) | 0.12.3 | macOS, Windows | `MIT OR Apache-2.0` |
| [block2](https://crates.io/crates/block2/0.5.1) | 0.5.1 | macOS | `MIT` |
| [block2](https://crates.io/crates/block2/0.6.2) | 0.6.2 | macOS | `MIT` |
| [bumpalo](https://crates.io/crates/bumpalo/3.20.4) | 3.20.4 | macOS, Windows | `MIT OR Apache-2.0` |
| [bytemuck](https://crates.io/crates/bytemuck/1.25.2) | 1.25.2 | macOS, Windows | `Zlib OR Apache-2.0 OR MIT` |
| [bytemuck_derive](https://crates.io/crates/bytemuck_derive/1.12.1) | 1.12.1 | macOS, Windows | `Zlib OR Apache-2.0 OR MIT` |
| [byteorder](https://crates.io/crates/byteorder/1.5.1) | 1.5.1 | macOS, Windows | `Unlicense OR MIT` |
| [byteorder-lite](https://crates.io/crates/byteorder-lite/0.1.0) | 0.1.0 | macOS, Windows | `Unlicense OR MIT` |
| [bytes](https://crates.io/crates/bytes/1.12.2) | 1.12.2 | macOS, Windows | `MIT` |
| [calamine](https://crates.io/crates/calamine/0.31.0) | 0.31.0 | macOS, Windows | `MIT` |
| [cast](https://crates.io/crates/cast/0.3.0) | 0.3.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [cc](https://crates.io/crates/cc/1.15.0) | 1.15.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [cfg-if](https://crates.io/crates/cfg-if/1.0.5) | 1.0.5 | macOS, Windows | `MIT OR Apache-2.0` |
| [cfg_aliases](https://crates.io/crates/cfg_aliases/0.2.2) | 0.2.2 | macOS, Windows | `MIT` |
| [cgl](https://crates.io/crates/cgl/0.3.2) | 0.3.2 | macOS | `MIT / Apache-2.0` |
| [chacha20](https://crates.io/crates/chacha20/0.10.2) | 0.10.2 | macOS, Windows | `MIT OR Apache-2.0` |
| [chrono](https://crates.io/crates/chrono/0.4.46) | 0.4.46 | macOS, Windows | `MIT OR Apache-2.0` |
| [clipboard-win](https://crates.io/crates/clipboard-win/5.5.0) | 5.5.0 | Windows | `BSL-1.0` |
| [cmake](https://crates.io/crates/cmake/0.1.58) | 0.1.58 | macOS, Windows | `MIT OR Apache-2.0` |
| [cmov](https://crates.io/crates/cmov/0.5.4) | 0.5.4 | macOS, Windows | `Apache-2.0 OR MIT` |
| [codepage](https://crates.io/crates/codepage/0.1.3) | 0.1.3 | macOS, Windows | `Apache-2.0 OR MIT` |
| [codespan-reporting](https://crates.io/crates/codespan-reporting/0.11.1) | 0.11.1 | macOS, Windows | `Apache-2.0` |
| [comfy-table](https://crates.io/crates/comfy-table/8.0.1) | 8.0.1 | macOS, Windows | `MIT` |
| [const-oid](https://crates.io/crates/const-oid/0.10.3) | 0.10.3 | macOS, Windows | `Apache-2.0 OR MIT` |
| [const-random](https://crates.io/crates/const-random/0.1.20) | 0.1.20 | macOS, Windows | `MIT OR Apache-2.0` |
| [const-random-macro](https://crates.io/crates/const-random-macro/0.1.18) | 0.1.18 | macOS, Windows | `MIT OR Apache-2.0` |
| [constant_time_eq](https://crates.io/crates/constant_time_eq/0.6.2) | 0.6.2 | macOS, Windows | `CC0-1.0 OR MIT-0 OR Apache-2.0` |
| [core-foundation](https://crates.io/crates/core-foundation/0.10.1) | 0.10.1 | macOS | `MIT OR Apache-2.0` |
| [core-foundation](https://crates.io/crates/core-foundation/0.9.4) | 0.9.4 | macOS | `MIT OR Apache-2.0` |
| [core-foundation-sys](https://crates.io/crates/core-foundation-sys/0.8.7) | 0.8.7 | macOS | `MIT OR Apache-2.0` |
| [core-graphics](https://crates.io/crates/core-graphics/0.23.2) | 0.23.2 | macOS | `MIT OR Apache-2.0` |
| [core-graphics-types](https://crates.io/crates/core-graphics-types/0.1.3) | 0.1.3 | macOS | `MIT OR Apache-2.0` |
| [core_detect](https://crates.io/crates/core_detect/1.0.0) | 1.0.0 | Windows | `MIT/Apache-2.0` |
| [cpufeatures](https://crates.io/crates/cpufeatures/0.3.2) | 0.3.2 | macOS, Windows | `MIT OR Apache-2.0` |
| [crc32fast](https://crates.io/crates/crc32fast/1.5.6) | 1.5.6 | macOS, Windows | `MIT OR Apache-2.0` |
| [crossbeam-deque](https://crates.io/crates/crossbeam-deque/0.8.8) | 0.8.8 | macOS, Windows | `MIT OR Apache-2.0` |
| [crossbeam-epoch](https://crates.io/crates/crossbeam-epoch/0.9.21) | 0.9.21 | macOS, Windows | `MIT OR Apache-2.0` |
| [crossbeam-utils](https://crates.io/crates/crossbeam-utils/0.8.23) | 0.8.23 | macOS, Windows | `MIT OR Apache-2.0` |
| [crunchy](https://crates.io/crates/crunchy/0.2.4) | 0.2.4 | macOS, Windows | `MIT` |
| [crypto-common](https://crates.io/crates/crypto-common/0.2.2) | 0.2.2 | macOS, Windows | `MIT OR Apache-2.0` |
| [csv](https://crates.io/crates/csv/1.4.0) | 1.4.0 | macOS, Windows | `Unlicense/MIT` |
| [csv-core](https://crates.io/crates/csv-core/0.1.13) | 0.1.13 | macOS, Windows | `Unlicense/MIT` |
| [ctutils](https://crates.io/crates/ctutils/0.4.9) | 0.4.9 | macOS, Windows | `Apache-2.0 OR MIT` |
| [cursor-icon](https://crates.io/crates/cursor-icon/1.2.0) | 1.2.0 | macOS, Windows | `MIT OR Apache-2.0 OR Zlib` |
| [debug_unsafe](https://crates.io/crates/debug_unsafe/0.1.4) | 0.1.4 | macOS, Windows | `MIT OR Apache-2.0` |
| [digest](https://crates.io/crates/digest/0.11.3) | 0.11.3 | macOS, Windows | `MIT OR Apache-2.0` |
| [directories](https://crates.io/crates/directories/6.0.0) | 6.0.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [dirs-sys](https://crates.io/crates/dirs-sys/0.5.0) | 0.5.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [dispatch](https://crates.io/crates/dispatch/0.2.0) | 0.2.0 | macOS | `MIT` |
| [dispatch2](https://crates.io/crates/dispatch2/0.3.1) | 0.3.1 | macOS | `Zlib OR Apache-2.0 OR MIT` |
| [displaydoc](https://crates.io/crates/displaydoc/0.2.7) | 0.2.7 | macOS, Windows | `MIT OR Apache-2.0` |
| [document-features](https://crates.io/crates/document-features/0.2.12) | 0.2.12 | macOS, Windows | `MIT OR Apache-2.0` |
| [dpi](https://crates.io/crates/dpi/0.1.2) | 0.1.2 | macOS, Windows | `Apache-2.0 AND MIT` |
| [duckdb](https://crates.io/crates/duckdb/1.20001.0) | 1.20001.0 | macOS, Windows | `MIT` |
| [dunce](https://crates.io/crates/dunce/1.0.5) | 1.0.5 | macOS, Windows | `CC0-1.0 OR MIT-0 OR Apache-2.0` |
| [ecolor](https://crates.io/crates/ecolor/0.31.1) | 0.31.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [eframe](https://crates.io/crates/eframe/0.31.1) | 0.31.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [egui](https://crates.io/crates/egui/0.31.1) | 0.31.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [egui-wgpu](https://crates.io/crates/egui-wgpu/0.31.1) | 0.31.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [egui-winit](https://crates.io/crates/egui-winit/0.31.1) | 0.31.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [egui_glow](https://crates.io/crates/egui_glow/0.31.1) | 0.31.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [either](https://crates.io/crates/either/1.19.0) | 1.19.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [emath](https://crates.io/crates/emath/0.31.1) | 0.31.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [encoding_rs](https://crates.io/crates/encoding_rs/0.8.44) | 0.8.44 | macOS, Windows | `(Apache-2.0 OR MIT) AND BSD-3-Clause` |
| [epaint](https://crates.io/crates/epaint/0.31.1) | 0.31.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [epaint_default_fonts](https://crates.io/crates/epaint_default_fonts/0.31.1) | 0.31.1 | macOS, Windows | `(MIT OR Apache-2.0) AND OFL-1.1 AND Ubuntu-font-1.0` |
| [equivalent](https://crates.io/crates/equivalent/1.0.3) | 1.0.3 | macOS, Windows | `Apache-2.0 OR MIT` |
| [errno](https://crates.io/crates/errno/0.3.15) | 0.3.15 | macOS | `MIT OR Apache-2.0` |
| [error-code](https://crates.io/crates/error-code/3.4.0) | 3.4.0 | Windows | `BSL-1.0` |
| [fallible-iterator](https://crates.io/crates/fallible-iterator/0.2.0) | 0.2.0 | macOS, Windows | `MIT/Apache-2.0` |
| [fallible-iterator](https://crates.io/crates/fallible-iterator/0.3.0) | 0.3.0 | macOS, Windows | `MIT/Apache-2.0` |
| [fallible-streaming-iterator](https://crates.io/crates/fallible-streaming-iterator/0.1.9) | 0.1.9 | macOS, Windows | `MIT/Apache-2.0` |
| [fast-float2](https://crates.io/crates/fast-float2/0.2.4) | 0.2.4 | macOS, Windows | `MIT OR Apache-2.0` |
| [fastrand](https://crates.io/crates/fastrand/2.5.0) | 2.5.0 | macOS, Windows | `Apache-2.0 OR MIT` |
| [fax](https://crates.io/crates/fax/0.2.7) | 0.2.7 | macOS, Windows | `MIT` |
| [fdeflate](https://crates.io/crates/fdeflate/0.3.7) | 0.3.7 | macOS, Windows | `MIT OR Apache-2.0` |
| [filetime](https://crates.io/crates/filetime/0.2.30) | 0.2.30 | macOS, Windows | `MIT/Apache-2.0` |
| [find-msvc-tools](https://crates.io/crates/find-msvc-tools/0.1.18) | 0.1.18 | macOS, Windows | `MIT OR Apache-2.0` |
| [flate2](https://crates.io/crates/flate2/1.1.11) | 1.1.11 | macOS, Windows | `MIT OR Apache-2.0` |
| [foldhash](https://crates.io/crates/foldhash/0.1.5) | 0.1.5 | macOS, Windows | `Zlib` |
| [foreign-types](https://crates.io/crates/foreign-types/0.5.0) | 0.5.0 | macOS | `MIT/Apache-2.0` |
| [foreign-types-macros](https://crates.io/crates/foreign-types-macros/0.2.4) | 0.2.4 | macOS | `MIT/Apache-2.0` |
| [foreign-types-shared](https://crates.io/crates/foreign-types-shared/0.3.1) | 0.3.1 | macOS | `MIT/Apache-2.0` |
| [form_urlencoded](https://crates.io/crates/form_urlencoded/1.2.3) | 1.2.3 | macOS, Windows | `MIT OR Apache-2.0` |
| [fs2](https://crates.io/crates/fs2/0.4.3) | 0.4.3 | macOS, Windows | `MIT/Apache-2.0` |
| [futures-channel](https://crates.io/crates/futures-channel/0.3.34) | 0.3.34 | macOS, Windows | `MIT OR Apache-2.0` |
| [futures-core](https://crates.io/crates/futures-core/0.3.34) | 0.3.34 | macOS, Windows | `MIT OR Apache-2.0` |
| [futures-io](https://crates.io/crates/futures-io/0.3.34) | 0.3.34 | macOS, Windows | `MIT OR Apache-2.0` |
| [futures-macro](https://crates.io/crates/futures-macro/0.3.34) | 0.3.34 | macOS, Windows | `MIT OR Apache-2.0` |
| [futures-sink](https://crates.io/crates/futures-sink/0.3.34) | 0.3.34 | macOS, Windows | `MIT OR Apache-2.0` |
| [futures-task](https://crates.io/crates/futures-task/0.3.34) | 0.3.34 | macOS, Windows | `MIT OR Apache-2.0` |
| [futures-util](https://crates.io/crates/futures-util/0.3.34) | 0.3.34 | macOS, Windows | `MIT OR Apache-2.0` |
| [getrandom](https://crates.io/crates/getrandom/0.2.17) | 0.2.17 | macOS, Windows | `MIT OR Apache-2.0` |
| [getrandom](https://crates.io/crates/getrandom/0.4.4) | 0.4.4 | macOS, Windows | `MIT OR Apache-2.0` |
| [gl_generator](https://crates.io/crates/gl_generator/0.14.0) | 0.14.0 | Windows | `Apache-2.0` |
| [glow](https://crates.io/crates/glow/0.16.0) | 0.16.0 | macOS, Windows | `MIT OR Apache-2.0 OR Zlib` |
| [glutin](https://crates.io/crates/glutin/0.32.3) | 0.32.3 | macOS, Windows | `Apache-2.0` |
| [glutin-winit](https://crates.io/crates/glutin-winit/0.5.0) | 0.5.0 | macOS, Windows | `MIT` |
| [glutin_egl_sys](https://crates.io/crates/glutin_egl_sys/0.7.1) | 0.7.1 | Windows | `Apache-2.0` |
| [glutin_wgl_sys](https://crates.io/crates/glutin_wgl_sys/0.6.1) | 0.6.1 | Windows | `Apache-2.0` |
| [gpu-alloc](https://crates.io/crates/gpu-alloc/0.6.2) | 0.6.2 | macOS, Windows | `MIT OR Apache-2.0` |
| [gpu-alloc-types](https://crates.io/crates/gpu-alloc-types/0.3.1) | 0.3.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [gpu-descriptor](https://crates.io/crates/gpu-descriptor/0.3.2) | 0.3.2 | macOS, Windows | `MIT OR Apache-2.0` |
| [gpu-descriptor-types](https://crates.io/crates/gpu-descriptor-types/0.2.0) | 0.2.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [half](https://crates.io/crates/half/2.7.1) | 2.7.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [hashbrown](https://crates.io/crates/hashbrown/0.15.5) | 0.15.5 | macOS, Windows | `MIT OR Apache-2.0` |
| [hashbrown](https://crates.io/crates/hashbrown/0.17.2) | 0.17.2 | macOS, Windows | `MIT OR Apache-2.0` |
| [hashlink](https://crates.io/crates/hashlink/0.10.0) | 0.10.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [heck](https://crates.io/crates/heck/0.5.0) | 0.5.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [hexf-parse](https://crates.io/crates/hexf-parse/0.2.1) | 0.2.1 | macOS, Windows | `CC0-1.0` |
| [hmac](https://crates.io/crates/hmac/0.13.0) | 0.13.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [http](https://crates.io/crates/http/1.6.0) | 1.6.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [httparse](https://crates.io/crates/httparse/1.10.1) | 1.10.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [hybrid-array](https://crates.io/crates/hybrid-array/0.4.16) | 0.4.16 | macOS, Windows | `MIT OR Apache-2.0` |
| [iana-time-zone](https://crates.io/crates/iana-time-zone/0.1.65) | 0.1.65 | macOS | `MIT OR Apache-2.0` |
| [icu_collections](https://crates.io/crates/icu_collections/2.4.0) | 2.4.0 | macOS, Windows | `Unicode-3.0` |
| [icu_locale_core](https://crates.io/crates/icu_locale_core/2.4.0) | 2.4.0 | macOS, Windows | `Unicode-3.0` |
| [icu_normalizer](https://crates.io/crates/icu_normalizer/2.4.0) | 2.4.0 | macOS, Windows | `Unicode-3.0` |
| [icu_normalizer_data](https://crates.io/crates/icu_normalizer_data/2.4.0) | 2.4.0 | macOS, Windows | `Unicode-3.0` |
| [icu_properties](https://crates.io/crates/icu_properties/2.4.0) | 2.4.0 | macOS, Windows | `Unicode-3.0` |
| [icu_properties_data](https://crates.io/crates/icu_properties_data/2.4.0) | 2.4.0 | macOS, Windows | `Unicode-3.0` |
| [icu_provider](https://crates.io/crates/icu_provider/2.4.0) | 2.4.0 | macOS, Windows | `Unicode-3.0` |
| [idna](https://crates.io/crates/idna/1.1.0) | 1.1.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [idna_adapter](https://crates.io/crates/idna_adapter/1.2.2) | 1.2.2 | macOS, Windows | `Apache-2.0 OR MIT` |
| [image](https://crates.io/crates/image/0.25.10) | 0.25.10 | macOS, Windows | `MIT OR Apache-2.0` |
| [indexmap](https://crates.io/crates/indexmap/2.15.0) | 2.15.0 | macOS, Windows | `Apache-2.0 OR MIT` |
| [itoa](https://crates.io/crates/itoa/1.0.19) | 1.0.19 | macOS, Windows | `MIT OR Apache-2.0` |
| [jobserver](https://crates.io/crates/jobserver/0.1.36) | 0.1.36 | macOS, Windows | `MIT OR Apache-2.0` |
| [khronos-egl](https://crates.io/crates/khronos-egl/6.0.0) | 6.0.0 | macOS, Windows | `MIT/Apache-2.0` |
| [khronos_api](https://crates.io/crates/khronos_api/3.1.0) | 3.1.0 | Windows | `Apache-2.0` |
| [lexical-core](https://crates.io/crates/lexical-core/1.0.6) | 1.0.6 | macOS, Windows | `MIT/Apache-2.0` |
| [lexical-parse-float](https://crates.io/crates/lexical-parse-float/1.0.6) | 1.0.6 | macOS, Windows | `MIT/Apache-2.0` |
| [lexical-parse-integer](https://crates.io/crates/lexical-parse-integer/1.0.6) | 1.0.6 | macOS, Windows | `MIT/Apache-2.0` |
| [lexical-util](https://crates.io/crates/lexical-util/1.0.7) | 1.0.7 | macOS, Windows | `MIT/Apache-2.0` |
| [lexical-write-float](https://crates.io/crates/lexical-write-float/1.0.6) | 1.0.6 | macOS, Windows | `MIT/Apache-2.0` |
| [lexical-write-integer](https://crates.io/crates/lexical-write-integer/1.0.6) | 1.0.6 | macOS, Windows | `MIT/Apache-2.0` |
| [libc](https://crates.io/crates/libc/0.2.192) | 0.2.192 | macOS, Windows | `MIT OR Apache-2.0` |
| [libduckdb-sys](https://crates.io/crates/libduckdb-sys/1.20001.0) | 1.20001.0 | macOS, Windows | `MIT` |
| [libloading](https://crates.io/crates/libloading/0.8.9) | 0.8.9 | macOS, Windows | `ISC` |
| [libm](https://crates.io/crates/libm/0.2.16) | 0.2.16 | macOS, Windows | `MIT` |
| [libsqlite3-sys](https://crates.io/crates/libsqlite3-sys/0.35.0) | 0.35.0 | macOS, Windows | `MIT` |
| [litemap](https://crates.io/crates/litemap/0.8.3) | 0.8.3 | macOS, Windows | `Unicode-3.0` |
| [litrs](https://crates.io/crates/litrs/1.1.0) | 1.1.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [lock_api](https://crates.io/crates/lock_api/0.4.14) | 0.4.14 | macOS, Windows | `MIT OR Apache-2.0` |
| [log](https://crates.io/crates/log/0.4.35) | 0.4.35 | macOS, Windows | `MIT OR Apache-2.0` |
| [malloc_buf](https://crates.io/crates/malloc_buf/0.0.6) | 0.0.6 | macOS | `MIT` |
| [md-5](https://crates.io/crates/md-5/0.11.0) | 0.11.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [memchr](https://crates.io/crates/memchr/2.8.4) | 2.8.4 | macOS, Windows | `Unlicense OR MIT` |
| [memoffset](https://crates.io/crates/memoffset/0.9.1) | 0.9.1 | macOS, Windows | `MIT` |
| [metal](https://crates.io/crates/metal/0.31.0) | 0.31.0 | macOS | `MIT OR Apache-2.0` |
| [miniz_oxide](https://crates.io/crates/miniz_oxide/0.8.9) | 0.8.9 | macOS, Windows | `MIT OR Zlib OR Apache-2.0` |
| [miniz_oxide](https://crates.io/crates/miniz_oxide/0.9.1) | 0.9.1 | macOS, Windows | `MIT OR Zlib OR Apache-2.0` |
| [mio](https://crates.io/crates/mio/1.2.6) | 1.2.6 | macOS, Windows | `MIT` |
| [moxcms](https://crates.io/crates/moxcms/0.8.2) | 0.8.2 | macOS, Windows | `BSD-3-Clause OR Apache-2.0` |
| [multiversion_no_op](https://crates.io/crates/multiversion_no_op/1.0.0) | 1.0.0 | macOS, Windows | `Apache-2.0 OR MIT` |
| [naga](https://crates.io/crates/naga/24.0.0) | 24.0.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [native-tls](https://crates.io/crates/native-tls/0.2.18) | 0.2.18 | macOS, Windows | `MIT OR Apache-2.0` |
| [nohash-hasher](https://crates.io/crates/nohash-hasher/0.2.0) | 0.2.0 | macOS, Windows | `Apache-2.0 OR MIT` |
| [ntapi](https://crates.io/crates/ntapi/0.4.3) | 0.4.3 | Windows | `Apache-2.0 OR MIT` |
| [num-bigint](https://crates.io/crates/num-bigint/0.5.1) | 0.5.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [num-complex](https://crates.io/crates/num-complex/0.4.6) | 0.4.6 | macOS, Windows | `MIT OR Apache-2.0` |
| [num-integer](https://crates.io/crates/num-integer/0.1.47) | 0.1.47 | macOS, Windows | `MIT OR Apache-2.0` |
| [num-traits](https://crates.io/crates/num-traits/0.2.19) | 0.2.19 | macOS, Windows | `MIT OR Apache-2.0` |
| [objc](https://crates.io/crates/objc/0.2.7) | 0.2.7 | macOS | `MIT` |
| [objc-sys](https://crates.io/crates/objc-sys/0.3.5) | 0.3.5 | macOS | `MIT` |
| [objc2](https://crates.io/crates/objc2/0.5.3) | 0.5.3 | macOS | `MIT` |
| [objc2](https://crates.io/crates/objc2/0.6.5) | 0.6.5 | macOS | `MIT` |
| [objc2-app-kit](https://crates.io/crates/objc2-app-kit/0.2.2) | 0.2.2 | macOS | `MIT` |
| [objc2-app-kit](https://crates.io/crates/objc2-app-kit/0.3.2) | 0.3.2 | macOS | `Zlib OR Apache-2.0 OR MIT` |
| [objc2-core-data](https://crates.io/crates/objc2-core-data/0.2.2) | 0.2.2 | macOS | `MIT` |
| [objc2-core-foundation](https://crates.io/crates/objc2-core-foundation/0.3.2) | 0.3.2 | macOS | `Zlib OR Apache-2.0 OR MIT` |
| [objc2-core-graphics](https://crates.io/crates/objc2-core-graphics/0.3.2) | 0.3.2 | macOS | `Zlib OR Apache-2.0 OR MIT` |
| [objc2-core-image](https://crates.io/crates/objc2-core-image/0.2.2) | 0.2.2 | macOS | `MIT` |
| [objc2-encode](https://crates.io/crates/objc2-encode/4.1.0) | 4.1.0 | macOS | `MIT` |
| [objc2-foundation](https://crates.io/crates/objc2-foundation/0.2.2) | 0.2.2 | macOS | `MIT` |
| [objc2-foundation](https://crates.io/crates/objc2-foundation/0.3.2) | 0.3.2 | macOS | `MIT` |
| [objc2-io-surface](https://crates.io/crates/objc2-io-surface/0.3.2) | 0.3.2 | macOS | `Zlib OR Apache-2.0 OR MIT` |
| [objc2-metal](https://crates.io/crates/objc2-metal/0.2.2) | 0.2.2 | macOS | `MIT` |
| [objc2-quartz-core](https://crates.io/crates/objc2-quartz-core/0.2.2) | 0.2.2 | macOS | `MIT` |
| [objc2-system-configuration](https://crates.io/crates/objc2-system-configuration/0.3.2) | 0.3.2 | macOS | `Zlib OR Apache-2.0 OR MIT` |
| [once_cell](https://crates.io/crates/once_cell/1.21.4) | 1.21.4 | macOS, Windows | `MIT OR Apache-2.0` |
| [option-ext](https://crates.io/crates/option-ext/0.2.0) | 0.2.0 | macOS, Windows | `MPL-2.0` |
| [ordered-float](https://crates.io/crates/ordered-float/4.6.0) | 4.6.0 | macOS, Windows | `MIT` |
| [owned_ttf_parser](https://crates.io/crates/owned_ttf_parser/0.25.3) | 0.25.3 | macOS, Windows | `Apache-2.0` |
| [parking_lot](https://crates.io/crates/parking_lot/0.12.5) | 0.12.5 | macOS, Windows | `MIT OR Apache-2.0` |
| [parking_lot_core](https://crates.io/crates/parking_lot_core/0.9.12) | 0.9.12 | macOS, Windows | `MIT OR Apache-2.0` |
| [paste](https://crates.io/crates/paste/1.0.15) | 1.0.15 | macOS | `MIT OR Apache-2.0` |
| [percent-encoding](https://crates.io/crates/percent-encoding/2.3.2) | 2.3.2 | macOS, Windows | `MIT OR Apache-2.0` |
| [phf](https://crates.io/crates/phf/0.13.1) | 0.13.1 | macOS, Windows | `MIT` |
| [phf_shared](https://crates.io/crates/phf_shared/0.13.1) | 0.13.1 | macOS, Windows | `MIT` |
| [pin-project-lite](https://crates.io/crates/pin-project-lite/0.2.19) | 0.2.19 | macOS, Windows | `Apache-2.0 OR MIT` |
| [pkg-config](https://crates.io/crates/pkg-config/0.3.34) | 0.3.34 | macOS, Windows | `MIT OR Apache-2.0` |
| [png](https://crates.io/crates/png/0.18.1) | 0.18.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [postgres](https://crates.io/crates/postgres/0.19.15) | 0.19.15 | macOS, Windows | `MIT OR Apache-2.0` |
| [postgres-native-tls](https://crates.io/crates/postgres-native-tls/0.5.3) | 0.5.3 | macOS, Windows | `MIT OR Apache-2.0` |
| [postgres-protocol](https://crates.io/crates/postgres-protocol/0.6.13) | 0.6.13 | macOS, Windows | `MIT OR Apache-2.0` |
| [postgres-types](https://crates.io/crates/postgres-types/0.2.15) | 0.2.15 | macOS, Windows | `MIT OR Apache-2.0` |
| [potential_utf](https://crates.io/crates/potential_utf/0.1.6) | 0.1.6 | macOS, Windows | `Unicode-3.0` |
| [ppv-lite86](https://crates.io/crates/ppv-lite86/0.2.21) | 0.2.21 | macOS, Windows | `MIT OR Apache-2.0` |
| [proc-macro2](https://crates.io/crates/proc-macro2/1.0.107) | 1.0.107 | macOS, Windows | `MIT OR Apache-2.0` |
| [profiling](https://crates.io/crates/profiling/1.0.18) | 1.0.18 | macOS, Windows | `MIT OR Apache-2.0` |
| [pxfm](https://crates.io/crates/pxfm/0.2.2) | 0.2.2 | macOS, Windows | `BSD-3-Clause OR Apache-2.0` |
| [quick-error](https://crates.io/crates/quick-error/2.0.1) | 2.0.1 | macOS, Windows | `MIT/Apache-2.0` |
| [quick-xml](https://crates.io/crates/quick-xml/0.38.4) | 0.38.4 | macOS, Windows | `MIT` |
| [quote](https://crates.io/crates/quote/1.0.47) | 1.0.47 | macOS, Windows | `MIT OR Apache-2.0` |
| [rand](https://crates.io/crates/rand/0.10.5) | 0.10.5 | macOS, Windows | `MIT OR Apache-2.0` |
| [rand](https://crates.io/crates/rand/0.8.8) | 0.8.8 | macOS, Windows | `MIT OR Apache-2.0` |
| [rand_chacha](https://crates.io/crates/rand_chacha/0.3.1) | 0.3.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [rand_core](https://crates.io/crates/rand_core/0.10.1) | 0.10.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [rand_core](https://crates.io/crates/rand_core/0.6.4) | 0.6.4 | macOS, Windows | `MIT OR Apache-2.0` |
| [raw-window-handle](https://crates.io/crates/raw-window-handle/0.6.2) | 0.6.2 | macOS, Windows | `MIT OR Apache-2.0 OR Zlib` |
| [rayon](https://crates.io/crates/rayon/1.12.0) | 1.12.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [rayon-core](https://crates.io/crates/rayon-core/1.13.0) | 1.13.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [regex](https://crates.io/crates/regex/1.13.2) | 1.13.2 | macOS, Windows | `MIT OR Apache-2.0` |
| [regex-automata](https://crates.io/crates/regex-automata/0.4.19) | 0.4.19 | macOS, Windows | `MIT OR Apache-2.0` |
| [regex-syntax](https://crates.io/crates/regex-syntax/0.8.12) | 0.8.12 | macOS, Windows | `MIT OR Apache-2.0` |
| [renderdoc-sys](https://crates.io/crates/renderdoc-sys/1.1.0) | 1.1.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [rfd](https://crates.io/crates/rfd/0.15.4) | 0.15.4 | macOS, Windows | `MIT` |
| [ring](https://crates.io/crates/ring/0.17.14) | 0.17.14 | macOS, Windows | `Apache-2.0 AND ISC` |
| [roaring](https://crates.io/crates/roaring/0.11.5) | 0.11.5 | macOS, Windows | `MIT OR Apache-2.0` |
| [rusqlite](https://crates.io/crates/rusqlite/0.37.0) | 0.37.0 | macOS, Windows | `MIT` |
| [rustc-hash](https://crates.io/crates/rustc-hash/1.1.0) | 1.1.0 | macOS, Windows | `Apache-2.0/MIT` |
| [rustc-hash](https://crates.io/crates/rustc-hash/2.1.5) | 2.1.5 | macOS, Windows | `Apache-2.0 OR MIT` |
| [rustix](https://crates.io/crates/rustix/1.1.6) | 1.1.6 | macOS | `Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT` |
| [rustls](https://crates.io/crates/rustls/0.23.49) | 0.23.49 | macOS, Windows | `Apache-2.0 OR ISC OR MIT` |
| [rustls-native-certs](https://crates.io/crates/rustls-native-certs/0.7.3) | 0.7.3 | macOS, Windows | `Apache-2.0 OR ISC OR MIT` |
| [rustls-pemfile](https://crates.io/crates/rustls-pemfile/2.2.0) | 2.2.0 | macOS, Windows | `Apache-2.0 OR ISC OR MIT` |
| [rustls-pki-types](https://crates.io/crates/rustls-pki-types/1.16.0) | 1.16.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [rustls-webpki](https://crates.io/crates/rustls-webpki/0.103.17) | 0.103.17 | macOS, Windows | `ISC` |
| [rustversion](https://crates.io/crates/rustversion/1.0.23) | 1.0.23 | macOS, Windows | `MIT OR Apache-2.0` |
| [ryu](https://crates.io/crates/ryu/1.0.23) | 1.0.23 | macOS, Windows | `Apache-2.0 OR BSL-1.0` |
| [schannel](https://crates.io/crates/schannel/0.1.31) | 0.1.31 | Windows | `MIT` |
| [scopeguard](https://crates.io/crates/scopeguard/1.2.0) | 1.2.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [security-framework](https://crates.io/crates/security-framework/2.11.1) | 2.11.1 | macOS | `MIT OR Apache-2.0` |
| [security-framework](https://crates.io/crates/security-framework/3.7.0) | 3.7.0 | macOS | `MIT OR Apache-2.0` |
| [security-framework-sys](https://crates.io/crates/security-framework-sys/2.17.0) | 2.17.0 | macOS | `MIT OR Apache-2.0` |
| [serde](https://crates.io/crates/serde/1.0.230) | 1.0.230 | macOS, Windows | `MIT OR Apache-2.0` |
| [serde_core](https://crates.io/crates/serde_core/1.0.230) | 1.0.230 | macOS, Windows | `MIT OR Apache-2.0` |
| [serde_derive](https://crates.io/crates/serde_derive/1.0.230) | 1.0.230 | macOS, Windows | `MIT OR Apache-2.0` |
| [serde_json](https://crates.io/crates/serde_json/1.0.157) | 1.0.157 | macOS, Windows | `MIT OR Apache-2.0` |
| [sha2](https://crates.io/crates/sha2/0.11.3) | 0.11.3 | macOS, Windows | `MIT OR Apache-2.0` |
| [shlex](https://crates.io/crates/shlex/2.0.1) | 2.0.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [simd-adler32](https://crates.io/crates/simd-adler32/0.3.10) | 0.3.10 | macOS, Windows | `MIT` |
| [simdutf8](https://crates.io/crates/simdutf8/0.1.5) | 0.1.5 | macOS, Windows | `MIT OR Apache-2.0` |
| [siphasher](https://crates.io/crates/siphasher/1.0.5) | 1.0.5 | macOS, Windows | `MIT OR Apache-2.0` |
| [slab](https://crates.io/crates/slab/0.4.12) | 0.4.12 | macOS, Windows | `MIT` |
| [smallvec](https://crates.io/crates/smallvec/1.16.7) | 1.16.7 | macOS, Windows | `MIT OR Apache-2.0` |
| [smol_str](https://crates.io/crates/smol_str/0.2.2) | 0.2.2 | macOS, Windows | `MIT OR Apache-2.0` |
| [socket2](https://crates.io/crates/socket2/0.6.7) | 0.6.7 | macOS, Windows | `MIT OR Apache-2.0` |
| [spirv](https://crates.io/crates/spirv/0.3.0+sdk-1.3.268.0) | 0.3.0+sdk-1.3.268.0 | macOS, Windows | `Apache-2.0` |
| [stable_deref_trait](https://crates.io/crates/stable_deref_trait/1.2.1) | 1.2.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [static_assertions](https://crates.io/crates/static_assertions/1.1.0) | 1.1.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [stringprep](https://crates.io/crates/stringprep/0.1.5) | 0.1.5 | macOS, Windows | `MIT/Apache-2.0` |
| [strum](https://crates.io/crates/strum/0.26.3) | 0.26.3 | macOS, Windows | `MIT` |
| [strum](https://crates.io/crates/strum/0.27.2) | 0.27.2 | macOS, Windows | `MIT` |
| [strum_macros](https://crates.io/crates/strum_macros/0.26.4) | 0.26.4 | macOS, Windows | `MIT` |
| [strum_macros](https://crates.io/crates/strum_macros/0.27.2) | 0.27.2 | macOS, Windows | `MIT` |
| [subtle](https://crates.io/crates/subtle/2.6.1) | 2.6.1 | macOS, Windows | `BSD-3-Clause` |
| [syn](https://crates.io/crates/syn/2.0.119) | 2.0.119 | macOS, Windows | `MIT OR Apache-2.0` |
| [syn](https://crates.io/crates/syn/3.0.10) | 3.0.10 | macOS, Windows | `MIT OR Apache-2.0` |
| [synstructure](https://crates.io/crates/synstructure/0.14.0) | 0.14.0 | macOS, Windows | `MIT` |
| [sysinfo](https://crates.io/crates/sysinfo/0.33.1) | 0.33.1 | macOS, Windows | `MIT` |
| [tar](https://crates.io/crates/tar/0.4.47) | 0.4.47 | macOS, Windows | `MIT OR Apache-2.0` |
| [tempfile](https://crates.io/crates/tempfile/3.27.0) | 3.27.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [termcolor](https://crates.io/crates/termcolor/1.4.1) | 1.4.1 | macOS, Windows | `Unlicense OR MIT` |
| [thiserror](https://crates.io/crates/thiserror/1.0.69) | 1.0.69 | macOS, Windows | `MIT OR Apache-2.0` |
| [thiserror](https://crates.io/crates/thiserror/2.0.21) | 2.0.21 | macOS, Windows | `MIT OR Apache-2.0` |
| [thiserror-impl](https://crates.io/crates/thiserror-impl/1.0.69) | 1.0.69 | macOS, Windows | `MIT OR Apache-2.0` |
| [thiserror-impl](https://crates.io/crates/thiserror-impl/2.0.21) | 2.0.21 | macOS, Windows | `MIT OR Apache-2.0` |
| [tiff](https://crates.io/crates/tiff/0.11.3) | 0.11.3 | macOS, Windows | `MIT` |
| [tiny-keccak](https://crates.io/crates/tiny-keccak/2.0.2) | 2.0.2 | macOS, Windows | `CC0-1.0` |
| [tinystr](https://crates.io/crates/tinystr/0.8.5) | 0.8.5 | macOS, Windows | `Unicode-3.0` |
| [tinyvec](https://crates.io/crates/tinyvec/1.13.3) | 1.13.3 | macOS, Windows | `Zlib OR Apache-2.0 OR MIT` |
| [tokio](https://crates.io/crates/tokio/1.55.0) | 1.55.0 | macOS, Windows | `MIT` |
| [tokio-native-tls](https://crates.io/crates/tokio-native-tls/0.3.1) | 0.3.1 | macOS, Windows | `MIT` |
| [tokio-postgres](https://crates.io/crates/tokio-postgres/0.7.19) | 0.7.19 | macOS, Windows | `MIT OR Apache-2.0` |
| [tokio-util](https://crates.io/crates/tokio-util/0.7.20) | 0.7.20 | macOS, Windows | `MIT` |
| [tracing](https://crates.io/crates/tracing/0.1.45) | 0.1.45 | macOS, Windows | `MIT` |
| [tracing-attributes](https://crates.io/crates/tracing-attributes/0.1.32) | 0.1.32 | macOS, Windows | `MIT` |
| [tracing-core](https://crates.io/crates/tracing-core/0.1.37) | 0.1.37 | macOS, Windows | `MIT` |
| [ttf-parser](https://crates.io/crates/ttf-parser/0.25.1) | 0.25.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [type-map](https://crates.io/crates/type-map/0.5.1) | 0.5.1 | macOS, Windows | `MIT/Apache-2.0` |
| [typenum](https://crates.io/crates/typenum/1.20.1) | 1.20.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [unicode-bidi](https://crates.io/crates/unicode-bidi/0.3.18) | 0.3.18 | macOS, Windows | `MIT OR Apache-2.0` |
| [unicode-ident](https://crates.io/crates/unicode-ident/1.0.27) | 1.0.27 | macOS, Windows | `(MIT OR Apache-2.0) AND Unicode-3.0` |
| [unicode-normalization](https://crates.io/crates/unicode-normalization/0.1.26) | 0.1.26 | macOS, Windows | `(MIT OR Apache-2.0) AND Unicode-3.0` |
| [unicode-properties](https://crates.io/crates/unicode-properties/0.1.5) | 0.1.5 | macOS, Windows | `(MIT OR Apache-2.0) AND Unicode-3.0` |
| [unicode-segmentation](https://crates.io/crates/unicode-segmentation/1.14.0) | 1.14.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [unicode-width](https://crates.io/crates/unicode-width/0.1.14) | 0.1.14 | macOS, Windows | `MIT OR Apache-2.0` |
| [unicode-width](https://crates.io/crates/unicode-width/0.2.3) | 0.2.3 | macOS, Windows | `MIT OR Apache-2.0` |
| [unicode-xid](https://crates.io/crates/unicode-xid/0.2.6) | 0.2.6 | macOS, Windows | `MIT OR Apache-2.0` |
| [untrusted](https://crates.io/crates/untrusted/0.9.0) | 0.9.0 | macOS, Windows | `ISC` |
| [ureq](https://crates.io/crates/ureq/2.12.1) | 2.12.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [ureq](https://crates.io/crates/ureq/3.6.0) | 3.6.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [ureq-proto](https://crates.io/crates/ureq-proto/0.7.2) | 0.7.2 | macOS, Windows | `MIT OR Apache-2.0` |
| [url](https://crates.io/crates/url/2.5.9) | 2.5.9 | macOS, Windows | `MIT OR Apache-2.0` |
| [utf8-zero](https://crates.io/crates/utf8-zero/0.8.1) | 0.8.1 | macOS, Windows | `MIT OR Apache-2.0` |
| [utf8_iter](https://crates.io/crates/utf8_iter/1.1.0) | 1.1.0 | macOS, Windows | `Apache-2.0 OR MIT` |
| [utf_types](https://crates.io/crates/utf_types/1.0.0) | 1.0.0 | macOS, Windows | `Apache-2.0 OR MIT` |
| [vcpkg](https://crates.io/crates/vcpkg/0.2.15) | 0.2.15 | macOS, Windows | `MIT/Apache-2.0` |
| [version_check](https://crates.io/crates/version_check/0.9.5) | 0.9.5 | macOS, Windows | `MIT/Apache-2.0` |
| [web-time](https://crates.io/crates/web-time/1.1.0) | 1.1.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [webbrowser](https://crates.io/crates/webbrowser/1.2.8) | 1.2.8 | macOS, Windows | `MIT OR Apache-2.0` |
| [webpki-roots](https://crates.io/crates/webpki-roots/0.26.11) | 0.26.11 | macOS, Windows | `CDLA-Permissive-2.0` |
| [webpki-roots](https://crates.io/crates/webpki-roots/1.0.12) | 1.0.12 | macOS, Windows | `CDLA-Permissive-2.0` |
| [weezl](https://crates.io/crates/weezl/0.1.12) | 0.1.12 | macOS, Windows | `MIT OR Apache-2.0` |
| [wgpu](https://crates.io/crates/wgpu/24.0.5) | 24.0.5 | macOS, Windows | `MIT OR Apache-2.0` |
| [wgpu-core](https://crates.io/crates/wgpu-core/24.0.5) | 24.0.5 | macOS, Windows | `MIT OR Apache-2.0` |
| [wgpu-hal](https://crates.io/crates/wgpu-hal/24.0.4) | 24.0.4 | macOS, Windows | `MIT OR Apache-2.0` |
| [wgpu-types](https://crates.io/crates/wgpu-types/24.0.0) | 24.0.0 | macOS, Windows | `MIT OR Apache-2.0` |
| [whoami](https://crates.io/crates/whoami/2.1.3) | 2.1.3 | macOS, Windows | `Apache-2.0 OR BSL-1.0 OR MIT` |
| [winapi](https://crates.io/crates/winapi/0.3.9) | 0.3.9 | Windows | `MIT/Apache-2.0` |
| [winapi-util](https://crates.io/crates/winapi-util/0.1.11) | 0.1.11 | Windows | `Unlicense OR MIT` |
| [windows](https://crates.io/crates/windows/0.57.0) | 0.57.0 | Windows | `MIT OR Apache-2.0` |
| [windows](https://crates.io/crates/windows/0.58.0) | 0.58.0 | Windows | `MIT OR Apache-2.0` |
| [windows-core](https://crates.io/crates/windows-core/0.57.0) | 0.57.0 | Windows | `MIT OR Apache-2.0` |
| [windows-core](https://crates.io/crates/windows-core/0.58.0) | 0.58.0 | Windows | `MIT OR Apache-2.0` |
| [windows-implement](https://crates.io/crates/windows-implement/0.57.0) | 0.57.0 | Windows | `MIT OR Apache-2.0` |
| [windows-implement](https://crates.io/crates/windows-implement/0.58.0) | 0.58.0 | Windows | `MIT OR Apache-2.0` |
| [windows-interface](https://crates.io/crates/windows-interface/0.57.0) | 0.57.0 | Windows | `MIT OR Apache-2.0` |
| [windows-interface](https://crates.io/crates/windows-interface/0.58.0) | 0.58.0 | Windows | `MIT OR Apache-2.0` |
| [windows-link](https://crates.io/crates/windows-link/0.101.0) | 0.101.0 | Windows | `MIT OR Apache-2.0` |
| [windows-link](https://crates.io/crates/windows-link/0.2.1) | 0.2.1 | Windows | `MIT OR Apache-2.0` |
| [windows-result](https://crates.io/crates/windows-result/0.1.2) | 0.1.2 | Windows | `MIT OR Apache-2.0` |
| [windows-result](https://crates.io/crates/windows-result/0.2.0) | 0.2.0 | Windows | `MIT OR Apache-2.0` |
| [windows-strings](https://crates.io/crates/windows-strings/0.1.0) | 0.1.0 | Windows | `MIT OR Apache-2.0` |
| [windows-sys](https://crates.io/crates/windows-sys/0.101.0) | 0.101.0 | Windows | `MIT OR Apache-2.0` |
| [windows-sys](https://crates.io/crates/windows-sys/0.52.0) | 0.52.0 | Windows | `MIT OR Apache-2.0` |
| [windows-sys](https://crates.io/crates/windows-sys/0.59.0) | 0.59.0 | Windows | `MIT OR Apache-2.0` |
| [windows-sys](https://crates.io/crates/windows-sys/0.61.2) | 0.61.2 | Windows | `MIT OR Apache-2.0` |
| [windows-targets](https://crates.io/crates/windows-targets/0.52.6) | 0.52.6 | Windows | `MIT OR Apache-2.0` |
| [windows_x86_64_msvc](https://crates.io/crates/windows_x86_64_msvc/0.52.6) | 0.52.6 | Windows | `MIT OR Apache-2.0` |
| [winit](https://crates.io/crates/winit/0.30.13) | 0.30.13 | macOS, Windows | `Apache-2.0` |
| [writeable](https://crates.io/crates/writeable/0.6.4) | 0.6.4 | macOS, Windows | `Unicode-3.0` |
| [xattr](https://crates.io/crates/xattr/1.7.0) | 1.7.0 | macOS | `MIT OR Apache-2.0` |
| [xml-rs](https://crates.io/crates/xml-rs/0.8.29) | 0.8.29 | Windows | `MIT` |
| [yoke](https://crates.io/crates/yoke/0.8.4) | 0.8.4 | macOS, Windows | `Unicode-3.0` |
| [yoke-derive](https://crates.io/crates/yoke-derive/0.8.4) | 0.8.4 | macOS, Windows | `Unicode-3.0` |
| [zerocopy](https://crates.io/crates/zerocopy/0.8.66) | 0.8.66 | macOS, Windows | `BSD-2-Clause OR Apache-2.0 OR MIT` |
| [zerocopy-derive](https://crates.io/crates/zerocopy-derive/0.8.66) | 0.8.66 | macOS, Windows | `BSD-2-Clause OR Apache-2.0 OR MIT` |
| [zerofrom](https://crates.io/crates/zerofrom/0.1.8) | 0.1.8 | macOS, Windows | `Unicode-3.0` |
| [zerofrom-derive](https://crates.io/crates/zerofrom-derive/0.1.8) | 0.1.8 | macOS, Windows | `Unicode-3.0` |
| [zeroize](https://crates.io/crates/zeroize/1.9.2) | 1.9.2 | macOS, Windows | `Apache-2.0 OR MIT` |
| [zerotrie](https://crates.io/crates/zerotrie/0.2.5) | 0.2.5 | macOS, Windows | `Unicode-3.0` |
| [zerovec](https://crates.io/crates/zerovec/0.11.9) | 0.11.9 | macOS, Windows | `Unicode-3.0` |
| [zerovec-derive](https://crates.io/crates/zerovec-derive/0.11.7) | 0.11.7 | macOS, Windows | `Unicode-3.0` |
| [zip](https://crates.io/crates/zip/4.6.1) | 4.6.1 | macOS, Windows | `MIT` |
| [zlib-rs](https://crates.io/crates/zlib-rs/0.6.10) | 0.6.10 | macOS, Windows | `Zlib` |
| [zmij](https://crates.io/crates/zmij/1.0.23) | 1.0.23 | macOS, Windows | `MIT` |
| [zopfli](https://crates.io/crates/zopfli/0.8.4) | 0.8.4 | macOS, Windows | `Apache-2.0` |
| [zune-core](https://crates.io/crates/zune-core/0.5.5) | 0.5.5 | macOS, Windows | `MIT OR Apache-2.0 OR Zlib` |
| [zune-jpeg](https://crates.io/crates/zune-jpeg/0.5.17) | 0.5.17 | macOS, Windows | `MIT OR Apache-2.0 OR Zlib` |
