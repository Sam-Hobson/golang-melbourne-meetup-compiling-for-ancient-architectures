---
theme: default
title: "Compiling Go for Ancient Architectures"
info: |
  A journey through pain, suffering, and register windows.
  Golang Meetup 2026
class: text-center
drawings:
  persist: false
transition: slide-left
css: unocss
---

<style>
.slidev-layout { overflow: hidden; }
.dense { font-size: 0.85em; line-height: 1.4; }
.dense table { font-size: 0.9em; }
.dense h1 { font-size: 1.8em; }
</style>

# Compiling Go for Ancient Architectures

A journey through pain, suffering, and register windows

Solaris SPARC T4 // HP-UX PA-RISC

<br>

**Sam @ Knocknoc**

<br>

<small>Golang Meetup 2026</small>

<!--
War story, not a tutorial.
-->

---
layout: section
---

# Part 1
## Meet the Agent

---

# What's a Knocknoc Agent?

<div class="flex justify-center">

```mermaid {theme: 'dark', scale: 0.85}
graph TD
    S["<b>Knocknoc Server</b><br/><i>Go -- linux/amd64</i>"]
    A1 -->|"WebSocket (TLS)"| S
    A2 -->|"WebSocket (TLS)"| S
    A3 -->|"WebSocket (TLS)"| S
    A4 -->|"WebSocket (TLS)"| S

    A1["<b>Agent</b><br/>Linux/amd64<br/>ipset/nftables"]
    A2["<b>Agent</b><br/>FreeBSD/amd64<br/>pf"]
    A3["<b>Agent</b><br/>Solaris/sparc64 ❓<br/>ipfilter"]
    A4["<b>Agent</b><br/>HP-UX/pa-risc ❓<br/>ipfilter"]

    style S fill:#2563eb,stroke:#1d4ed8,color:#fff
    style A1 fill:#059669,stroke:#047857,color:#fff
    style A2 fill:#059669,stroke:#047857,color:#fff
    style A3 fill:#dc2626,stroke:#b91c1c,color:#fff
    style A4 fill:#dc2626,stroke:#b91c1c,color:#fff
```

</div>

- **Server** -- central brain, handles authentication, decides who gets access
- **Agent** -- daemon on a firewall, manipulates rules in real time
- User authenticates, server tells agent "let this IP through" over WebSocket
- Session ends, rule disappears. No standing access
- Agents written in Go. Pure Go. No CGO. **This will matter later.**

<!--
Point at the red boxes -- "these are the ones that ruined my year."
-->

---

# Why Portability Is the Agent's Problem

<br>

**Server:**
- Runs in one place -- our cloud, or the customers data center
- We can pick and choose the hardware/OS
- `linux/amd64` and you're done

<br>

**Agent:**
- Runs on whatever machine has the firewall
- Customer has a SPARC box from 2011? I guess we need a SPARC binary now

---
layout: statement
---

> "We have Solaris SPARC T4 and HP-UX PA-RISC systems running critical infrastructure. We need zero-trust protection on them."

---

# The SPARC T4

<div class="flex gap-6 items-start">
<div class="flex-1">

| | |
|---|---|
| Released | 2011 (predates Go 1.0) |
| OS | Oracle Solaris 11 |
| **Endianness** | **Big-endian** |
| **Word size** | **64-bit** |
| **Register windows** | **Yes -- complicates stack management** |
| **Branch delay slots** | **Yes** |
| **Min frame size** | **176 bytes** (x86: 0, ARM64: 16) |

</div>
<div class="w-52">

![SPARC T4 chip](/images/Oracle_SPARC_T4_chip_028.jpg)

</div>
</div>

Oracle ended SPARC development with the M8 in 2017. But these chips have 10-20 year lifecycles in enterprise. They're not going anywhere.

<!--
Big-endian, register windows, and branch delay slots are the big three.
-->

---

# HP-UX 11.31 on PA-RISC

<div class="flex gap-6 items-start">
<div class="flex-1">

