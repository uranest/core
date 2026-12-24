<p align="center">
  <img src="assets/logo.png" width="110" alt="Ura">
</p>

<h1 align="center">ura-core</h1>

<p align="center">
  The core of <a href="https://github.com/uranest/ura">ura</a>: growable arrays, strings, maps, files, promises and the command line.<br>
  Load it with <code>use "@/core"</code>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="version 0.0.1">
  <img src="https://img.shields.io/badge/ura-standard%20library-2F74E8" alt="ura standard library">
  <img src="https://img.shields.io/badge/depends%20on-cstd-2F74E8" alt="depends on cstd">
  <img src="https://img.shields.io/badge/written%20in-ura-2F74E8" alt="written in ura">
</p>

---

## At a glance

```ura
use "@/core"

struct Player:
    name String
    score i32

operator = (left &Player, right &Player):
    left.name = right.name
    left.score = right.score

fn main() i32:
    names Array<String> = ["ada", "grace", "linus", "ken"]
    players Array<Player>
    for name in names:
        p Player
        p.name = name
        p.score = name.size() * 25
        players.push(p)

    best Player = players.first()
    for p in players:
        if p.score > best.score:
            best = p
        io::out($"{p.name.upper()} {p.score}\n")

    title String = String::new("winner: ") + best.name
    io::out($"{title} ({title.size()} chars)\n")
    best.name.reverse()
    io::out($"reversed: {best.name}\n")
    return 0
```

<table>
<tr><th>Output of <code>ura run</code></th><th>What it shows</th></tr>
<tr>
<td>

```
ADA 75
GRACE 125
LINUS 125
KEN 75
winner: grace (13 chars)
reversed: ecarg
```

</td>
<td>

- an array literal becomes an `Array<String>`
- `for x in array:` walks any collection
- `operator =` decides how a struct is copied
- `+` and `upper` return new strings, `reverse` mutates in place
- everything is freed at the end of `main`, no `free` call

</td>
</tr>
</table>

## Install

```
ura install core
```

Then load it:

```ura
use "@/core"
```

## Layout

```
_.ura                 entry
types/                Maybe, Promise, Mem, errnoText, max, min
memory/
  raw/                Raw
  heap/               Heap, alloc in mem.ura
container/
  array/              Array, _.ura view.ura edit.ura mem.ura
  string/             String, _.ura view.ura edit.ura ops.ura fmt.ura
  range/              Range
  map/                Map, _.ura view.ura edit.ura mem.ura tree/
  set/                Set, _.ura view.ura edit.ura
sys/
  io/                 out, err, readline
  os/                 argc, argv
  sync/               Mutex, Cond
  thread/             Thread
  pool/               Pool, methods in new/work/proc/run
  fs/                 File, Stat, methods in open/io; mod fs
  net/                Address, Socket, Server
  time/               Clock, sleep, now
  process/            Process, run, env
```

## API quick reference

