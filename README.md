# core

Ura’s standard library: strings, arrays, maps, I/O, heaps, and a small worker pool.

```
  your program
       │
       ▼
  ┌─────────┐     ┌─────────┐
  │  @/core │────▶│  @/cstd │  (libc)
  └─────────┘     └─────────┘
       │
       ├── String / Array / Map / Set
       ├── io::out  io::err  io::input
       ├── Heap / Arena
       └── Pool
```

## Install

```
ura install core
```

In `ura.lock`:

```
@dep core
  @url "https://github.com/uranest/core"
  @version "0.0.1"
@end
```

## Hello

```ura
use "@/core"

fn main() i32:
    io::out($"hello, {io::CYAN}ura{io::RESET}\n")
    return 0
```

## Array and String

```ura
use "@/core"

fn main() i32:
    nums Array<i32>
    nums.push(1)
    nums.push(2)
    nums.push(3)

    name String = String::create("ada")
    io::out($"{name} has {nums.size} numbers\n")
    return 0
```

## Map and Set

Keys need `==` and `<` (numbers and `String` already do).

```ura
use "@/core"

fn main() i32:
    ages Map<String, i32> = Map<String, i32>::create()
    ages.put(String::create("ada"), 36)
    ages.put(String::create("grace"), 85)

    match ages.get(String::create("ada")):
        case some(n): io::out($"ada is {n}\n")
        case none():  io::out("missing\n")

    tags Set<i32> = Set<i32>::create()
    tags.add(1)
    tags.add(2)
    return 0
```

## What’s inside

| Path | Role |
|---|---|
| `core/string.ura` | `String` |
| `core/array.ura` | `Array<T>` |
| `core/map.ura` / `set.ura` | ordered map / set |
| `core/io.ura` | print, colors, input |
| `core/heap.ura` | heap + arena |
| `core/pool.ura` | `Pool::async` / `Pool::sync` |
| `core/os.ura` | argc / argv |
| `core/spec.ura` | `Maybe`, `Promise`, `Status` |

## See also

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- C bindings: [uranest/cstd](https://github.com/uranest/cstd)
- Agent notes: [uranest/agent](https://github.com/uranest/agent)