| | |
|---|---|
| Last chip | PA-8900, manufactured **2005** |
| Last OS | HP-UX 11.31, released **2007** |
| **Endianness** | **Big-endian** |
| **Word size** | **32-bit** (ILP32 mode) |
| **Stack growth** | **Upward** -- opposite of every other modern architecture |
| **Branch delay slots** | **Yes** |
| Compiler | GCC 4.x (later GCC dropped PA-RISC HP-UX) |

</div>
<div class="w-52">

![HP 9000 Workstation](/images/hp9000_workstation.jpg)

<small>HP 9000/725 PA-RISC</small>

</div>
</div>

Last chip manufactured the same year YouTube launched. Still in production.

<!--
Upward-growing stacks -- Go's runtime assumes stacks grow downward.
-->

---
layout: section
---

# Part 2
## "Go is portable, right?"

---

# The Promise

<div class="flex gap-6 items-start">
<div class="flex-1">

```bash
$ GOOS=linux GOARCH=arm64 go build -o agent-arm64
$ GOOS=windows GOARCH=amd64 go build -o agent.exe
$ GOOS=darwin GOARCH=arm64 go build -o agent-darwin
$ GOOS=linux GOARCH=riscv64 go build -o agent-riscv
```

<br>

Cross-compilation just works. Set two environment variables and build. No sysroot, no cross-toolchain, no target machine access.

<br>

It's one of Go's best features. So surely...

</div>
<div class="w-40">

![Go Gopher](/images/go_gopher.png)

</div>
</div>

---

# The Reality

```bash
$ GOOS=solaris GOARCH=sparc64 go build -o agent-sparc
cmd/go: unsupported GOOS/GOARCH pair solaris/sparc64
```

<br>

Let's check what's actually supported:

```bash
$ go tool dist list | grep -i sparc
$
```

<br>

Nothing. Absolutely nothing. Not even listed.


---

# What Go Actually Supports

| Target | Status |
|--------|--------|
| `solaris/amd64` | Supported since Go 1.3 (2014) |
| `illumos/amd64` | Supported since Go 1.13 (2019) |
| `linux/sparc64` | Listed in source as **broken** (CL 132155: 7 lines adding a name) |
| `solaris/sparc64` | **Does not exist** |
| `hpux/*` | **Does not exist** -- not even a broken entry |

<br>

`linux/sparc64` at least gets a mention in `cmd/dist/build.go`. HP-UX doesn't appear anywhere in Go's source. Not as a GOOS, not as a broken port, not even as a comment.

---
layout: section
---

# Part 3
## The Five Stages of Grief

---
layout: statement
---

# Stage 1: Denial

"It says portable on the tin"

---
layout: statement
---

# Stage 2: Anger

"Fine, I'll find another compiler"

---

# gccgo: GCC's Go Frontend

<div class="flex gap-6 items-start">
<div class="flex-1">

GCC has a Go frontend called **gccgo**. GCC supports SPARC as a backend.

```bash
$ apt install gccgo-14-sparc64-linux-gnu
```

GCC already generates SPARC64 machine code. gccgo plugs Go into that backend. No bootstrapping needed.

</div>
<div class="w-36">

![GCC](/images/gcc_logo.svg)

</div>
</div>

<br>

**HP-UX PA-RISC?** GCC dropped `hppa-hpux` target support. The newest GCC on HP-UX 11.31 is **4.2.3** (2008) -- predates gccgo entirely. No gccgo on HP-UX. Full stop.

---

# gccgo: Stuck in Time

```mermaid {theme: 'dark', scale: 0.55}
gantt
    todayMarker off
    dateFormat YYYY
    axisFormat %Y
    section Go Releases
        Go 1.18 (generics)       :done, 2022, 2023
        Go 1.20                  :done, 2023, 2024
        Go 1.22                  :done, 2024, 2025
        Go 1.24                  :done, 2025, 2025
        Go 1.26                  :active, 2025, 2026
    section gccgo
        Frozen at Go 1.18        :crit, 2022, 2026
```

