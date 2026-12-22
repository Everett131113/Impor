# I built a programming language from scratch at 13. The language was the easy part.

*A first-person draft. Post it from your own account — nobody should post this for you.*

---

I am 13. I have no phone, no funding, no team, and nobody around me programs. Over the past months
I wrote a programming language called Impor (I++): lexer, parser, bytecode VM, generational GC,
arbitrary-precision integers, Unicode tables, FFI, a package manager, and a website. It compiles
programs into single self-contained Windows `.exe` files of about 100 KB, with no Python, no Node,
no JVM, no DLLs.

This post is not an announcement. It is a report on what was hard, what I got wrong, and one
mistake I think most people make when they build something and then try to get anyone to use it.

## The shape of it

- Front end: recursive descent that emits bytecode directly — there is no AST in the C core.
- Runtime: NaN-boxed 64-bit values, pooled allocator with 14 size classes, generational mark-sweep
  GC with a pointer-hash dirty set and write barrier.
- Numbers: int32/double fast paths, overflow falls through to a 32-bit-limb bignum with Knuth D
  division and infinite-width two's-complement bitwise ops.
- Text: my own Unicode 15.1.0 tables, 210,360 codepoint records, full case folding, NFKC/NFKD.
- Conformance: 167/167 of my own official test programs pass on the C core.
- Packaging: `hello.impor` → a 105 KB `.exe` that runs on a machine with nothing installed.

Measured on my laptop (Ryzen 5 7520U, 15 GB RAM, Windows 11, no discrete GPU):

| Thing | Number |
| --- | --- |
| `fib(25)` recursive | 163.7 ms |
| 1,000,000-iteration `while` loop | 365.3 ms |
| Compiler throughput | ~46,300 compiles/sec (tiny files) |
| Full conformance sweep | 167 programs, 0 failures |
| Smallest shipped demo binary | ~105 KB |

Those numbers are not impressive next to CPython, let alone C. I will get to that.

## Three things that were genuinely hard

**1. Booting without a bootstrapper.** The compiler is written in C and also compiles itself. The
first version of each feature had to be written in the *old* language, tested, and only then could
the new one take over. When the two disagree, you cannot tell which one is lying. I keep
`.prev_green` copies of every working compiler binary, because "it compiled yesterday" is not a
reproducible state unless you saved the binary that did it.

**2. Emitting bytecode without an AST.** Skipping the AST makes the front end small and fast, and
makes error messages worse. Every time I wanted a better diagnostic — "did you mean `len`?" — I
had no tree to walk, so I had to bolt the information onto the compile pass itself. If I started
again I would still skip the AST, but I would design the diagnostic hooks *first*, not last.

**3. Unicode is not a detail.** 210,360 codepoint records, and the moment you support full case
folding you discover that `len("😀") == 1` and that normalization changes string identity. I
generated the tables from source data with a script, and when the script and the runtime disagreed,
the runtime was right and the script was wrong — twice.

## The mistake worth writing about

For weeks I believed my dictionary type had no `keys()` method. I even wrote it into my own
documentation: "dictionaries have no `keys()`". Then someone asked me to prove it, and it turned
out `keys()` had been there the whole time, along with `values()`, `items()` and `has()`, all
preserving insertion order.

What happened: I tried `keys(d)` — a function call — and got "name not defined". I never tried
`d.keys()`. I had confused **"I could not find the entry point"** with **"the capability does not
exist"**, and then I wrote the wrong conclusion into a document that other people would read.

That is the same mistake people make about software they do not use: they fail to find the way in,
and conclude the thing is missing. It is also why I now generate my documentation from the
compiler's own tables — 243 builtins and 56 methods, exported by script, every example executed
before it is published, with a public errata block on the page itself. If a claim about my own
project can be wrong for weeks, a claim in a README can be too.

I also added Levenshtein suggestions to `NameError` because of this: `strjoint` now says
`strjoin, strcount`, and `lengh` says `len`. It is a small feature, but it is the difference
between a user finding the entry point and quietly leaving.

## What the language being finished does not buy you

Here is the part I did not understand when I started. Everything above — the VM, the GC, the
bignum, the conformance suite — gets you a language. It does not get you a single user.

Current, honest numbers for my project:

- GitHub stars across six repositories: **1**
- Total release downloads across all versions: **44** (some of them mine, some crawlers)
- Issues opened by strangers: **0**
- Articles about it written by anyone else: **0**

Meanwhile I had spent months on benchmarks, keyword lists, and page design. None of that is
discovery. Discovery is unglamorous: an English README, one page that runs code in a browser with
no install, one article someone else might link to, and one tool a non-programmer can use.

And the one thing I cannot skip: the language has to be *worth* the switch. "My syntax is
Python-like" is not a reason. My best candidate is narrower and more boring — **the output assumes
less about the machine than everything around it.** One file, no runtime, no dependency tree, no
package manager on the user's side. A script that becomes a 105 KB executable you can hand to
someone on a USB stick. That is a real property, and it is the only one I have that a big language
cannot easily copy without giving up something it needs.

## What I would tell someone starting today

1. **Decide what your language refuses to need.** That single decision produces more design than
   any feature list.
2. **Ship a way to run it in 30 seconds** before you ship a benchmark.
3. **Generate your docs from the implementation** and execute every example. Your memory of your
   own project is not a reliable source.
4. **Do not confuse unfindable with absent.** Check the entry point twice before you write it down
   as a limitation — and when you were wrong, publish the correction where you published the claim.
5. **Measure before you claim.** I removed a speculative-decoding optimization from a sibling
   project after measuring it: it was a slowdown on my hardware. Most clever ideas die on contact
   with a timer, and that is a good thing.

I am still at 0 external users, so treat this as a field report from the middle of the problem,
not advice from the other side. If you want to poke holes in it: the English entry point is
`github.com/Everett131113/impor-core`, and the in-browser runner needs no account and no install.

— Everett131113