| Module | Import | Key types and functions | Notes |
|---|---|---|---|
| array | `use "@/core"` | `Array<T>`, `push`, `insert`, `pop`, `first`, `last`, `size`, `reverse`, `[i]` | grows by `size * 2 + 2` |
| map | `use "@/core"` | `Map<K,V>`, `put`, `get`, `keys`, `order`, `remove`, `contains`, `clear`, `=`, `[]=` | red-black tree; K needs `<` and `==`; `keys` is sorted; `order` is insertion order; `=` copies every entry; `ages["ada"] = 36` writes through `put` |
| set | `use "@/core"` | `Set<T>`, `add`, `remove`, `contains`, `clear`, `=` | thin on `Map<T, bool>`; `=` copies every value |
| string | `use "@/core"` | `String`, `String::new`, `+`, `upper`, `trim`, `find`, `replace`, `substr`, `startsAt`, `to<T>()`, `hex()`, `hexText(n)` | `struct String from Array<char>`; `hex` reads hex digits, `hexText` writes them |
| range | `use "@/core"` | `Range::new(0, 10)`, `Range::new(0, 10, 2)` | counts down when `stop < start` |
| types | `use "@/core"` | `Maybe<T>`, `Promise<T>`, `Status`, `errnoText`, `max::i32Type`, `min::i32Type` | `Promise` is `pending`, `ok(value)`, or `fail`. `Status` is `pending`, `ok()`, or `fail`. `max` / `min` hold each integer width's edges |
| fs | `use "@/core"` | `File::open`, `File::create`, `File::append`, `fs::mkdir`, `fs::exists`, `fs::isFile`, `fs::isDir`, `fs::list`, `fs::walk`, `fs::stamp`, `fs::join`, `fs::dirName`, `fs::baseName`, `fs::real`, `fs::relative`, `Stat::new`, `Stamp::new`, `changed` | methods return `Promise`; `fs::walk` lists files under a folder; `Stamp` watches file times |
| net | `use "@/core"` | `Address`, `Socket`, `Server`, `Watch` | TCP helpers; `Watch` polls many fds |
| time | `use "@/core"` | `time::Clock`, `time::sleep`, `time::now` | `mod time` |
| process | `use "@/core"` | `Process::new`, `run`, `spawn`, `env::get`, `env::home`, `exit`, `fatal` | `fork` / wait wrappers; `spawn` runs a path with args; `fatal` writes the message and stops |
| os | `use "@/core"` | `os::argc`, `os::argv`, `os::cwd`, `os::self` | `mod os`; `argv` is an `Array<String>`; `os::self` is this program's path |
| io | `use "@/core"` | `io::out(text)`, `io::info(text)`, `io::warn(text)`, `io::err(text)`, `io::fatal(why)`, `io::paint(on, color, text)`, `io::paintDim(on, text)`, `io::readline()` | `mod io`; `info`/`warn`/`err` write a colored line on a tty; `fatal` writes the reason and stops; `paint` wraps text in bold color when `on` |
| memory | `use "@/core"` | `Raw<T>`, `Heap::new`, `Heap::arena` | `Raw` allocates; `Heap::arena` is the bump heap |
| sync | `use "@/core"` | `Mutex::new`, `lock`, `unlock`, `tryLock`, `Cond::new`, `wait`, `signal`, `broadcast` | OS lock hidden behind Ura types |
| thread | `use "@/core"` | `Thread::start`, `join` | one OS thread |
| pool | `use "@/core"` | `Pool::thread`, `Pool::process`, `submit`, `wait`, `close` | threads or forked children |

<details>
<summary><b>Array&lt;T&gt;</b>: every method</summary>

| Method | Returns | Does |
|---|---|---|
| `push(value T)` | | adds at the end, growing when full |
| `insert(index i32, value T)` | | shifts the rest one place right |
| `pop()` / `pop(index i32)` | `T` | removes and returns the last / the one at `index` |
| `remove(index i32)` | | drops the element at `index` |
| `at(index i32)` | `T` | a copy, or a zeroed `T` when out of range |
| `first()` / `last()` | `&T` | a reference to the first / last element |
| `front()` / `back()` | `T` | a copy of the first / last element |
| `[index]` | `&T` | a reference, to read or write |
| `size` / `size()` / `len()` | `i32` | number of elements |
| `capacity` | `i32` | slots allocated |
| `isEmpty()` | `bool` | `size() == 0` |
| `reverse()` | | in place |
| `reserve(cap i32)` | | allocates at least `cap` slots |
| `resize(size i32)` | | grows or shrinks, dropping removed elements |
| `clear()` | | drops every element, keeps the memory |
| `for x in array:` | | `operator in` gives each element |

</details>

<details>
<summary><b>String</b>: every method</summary>

| Method | Returns | Does |
|---|---|---|
| `String::new(text i8[])` | `String` | from a C string |
| `String::new(number i32)` | `String` | the number's digits |
| `+ text` / `+ other` | `String` | a new joined string |
| `+= text` / `+= other` | | appends in place |
| `==` `!=` `<` `>` | `bool` | compares with a String or a C string |
| `compare(other &String)` | `i32` | `<0`, `0` or `>0` |
| `find(text)` | `i32` | first index, or `-1` |
| `contains(text)` / `startsWith(text)` / `startsAt(at, text)` / `endsWith(text)` | `bool` | `startsAt` matches from index `at` |
| `substr(start i32, length i32)` | `String` | a slice |
| `upper()` / `lower()` | `String` | |
| `trim()` | `String` | without spaces, tabs and newlines at both ends |
| `replace(old, fresh)` | `String` | every occurrence |
| `repeat(times i32)` | `String` | |
| `to<T>()` | `T` | `text String = "-42"` then `text.to<i32>()` gives `-42` |
| `chars()` | `i8[]` | a C string, for C functions |

Every `Array<char>` method works on a `String` too, including in-place `reverse()`.