- **GCC 12, 13, 14, 15** -- all ship the same Go 1.18 frontend, zero updates
- **GCC release notes** -- Go section is commented out in the HTML
- **Ian Lance Taylor** (sole maintainer) left Google, May 2025

For a **security product** on the network perimeter, running an unpatched TLS stack from 2022 isn't an option. gccgo is out.

---

# The 4ad/go Fork

github.com/4ad/go -- someone already ported gc to SPARC. Almost.

**Aram Havarneanu** (4ad) -- Go team member who ported Go to `solaris/amd64` (shipped in mainline). Then took on `solaris/sparc64`, funded by Oracle.

- **`sparc64` branch** (Go 1.7) -- feature-complete, tests passing
- **`sparc64.go1.8` branch** (Go 1.8) -- SSA backend, most tests passing
- **Last commit: August 2017.** Oracle pulled the funding. The port died.

Nothing equivalent exists for HP-UX PA-RISC.

---

# The 4ad Fork: Cross-Compilation Works

Unlike gccgo, the 4ad fork uses **Go's native cross-compilation model**. No sysroot, no cross-GCC:

```bash
$ git clone https://github.com/4ad/go.git -b sparc64.go1.8
$ cd go/src
$ GOROOT_BOOTSTRAP=/usr/local/go GOOS=solaris GOARCH=sparc64 ./make.bash
```

<br>

```bash
$ GOOS=solaris GOARCH=sparc64 ./bin/go build -o hello hello.go
$ file hello
hello: ELF 64-bit MSB executable, SPARC V9
$ scp hello sparc-t4:~/ && ssh sparc-t4 ./hello
Hello from SPARC T4!
```

It compiles. It runs. It's Go 1.8. It's 2017 code running in 2026.

**But** -- no modules, no generics, no modern stdlib. Now try to compile the actual agent...

<!--
Go 1.4.3 (written in C) can bootstrap the fork natively on SPARC via GCC if needed.
Each Go version bootstraps the next -- most people never have to think about this.
-->

---

# The Agent Won't Compile on Go 1.8

```bash
$ GO111MODULE=off GOOS=solaris GOARCH=sparc64 \
    ~/4ad-go/bin/go build ./...
syntax error: unexpected [, expecting (
```

<br>

The very first file hits a wall. Any codebase written after 2018 is going to use features this compiler has never heard of:

<br>

- **Generics** -- Go 1.18+
- **Go modules** -- Go 1.11+
- **`errors.Is`/`errors.As`** -- Go 1.13+
- **`embed` directive** -- Go 1.16+
- Modern `crypto/tls` APIs, `context` patterns, `io/fs`...

<br>

Eight years of Go evolution that this compiler doesn't support.

---
layout: statement
---

# Stage 3: Bargaining

"How hard can a compiler port be?"

---

# Could We Continue gccgo Development?

"If nobody else is maintaining it, why don't we just pick it up?"

<br>

```bash
$ wc -l gcc/go/**/*.cc
152,384 total
```

<br>

That's the Go frontend alone. 150,000 lines of C++ inside one of the largest codebases in existence. You need deep expertise in both GCC internals and the Go specification. Ian Lance Taylor worked on this **full-time for over a decade**.

<br>

We're a security company, not a compiler team. Even Google couldn't justify continuing to fund this.

---

# "Just Bootstrap to Newer Go?"

Go compilers are written in Go. Each version builds the next. We have Go 1.8 for SPARC. Walk up the chain?

```mermaid {theme: 'dark', scale: 0.75}
graph LR
    A["Go 1.8<br/><b>4ad fork</b><br/>has sparc64"] --> B["Go 1.9<br/>no sparc64 files"]
    B -.->|"port ~50 files"| C["Go 1.10<br/>no sparc64"]
    C -.->|"port again"| D["Go 1.11<br/>no sparc64"]
    D -.->|"..."| E["Go 1.26<br/>no sparc64"]

    style A fill:#059669,stroke:#047857,color:#fff
    style B fill:#dc2626,stroke:#b91c1c,color:#fff
    style C fill:#dc2626,stroke:#b91c1c,color:#fff
    style D fill:#dc2626,stroke:#b91c1c,color:#fff
    style E fill:#dc2626,stroke:#b91c1c,color:#fff
```

