# 恒瑞 BabelDOC fork 说明

这个仓库是 [funstory-ai/BabelDOC](https://github.com/funstory-ai/BabelDOC) 的过渡 fork，供 CRF 翻译应用（`religou/CRF-Translator`）使用。上游合并了同样的改动并发布、且 pdf2zh-next 支持该版本后，应用应切回官方版本，这个 fork 随之停用。

## 与上游 v0.7.1 的差异

1. 排版新增两个参数（这部分改动同时作为 PR 提交给上游，默认值与上游行为一致）：
   - `min_font_scale`：译文字号的最小缩放比例，范围 0.1–1.0，默认 0.1。
   - `expand_before_shrink`：默认关。打开后，译文放不下原文框时，先保持字号往右、再往下扩框，仍放不下才缩小字号，最小到 `min_font_scale`；到下限还放不下就允许文字超出原文框。
     - 扩框时，页面上的线条和矩形（表格线、边框）和文字一样算障碍物，所以译文不会撑出所在的表格单元格。
     - 原文占多行、且一段里前后两部分字号相差 15% 以上（各至少 2 个非空格字符）时，译文在字号变化处换行。用于段落识别把标题和副标题合成一段的情况，比如 24pt 的 “Blank CRF (Unique)” 和 18pt 的 “Unique Case Report Form”。
     - 排成一行的译文会整体上移基础字体下沿深度（OS/2 `sTypoDescender`，最多 0.3em）乘以字号的距离。生成的字形基线落在原文框底边上，而原文框底边是原文字体的下沿线；不上移的话，保持原字号的译文会比原文基线低，压到紧贴原文下方的表格线。多行段落不受影响。
   - 传参方式：`TranslationConfig(min_font_scale=..., expand_before_shrink=...)`、CLI `--min-font-scale` / `--expand-before-shrink`；未显式传参时读环境变量 `BABELDOC_MIN_FONT_SCALE`、`BABELDOC_EXPAND_BEFORE_SHRINK`。pdf2zh-next 不认识这两个参数，应用通过环境变量启用。
2. 表格单元格文字新增两个选项（默认都关，关闭时输出和上游一致）：
   - `merge_cell_lines`：版面模型通常不给表格里的文字生成文本框，版面解析就给每一行单独生成一个 `fallback_line` 版面框，段落识别再把每行当成一段，窄列表头（如折成 `Star / t / Dat / e` 的 Start Date）被逐行拆开翻译。打开后，段落识别把同一单元格里上下相接的 `fallback_line` 段落合成一段（`paragraph_finder.rs::merge_cell_lines`）。合并条件：左边、中线或右边对齐；字号相差不超过 10%；字体框间距不超过 0.5em、重叠不超过 0.3em；两行中线之间没有页面线条或矩形的横边（表格行线、底色块）；下一行不以项目符号或复选框（`○ ◻` 等）开头。合并后每行行尾补一个空格（连字符、斜杠后和中日韩文字两侧不补），所以断在词中间的地方会变成 `Star t Dat e`。
     - 上下合并之前，先把同一行里被拆开的碎片左右拼回去：版面解析按字符的可见框分行，逗号这类又矮又低的字符可能掉出所在的行，`al,` 变成 `al` 和单独的 `,`，`al, Not` 里的 `, Not` 也可能被拆出去。碎片不拼回去就会被单独翻译、画在整格译文上面，整格还会少字（`Abnormal, Not Clinically Significant` 被译成“异常且有临床意义”）。拼接条件：两段的字体框（同一行字符高度相同）上下重叠不少于 80%，左右间隔不超过 1em、重叠不超过 0.5em，字号相差不超过 10%，中间没有页面竖线（列边框）。
   - `glossary_ignore_whitespace`：术语匹配时，把术语原文和待译文本里的空白都去掉再匹配一次（`glossary.rs`），两次命中合并，`Star t Dat e` 也能命中术语 `Start Date`。和原有匹配一样不区分大小写、不看单词边界，命中只是让术语进入提示词的术语表。
   - 传参方式：`TranslationConfig(merge_cell_lines=..., glossary_ignore_whitespace=...)`、CLI `--merge-cell-lines` / `--glossary-ignore-whitespace`；未显式传参时读环境变量 `BABELDOC_MERGE_CELL_LINES`、`BABELDOC_GLOSSARY_IGNORE_WHITESPACE`。
3. 开启自动抽取术语时保留用户术语表（默认关，关闭时输出和上游一致）：
   - `keep_glossaries_with_auto_extract`：上游开启自动抽取时，翻译阶段只用自动抽取的术语表，用户传入的术语表只在抽取时作参考，并不直接生效。打开后，翻译阶段先用全部用户术语表，再用自动抽取的术语表，并去掉其中原文（规范化后）已在用户术语表里的条目，同一原文不会在提示词里出现两种译法（`SharedContextRoot::get_glossaries_user_first`）。
   - 传参方式：`TranslationConfig(keep_glossaries_with_auto_extract=...)`、CLI `--keep-glossaries-with-auto-extract`；未显式传参时读环境变量 `BABELDOC_KEEP_GLOSSARIES_WITH_AUTO_EXTRACT`。
4. 版本号改为 `0.7.1+hengrui.N`（只改 `pyproject.toml`，代码里的 `__version__` 保持 `0.7.1`，避免影响缓存和离线资源包的版本判断）。每次修改递增 N。

代码分支：`hengrui/0.7.1`（fork 专用，包含版本号和本说明）；`typesetting-expand-before-shrink`（只含功能改动，用于给上游提 PR）。

## 构建 wheel

需要 Rust 1.92 工具链、[uv](https://docs.astral.sh/uv/)，以及能被 `python3` 命令调起的 Python（`rust/p2_bridge/build.rs` 会调用它生成代码）。

本机没有 MSVC 和 Windows SDK，也没有 Docker，所以两个平台都用 zig 交叉编译，宿主工具链用 windows-gnu：

```powershell
rustup toolchain install 1.92.0-x86_64-pc-windows-gnu --profile minimal
rustup target add --toolchain 1.92.0-x86_64-pc-windows-gnu x86_64-pc-windows-gnu x86_64-unknown-linux-gnu
$env:RUSTUP_TOOLCHAIN = "1.92.0-x86_64-pc-windows-gnu"

# freetype-sys 的 bundled 构建需要 zlib.h，借用 libz-sys 自带的 zlib 源码目录
$zlib = (Get-ChildItem "$env:USERPROFILE\.cargo\registry\src\*\libz-sys-*\src\zlib" -Directory | Select-Object -First 1).FullName
$env:CFLAGS_x86_64_pc_windows_gnu = "-I$zlib"
$env:CFLAGS_x86_64_unknown_linux_gnu = "-I$zlib"

# Windows（本机开发用）
# maturin 1.13 起用 zig 链接 windows-gnu 时会生成 rust/target/maturin/<模块名>.def，
# 里面按完整模块名写成 PyInit_babeldoc._rust_il，链接时报 undefined symbol。
# 在那个位置放一个同名目录，maturin 写不进去就会跳过这一步（只打印一条警告），rustc 自己的导出表是对的。
New-Item -ItemType Directory rust\target\maturin\babeldoc._rust_il.def -Force | Out-Null
uv run --no-project --with maturin==1.15.0 --with ziglang maturin build --release --locked --zig --target x86_64-pc-windows-gnu --out dist

# Linux（Docker 镜像用，python:3.12-slim-bookworm 的 glibc 是 2.36）
# 1. 宿主上编译的构建脚本依赖（getrandom）要用 dlltool，Windows 目标时 cargo-zigbuild 会自动提供，Linux 目标时要手动把它的 wrapper 目录加进 PATH
$env:PATH = (Get-ChildItem "$env:LOCALAPPDATA\cargo-zigbuild\*\wrappers\*\dlltool.exe" | Sort-Object LastWriteTime | Select-Object -Last 1).DirectoryName + ";$env:PATH"
# 2. freetype-sys 按动态库链接 libz（-lz），zig 交叉链接时找不到 libz.so。用 libz-sys 的 zlib 源码编一个只供链接用的 libz.so，
#    运行时用的是系统自带的 libz.so.1（Debian 基础镜像自带 zlib1g）
$lz = "$PWD\rust\target\linux-libz"; New-Item -ItemType Directory $lz -Force | Out-Null
$src = @(Get-ChildItem $zlib -Filter *.c | Where-Object Name -notmatch '^(example|minigzip)' | ForEach-Object FullName)
uv run --no-project --with ziglang python -m ziglang cc -target x86_64-linux-gnu.2.28 -shared -fPIC -O2 -DHAVE_UNISTD_H -DHAVE_STDARG_H -D_LARGEFILE64_SOURCE=1 "-I$zlib" '-Wl,-soname,libz.so.1' -o "$lz\libz.so" @src
$env:CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_RUSTFLAGS = "-L native=$lz"
uv run --no-project --with maturin==1.15.0 --with ziglang maturin build --release --locked --zig --target x86_64-unknown-linux-gnu --compatibility manylinux_2_28 --out dist
```

有 Docker 的机器也可以按上游 `.github/workflows/build-wheel-matrix.yml` 在 `quay.io/pypa/manylinux_2_28_x86_64` 镜像里构建 Linux wheel；有 MSVC 的机器可以直接 `maturin build --release --locked --out dist` 构建 Windows wheel。

## 发布

在 `religou/BabelDOC` 上新建 Release，tag 为 `v0.7.1+hengrui.N`（与 wheel 版本一致），把 `dist/` 下的 Windows 和 Linux 两个 wheel 作为附件上传。应用的 `pyproject.toml` 直接引用附件的下载地址。