</details>

<details>
<summary><b>Range, Promise, File, Os, memory</b></summary>

| Symbol | Does |
|---|---|
| `Range::new(start, stop)` | `start, start+1, ... stop-1`, or downwards when `stop < start` |
| `Range::new(start, stop, step)` | with any step |
| `Promise<T>` | `pending()`, `ok(value)`, or `fail(text)` |
| `Status` | `pending()`, `ok()`, or `fail(text)` |
| `errnoText(call)` | OS failure text for `Promise::fail` and `Status::fail` |
| `File::open(path)` | open an existing file for read |
| `File::create(path)` | create or replace, then write |
| `File::append(path)` | open for write at the end |
| `file.read(size)` / `readline()` / `readfull()` | `Promise<String>` |
| `file.write(text)` | `Promise<i32>` |
| `file.close()` | close the handle |
| `os::argc` / `os::argv` | the command line, as `i32` and `Array<String>` |
| `Heap::new()` / `Heap::arena()` | a general heap, or an arena; both take a lock around alloc, reset, and release |
| `heap.reset()` / `heap.cap(n)` | reuse arena bytes; `cap` stops growth past `n` bytes |
| `Pool::thread(n)` | `n` worker threads |
| `Pool::process(n)` | fork up to `n` children for `@run` jobs |
| `pool.submit(job)` / `pool.wait()` / `pool.close()` | queue a job, wait for idle, stop the workers |
| `Raw<T>::alloc(count)` | `count` zeroed `T`s on the heap |
| `Raw<T>::one()` | one zeroed `T`, as `Maybe<&T>` |
| `Raw<T>::copy(dst, src, count)` | copies `count` elements |
| `Raw<T>::release(data)` | frees what `alloc` gave |

</details>

## Memory layout

```
Array<T>                                   String  (struct String from Array<char>)
┌──────────────┐                           ┌──────────────┐
│ data   T[]  ─┼──► [ t0 | t1 | t2 | · · ] │ data  char[]─┼──► [ g | r | a | c | e | · · ]
│ size   i32   │     used: size            │ size i32   5 │
│ capacity i32 │     allocated: capacity   │ capacity 12  │
└──────────────┘                           └──────────────┘
                                             same fields and methods as Array<char>,
                                             plus the text methods above
```

- **A literal is filled with `push`.** `[1, 2, 3]` becomes three `push` calls. `push` grows with `reserve(size * 2 + 2)`.
- **Values own, references borrow.** `b = a` copies through `operator =`. A temporary, like the result of `+`, is moved instead of copied.
- **Drop at the end of the block.** Every `Array` and `String` is freed when its block ends, in reverse order.

## The ura standard library

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ecosystem-dark.svg">
  <img src="assets/ecosystem-light.svg" alt="A project depends on ura-core, ura-cstd, ura-math and ura-graphics">
</picture>

| Repo | Version | What | Depends on |
|---|---|---|---|
| **ura-core** | 0.0.1 | Array, String, Range, Promise, File, fs, net, time, process | cstd |
| [ura-cstd](https://github.com/uranest/cstd) | 0.0.1 | C library symbols, `libm` | nothing |
| [ura-graphics](https://github.com/uranest/graphics) | 0.0.1 | SDL2, raylib, OpenGL | core |

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

- [Atelier](https://github.com/mohammedhrima/ura-booking) — Open studios, held sessions, and notes.
- [calc](https://github.com/mohammedhrima/ura-calc) — A tiny calculator: type an expression, see the tree, get the result.
- [chatroom](https://github.com/mohammedhrima/ura-chatroom) — TCP chat: one server, many clients.
- [donut](https://github.com/mohammedhrima/ura-donut) — Spinning ASCII donut in the terminal.
- [pacman](https://github.com/mohammedhrima/ura-pacman) — Close-up maze chase with BFS ghosts.
- [snake](https://github.com/mohammedhrima/ura-snake) — Grid snake with smooth cell-to-cell motion.
- [tetris](https://github.com/mohammedhrima/ura-tetris) — Falling blocks from a shuffled bag.
- [raytracer](https://github.com/mohammedhrima/ura-raytracer) — Progressive path tracing in an SDL2 window.

---

<p align="center">
  Part of <a href="https://github.com/uranest/ura">ura</a> · <a href="https://uranest.github.io/website">website</a> · <a href="https://github.com/uranest">repos</a>
</p>