**The sparc64 code was never merged upstream.** The ~50 files only exist in the 4ad fork. Go 1.9's source tree has zero sparc64 files.

**Eighteen major versions**, each with different compiler internals. Every forward-port is a porting project, not a copy-paste.

---

# Could We Port the 4ad Files to Current Go?

"Just take the 4ad sparc64 files and drop them into Go 1.26."

<br>

Four things changed while the port was sitting on a shelf:

---

# Problem 1: Code Generator Replaced (Go 1.8)

<div class="dense">

```go
x := a % b
```

The old pipeline (`cgen.go`, `peep.go`, `reg.go`) went straight to machine code. **Go deleted it.** The new pipeline has an intermediate step -- SSA:

| Stage | What happens |
|-------|-------------|
| **Generic SSA** | `v1 = Mod64 a b` |
| **SPARC64 lowering** | `(Mod64 x y) => (SUB x (MULD (SDIVD x y) y))` |
| **SPARC64 assembly** | `sdivx %l0, %l1, %l2` &#8594; `mulx %l2, %l1, %l2` &#8594; `sub %l0, %l2, %l0` |

SPARC has no MOD instruction -- the lowering rule has to decompose it. Every architecture needs its own rules. ARM64 has ~2,000 of them expanding to **27,000 lines**.

These rules didn't exist for SPARC64. Someone had to write them.

</div>

<!--
SPARC has no modulo -- lowering decomposes it: x - (x/y)*y. Three instructions for one op.
Multiply by every operation Go can emit.
-->

---

# Problem 2: Register Windows vs Register Allocation

<div class="flex gap-6 items-start">
<div class="flex-1">

On x86/ARM: **flat register file**. R0-R15, always there, always yours.

SPARC: **register windows**. 160 physical registers, you see 32 at a time. The `SAVE` instruction rotates the window:

```
caller's %o0-%o7  →  callee's %i0-%i7
callee gets fresh %l0-%l7 and %o0-%o7
```

Same physical register, different name after every call. Go's register allocator has no concept of registers that change identity across function calls.

Go 1.17 made register-based argument passing mandatory. Nobody has designed this for windowed registers.

</div>
<div class="w-56 bg-white rounded-lg p-2">

![SPARC Register Windows](/images/register_window.png)

<small class="text-gray-600">SPARC register window (Wikimedia, public domain)</small>

</div>
</div>

---

# Problem 3: Async Preemption

```mermaid {theme: 'dark', scale: 0.75}
sequenceDiagram
    participant R as Runtime
    participant G as Goroutine (Window N)
    participant H as Signal Handler

    R->>G: SIGURG (you've run too long)
    G->>H: Signal caught
    Note over H: FLUSHW -- dump all register<br/>windows to stack
    Note over H: Save window N state
    H->>H: Call asyncPreempt<br/>SAVE rotates to Window N+1
    Note over H: Signal return expects<br/>Window N... but we're at N+1
```

---

# What's Actually Salvageable?

<div class="dense">

From the 4ad fork (~50 files):

| Component | Status |
|-----------|--------|
| Instruction encoding, syscalls | **Reusable** -- SPARC V9 opcodes and Solaris syscalls haven't changed |
| Assembler, linker | **Needs updating** -- APIs and object format evolved |
| Code generator, register allocator | **Dead** -- old backend deleted, must rewrite as SSA |
| Runtime assembly | **Partial** -- goroutine switch transfers, preemption doesn't |

New work that doesn't exist yet:

| File | Purpose |
|------|---------|
| `SPARC64Ops.go` | Define every SPARC instruction the compiler can emit |
| `SPARC64.rules` | Thousands of rules mapping generic SSA ops to SPARC instructions |
| Register window ABI | Design how arguments pass through rotating windows |
| `asyncPreempt` for SPARC | Signal handling that works with register windows |

</div>

---
layout: statement
---

# Stage 4: Depression

"Every path is a dead end"

---

# Let's Recap

<br>

| Approach | Solaris SPARC | HP-UX PA-RISC |
|----------|--------------|---------------|
| gc compiler | "unsupported GOOS/GOARCH" | Go doesn't know what HP-UX is |
| gccgo | Go 1.18, no generics | GCC dropped PA-RISC HP-UX, newest is 4.2.3 (no gccgo) |
| 4ad/go fork | Hello world works! Go 1.8. | Nothing exists |
| Port to modern Go | 18-24 months of expert work | Even harder (upward stacks) |

<br>

For Solaris SPARC, we can get hello world running but not our agent. For HP-UX PA-RISC, there is no path to running Go. Not a hard path. No path.

---

# What "Legacy Platform Support" Actually Looks Like

Just getting a working shell on HP-UX 11.31 PA-RISC requires manually installing `.depot` packages:

<br>

```
bash-5.0.018-hppa_32-11.31.depot.gz     libgcc-4.2.3-hppa_32-11.31.depot.gz
gcc-4.2.3-hppa_32-11.31.depot.gz        libiconv-1.16-hppa_32-11.31.depot.gz
openssl-1.0.2u-hppa_32-11.31.depot.gz   readline-8.0.004-hppa_32-11.31.depot.gz
zlib-1.2.8-hppa_32-11.31.depot.gz       termcap-1.3.1-hppa_32-11.31.depot.gz
curl-7.73.0-hppa_32-11.31.depot.gz      gettext-0.21-hppa_32-11.31.depot.gz
```

<br>

No `apt`. No `brew`. No `pkg`. You download `.depot.gz` files and install them with `swinstall`. Each one has its own dependency chain. OpenSSL 1.0.2u -- that's end-of-life since 2019.


---

# What About Other Languages?

We need TLS, WebSocket, and JSON on both Solaris SPARC and HP-UX PA-RISC.

| Language | Solaris 11 SPARC | HP-UX 11.31 PA-RISC |
|----------|-----------------|---------------------|
| **Python** | 3.9 (ships with OS) | **2.7 only** (Python 3 never ported to PA-RISC) |
| **Java** | JDK 8-21 | Java 6 |
| **Rust** | Tier 3 (`sparcv9-sun-solaris`) | No LLVM backend for PA-RISC |
| **Zig** | Solaris removed (Oracle legal concerns) | C output only (no LLVM backend for PA-RISC) |
| **C** | GCC + Oracle Studio | GCC 4.2.3 |

Every modern language hits the same wall on HP-UX. C is the only option.

---
layout: statement
---

# Stage 5: Acceptance

"Fine. I'll write it in C."

---
layout: section
---

# Part 4
## The C Agent

---

# The Decision

Go is the right tool for 95% of our agent deployments.

For the remaining 5%, we need a language where:

<br>

- The compiler supports the target (GCC targets everything)
- No runtime to port (no GC, no goroutine scheduler, no async preemption)
- Vendored dependencies only (no package manager on Solaris SPARC or HP-UX)

<br>

If C doesn't work on an architecture, nothing does. GCC runs on Solaris SPARC and HP-UX. OpenSSL is already installed.

So we wrote the agent in C.

---

# Vendored Dependencies

No package managers on Solaris SPARC. Everything is vendored in the source tree:

<br>

| Library | Purpose | Why this one? |
|---------|---------|--------------|
| **wslay** | WebSocket framing | Mature, battle-tested, minimal |
| **tomlc99** | Config parsing | TOML compat with Go agent's config format |
| **cJSON** | JSON parsing | Lightweight, zero dependencies |
| **OpenSSL** | TLS | Already installed on every Solaris 11 box |

<br>

Third-party code compiles with relaxed flags (`-Wno-deprecated-declarations`).

Agent code compiles with strict flags: `-Wall -Wextra -Werror -pedantic -std=c99`.

---

# HP-UX: The Compatibility Minefield

HP shipped their own libc and stopped updating it in 2007. Functions that feel "standard" are actually POSIX.1-2008 or BSD extensions that HP never adopted:

<br>

| Function | Status on HP-UX 11.31 |
|---|---|
| `strnlen()` | POSIX.1-2008 -- HP's libc predates it |
| `strsep()` | BSD extension, never in POSIX |
| `rand_r()` | Missing |
| `strcasecmp()` / `strncasecmp()` | Missing |
| `strtok_r()` | Missing |


---

# Isn't a Network Facing C Program a Really Bad Idea?

<div class="flex gap-6 items-start">
<div class="flex-1">

Its not *that* bad...

We followed the **NASA Power of Ten** coding standard:

- **Bounded loops** -- fixed upper bounds via `*_MAX_*` constants
- **No recursion** -- every call graph is acyclic
- **No dynamic allocation after init** -- arena allocators only
- **Fixed-size buffers** -- no unbounded arrays
- **Assertions for preconditions**

<br>

**Tooling on platforms that support it:**
- ASAN + UBSan on Linux/macOS builds
- `cppcheck` static analysis
- `-Wall -Wextra -Werror -pedantic -std=c99`

</div>
<div class="w-60">

![NASA Mission Control](/images/nasa_mission_control.jpg)

<small>NASA Mission Control, Houston</small>

</div>
</div>

<!--
Strict flags for our code, relaxed for vendored third-party code.
-->

---

# Memory Management: Arena Allocators

No garbage collector. No `malloc` after init. Two arena allocators handle everything:

<br>

- **Message arena** (~64KB): reset after every WebSocket message
- **Session arena** (~128KB): reset on reconnection

<br>

Pointer bumps and bulk reset. No fragmentation, no leaks, total memory footprint known at startup.

Legacy systems have primitive `malloc` implementations -- fragmentation over weeks of uptime is a real risk. Arenas eliminate it by design.

---
layout: section
---

# Part 5
## What Did We Learn?

---

# If Go Says It Doesn't Support It...

<br>

...it probably doesn't support it.

<br>

Go's cross-compilation is genuinely amazing for supported platforms. For everything else, you need a different language.

One takeaway: **avoid CGO dependencies**. Pure Go cross-compiles with a one-liner. A single CGO dependency means you need a C cross-compiler, a sysroot, and platform-specific build scripts for every target. `CGO_ENABLED=0` keeps Go's best feature working. Don't give it up lightly.

---

# All Infrastructure Needs Protection

```mermaid {theme: 'dark', scale: 0.6}
gantt
    todayMarker off
    dateFormat YYYY
    axisFormat %Y
    section Hardware
        PA-RISC last chip        :done, pa, 2003, 2005
        SPARC T4 manufactured    :done, sp, 2011, 2017
    section Compilers
        GCC PA-RISC HP-UX        :done, gcc, 2003, 2008
        4ad/go SPARC fork        :done, 4ad, 2014, 2017
        gccgo maintained         :done, gccgo, 2015, 2022
```

The machines outlive the compilers. The compilers outlive the maintainers. The maintainers outlive the funding. But the machines keep running.

If you build infrastructure software, you will get this call. The question is whether you have an answer.


---
layout: center
---

# Live Demo: Compiling Go for Solaris SPARC

<br>

`GOOS=solaris GOARCH=sparc64 go build`

<br>

On modern Go. Not Go 1.8. Not gccgo. The real thing.

<!--
1. Show Go version
2. Cross-compile for solaris/sparc64
3. scp to SPARC T4
4. Run it
Have a pre-recorded backup ready.
-->

---
layout: center
class: text-center
---

# Questions?

<br>

**Sam @ Knocknoc**

<br>

Slides and links: <!-- TODO: add link to published slides -->

<!--
Backup question: "who here has had to support an architecture older than their interns?"
-->
