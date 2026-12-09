# RFC: Borrowed values (`lent T`) and invalidating methods

- **Author(s):** @pherrymason
- **Status:** Draft
- **Created:** 2026-11-23
- **Target:** the language specification, the compiler's move checker and the standard library
- **Release:** 0.6 (breaking).

---

## 1. Summary

1. Containers own their elements: they drop them when they are dropped and clone them when
   they are cloned.
2. Reading an element returns a **borrow**, written `lent T`: it can be read and modified, but
   it is never dropped and cannot become an owner. In C it is a `T*`.
3. Methods that can move or free the memory a borrow points into are marked `@invalidates`
   (`Vec::push`, `Vec::remove`, `Map::insert`...). Using a borrow after such a method was
   called on the place it came from is a compile error, reported by the move checker.
4. A reference that must be stored (in a struct, across calls that change the container) is a
   **handle** into a `Pool<T>`, not a borrow.

There is no borrow checker and no lifetimes: the compiler only tracks borrows held in local
variables, and only against the few methods that invalidate them.

## 2. Motivation

Zen C moves by default, like Rust. A type that needs dropping (it implements `Drop`, or one of
its fields does) is moved on assignment and on pass-by-value, and the source can no longer be
used, so there is exactly one owner:

```zc
struct Res { id: int; }
impl Drop for Res { fn drop(self) { println(f"  drop {self.id}"); } }

fn main() {
    let a = Res { id: 1 };
    let b = a;            // move: `b` owns it, `a` can't be used anymore
    println("end");
}
```

```
end
  drop 1    <- dropped once, for `b`
```

The standard containers don't follow these rules. Their elements live behind a `T*`, and what
is read out of them is a shallow copy that believes it owns the memory:

```zc
fn main() {
    let v = Vec<Res>::new();
    v.push(Res { id: 1 });
    v.push(Res { id: 2 });
    { let a = v.get(0); }
    { let b = v.get(0); }
    println("end");
}
```

```
  drop 1    <- `a` thinks it owns the element
  drop 1    <- so does `b`: double free
end
            <- element 2 is never dropped: leak
```

- `get`, `first`, `last`, `v[i]` and `for x in v` return owning copies: double free.
- `drop` frees the buffer but not the elements: leak. `clone` is shallow.
- `Map`, `Stack`, `Queue` and `Box` behave the same.
- User getters too: `fn get(self) -> Res { return self.v; }` copies `self.v` and the copy is
  dropped, while `let x = self.v;` moves it out.

With an element that owns heap memory (a `String` field), iterating a `Vec` twice reads freed
memory and the process aborts. The root cause is that `return self.data[i]` through a pointer
produces an owning copy; every accessor of the standard library is written that way.

This is issue zenc-lang-ce/zenc#8 (bug 28 of the tracker). It blocks containers of anything
that owns memory, which is most of what a program stores.

### Constraints

These were set in the discussion of the memory model and on Discord:

- No garbage collector, no reference counting (not even copy-on-write).
- No borrow checker: no lifetimes, no aliasing rules. A borrow checker by default was
  discarded by consensus.
- No hidden costs: reading a value never allocates behind the program's back.
- As few compiler changes as possible.

### Current rules

| Code | What happens today |
|---|---|
| `let x = h.r`, `let x = p.r` (`p` a pointer, including `self`) | move: the source is zeroed, later use is `Use of moved value` |
| `let x = arr[i]`, `let x = *p` | compile error (`Cannot move out of...`) |
| `return self.v`, `return self.data[i]` | owning copy: double drop |
| `v.get(i)`, `v[i]`, `for x in v`, `Map::get` | owning copy: double drop |
| a container going out of scope | its buffer is freed, its elements are not dropped |
| `a = Res { id: 2 }` | the old value of `a` is not dropped |

## 3. Detailed Design

### 3.1 Containers own their elements

A container drops each element when it is dropped, and `clone` clones each element. Removing
an element (`pop`, `remove`) moves it out and returns an owned `T`, as today.

Assigning to a variable or a field that holds a value needing drop drops the old value first
(`a = Res { id: 2 }` drops the previous `a`). This is needed anyway, and containers rely on
it when an element is overwritten.

A generic container needs to drop and clone a `T` whatever it is (`.drop()` does not compile
for `int`), so the compiler provides two intrinsics: `drop_in_place(p: T*)` and a generic
clone that copies a type without `Drop` and calls `clone` on one that has it.

### 3.2 `lent T`: a borrowed value

```zc
fn get(self, i: usize) -> lent T {
    return self.data[i];
}
```

A `lent T` is a borrow of a `T` that lives somewhere else. In C it is a `T*`; in Zen C it reads
and writes like a `T`:

```zc
let p = players.get(i);   // p: lent Player
p.hp -= 10;               // writes into the element inside `players`
println(f"{p.name}");
```

Rules:

1. **It is never dropped.** `let x = v.get(0);` does not drop `x` at the end of its scope.
2. **It cannot become an owner.** Turning it into a `T` that needs dropping is an error:
   `let y: Res = v.get(0);` or passing it where a `Res` is expected. Use `.clone()` for a copy,
   or `v.remove(0)` / `v.pop()` to take the element out. A type without `Drop` is copied:
   `let n: int = v.get(0);` and `let pt: Point = v.get(0);` are fine.
3. **Returning a place as `lent` does not move it.** `return self.data[i]` in a `-> lent T`
   method borrows the element; the container keeps it.
4. **One kind, mutable.** There is no read-only borrow: without a borrow checker it would add
   no safety, and it would need `const self`, which Zen C does not have.
5. **Allowed anywhere a type is**, including fields and generic arguments (`Option<lent V>`).
   A borrow stored in a struct field is not tracked by section 3.3; handles (section 3.4) are for
   references that must be stored.

A parameter can be `lent T` too, so a function can accept a borrow without taking ownership:
`fn print_player(p: lent Player)`.

### 3.3 Invalidating methods

Without a borrow checker, nothing stops a borrow from outliving the memory it points into:

```zc
let p = players.get(0);
players.push(other);   // the Vec may reallocate its buffer
p.hp -= 1;             // p points at freed memory
```

To catch this, the compiler does not need to know which methods read (that is what `&` and
`&mut` or `const self` are for). It only needs to know which ones destroy or move the memory a
borrow points into, and there are few: those that grow, shrink or reorder a container's
storage. The standard library marks them:

```zc
impl Vec<T> {
    @invalidates
    fn push(self, item: T) { ... }

    fn get(self, i: usize) -> lent T { ... }   // reading doesn't invalidate
}
```

The rules:

1. **A `lent` local remembers where it came from**: the place it was borrowed from
   (`players`, `self.items`, `world.players`).
2. **Calling an `@invalidates` method on a place invalidates every borrow that came from that
   place or from inside it.** `inv.items.push(x)` invalidates a borrow taken from `inv.items`;
   an invalidating method of `inv` invalidates borrows taken from `inv.items` too.
3. **Using an invalidated borrow is an error**, like using a moved value. Only uses *after* the
   call count; branches and loops are handled as the move checker handles them: if a borrow is
   invalidated on one path, using it after the paths join is an error.
4. **The mark propagates, like `Drop`.** A method that calls an invalidating method on a field
   of `self` is invalidating; a function that calls one on a parameter invalidates that
   parameter at its call sites. The compiler infers this; only the containers of the standard
   library are marked by hand.

```zc
impl Inventory {
    fn add(self, it: Item) { self.items.push(it); }   // inferred: invalidating
}

let first = inv.items.get(0);
first.count += 1;    // ok
inv.add(sword);
first.count += 1;    // error: `first` was invalidated by `inv.add`
```

```
error: use of `first` after it was invalidated
  --> game.zc:5:5
   |
5  |     first.count += 1;
   |     ^ here
   |
   = note: `first` borrows from `inv.items` (line 2)
   = note: `inv.add` can move the elements of `inv.items` (it calls `Vec::push`)
   = help: borrow again after the call, or keep a handle instead
```

This reuses the move checker: "use of moved value" becomes "use of invalidated borrow". It does
not see borrows stored in struct fields, nor two pointers to the same container.

The standard library marks:

| Container | `@invalidates` |
|---|---|
| `Vec` | `push`, `insert`, `remove`, `pop`, `pop_opt`, `clear`, `append`, `grow`, `grow_to_fit`, `free` |
| `Map` | `put`, `remove`, `free` (and the internal `_resize`) |
| `Stack`, `Queue` | every method that adds or removes elements |
| `String` | every method that changes its length or capacity (`append`, `push_rune`, `insert_rune`, `remove_rune_at`, `reserve`...) |

### 3.4 Handles for stored references

A reference that has to be stored, or kept across calls that change the container, is a
handle: an index and a generation, not an address. `std/pool.zc` adds `Pool<T>`:

```zc
let pool = Pool<Res>::new();
let h = pool.insert(Res { id: 3 });   // Handle { index, gen }
match pool.get(h) {                    // Option<lent Res>
    Some(r) => { r.id += 1; },
    None => {}                         // removed since: never garbage
}
pool.remove(h);
```

The pool can reallocate freely, a stale handle gives `None` instead of dangling, and it is
library code only. Each access is a lookup.

### 3.5 The standard library's API

| API | Today | Proposed |
|---|---|---|
| `v[i]`, `get`, `first`, `last` | owning copy | `lent T` |
| `Map::get` | `Option<V>` (owning copy) | `Option<lent V>` |
| `get_ref`, `Box::get` | `T*` | `lent T` |
| `for x in v` | owning copy | `lent T` |
| `pop`, `remove` | owned `T` | unchanged |
| `drop` / `clone` | buffer only / shallow | per element |

### 3.6 Can be added later without breaking this

- **Read-only borrows** (Rust's `&`, Nim's `lent` vs `var`): needs `const self` across the
  standard library and user code, and adds no memory safety without a borrow checker. `lent`
  can split into two kinds later.
- **Borrows tied to their source** (D's `return ref`, clang's `[[lifetimebound]]`): the
  signature says which argument a returned borrow depends on, and the compiler rejects a borrow
  that outlives it, such as one of a local returned from a function or one stored in a
  longer-lived struct.
- **Invalidation per field.** Rule 2 of section 3.3 invalidates every borrow that came from a
  place. A method can only move what is behind a pointer field, so the compiler could remember
  which field a borrow goes through (`data` for `Vec::get`) and invalidate only the borrows
  that go through the fields the method touches. A borrow of an element of `inv.items` would
  then survive `inv.rename(...)`. It rejects fewer valid programs and changes no rule for the
  programs that already compile.
- **Stable containers** (Jai's bucket array, Zig's `SegmentedList`, `std::deque`): containers
  that grow by blocks, so a borrow survives `push`. A complement to `Vec`.
- **Debug-mode checks** (Vale, Swift, Inko): in debug builds a container counts its live
  borrows and an invalidating call aborts if one is alive.

### 3.7 Impact

- **Compiler:** the `lent` type (a pointer in C, used like a value: implicit dereference on
  read and write); invalidation tracking in the move checker, the `@invalidates` attribute and
  its inference; `drop_in_place` and a generic clone; assignment dropping the old value.
- **Standard library:** the API above for `Vec`, `Map`, `Stack`, `Queue`, `Box` and `String`,
  per-element `drop` and `clone`, the `@invalidates` marks, and `Pool<T>`.
- **Generated C:** a `lent T` is a `T*`; no runtime checks are added.
- **Performance:** reading an element no longer copies it; `Pool<T>` adds a lookup per access
  where it is used.

### 3.8 Migration

This is a breaking change for 0.6:

- Taking an owned value out of an accessor needs `.clone()` (or `remove`/`pop`) when the type
  needs dropping. The error names both. `Vec<int>`, `Vec<Point>` and other containers of types
  without `Drop` keep working unchanged.
- Code that kept the result of `get` across a `push` gets a compile error instead of a
  dangling pointer.
- A user getter written `fn get(self) -> T { return self.v; }` for a type with `Drop` becomes
  an error that suggests `-> lent T` or `.clone()`.

## 4. Drawbacks

- Borrows held in struct fields, or reached through two different pointers to the same
  container, are not checked: they can still dangle, as any `T*` can today.
- Calls whose body the compiler cannot see (function pointers, `extern` functions, trait
  objects) need a rule (see the unresolved questions).
- A new type and a new attribute in the language.

## 5. Alternatives Considered

- **Deep copy on read (C++).** `let x = v[0]` calls `clone`. Proposed on Discord as the
  simplest option. Rejected: any read can allocate without it being visible.
- **No ownership (C, Odin, Zig).** Containers own nothing and the program frees with `defer`.
  Rejected: it abandons the move semantics Zen C already has for variables.
- **Reference counting or copy-on-write (Swift, PHP).** Rejected: runtime cost on every copy,
  and too close to a garbage collector.
- **A borrow checker (Rust).** Rejected by consensus: lifetimes and aliasing rules are what Zen
  C wants to avoid.
- **Raw pointers (today's `get_ref`).** No compiler help at all, and the API splits into
  `get` and `get_ref`.
- **Moving on last use (Nim).** Its fallback is a hidden deep copy; without it, it adds
  nothing over moves.
- **Invalidation by any mutation** (the C++ Lifetime profile, P1179). Invalidates a borrow on
  any call that modifies its container. It needs to know which methods modify, so `const self`
  everywhere; `@invalidates` only needs to know the few that move or free the storage.
- **Scoped borrows** (Swift's `_read`/`_modify`, Hylo, Mojo). A borrow lives only in a block
  that cannot touch the container: no dangling, but new syntax, and a borrow cannot leave the
  block.
- **Named ties in the signatures.** Proposed on Discord: a struct declares a tie and puts it
  on the field that points at movable memory (`struct String<'a> { data: 'a char*; ... }`), a
  method that returns a reference into it says so (`-> 'a &char`), and a method that can move
  it is marked `kills<'a>`. It is the rule of section 3.3 with the origin written by hand, and
  it is more precise: a reference to another field survives the call. Rejected as the starting
  point: the tie is a lifetime parameter in all but name, and it spreads to every struct and
  function that holds or returns such a reference, which is what this RFC avoids by keeping
  the origin in the compiler and only for locals. Its precision can be had without the syntax
  (see "Invalidation per field" in section 3.6).
- **Regions chosen by the compiler.** Each value is allocated in an arena picked from where it
  is used: an element is placed in its container's region, and a value returned to the caller
  is copied into the caller's region. Rejected: returning a value copies it without the
  program saying so, and it replaces `Drop` and moves instead of completing them.
- **Linear types and regions** (Austral). Leaks and dangling become compile errors, at the cost
  of no implicit drop at all: a different language from today's Zen C.
- **Intrusive weak references.** Each slot keeps the references that point at it and nulls
  them on removal. It needs copy and move hooks to relink them; Zen C's moves are `memcpy`.
  Handles detect the same staleness with a generation number.
- **Doing nothing.** Containers of values that own memory keep freeing their elements twice
  or not at all, and every program works around it with raw pointers and manual `free`.

## 6. Prior Art

- **Nim** has `lent T` for borrowed return types and `sink T` for consumed parameters, with
  move semantics and destructors; it forbids `lent` in object fields.
- **C++** documents, for each container operation, which iterators and references it
  invalidates (`std::vector::push_back` may invalidate all of them). `@invalidates` turns that
  table into something the compiler checks, for borrows held in locals.
- **Rust** gets the same guarantee, and more, from a borrow checker with lifetimes.
- **Vale** and **Swift** check at run time (in debug builds) that a borrowed container is not
  modified; **Hylo** and **Swift** limit borrows to a block.
- **Generational handles** are common in C, game engines and ECS libraries (slotmap in Rust).
- **Ship** and **OxCaml** mark values as `local` or `global`: a `local` value cannot escape, so
  it cannot be returned as `global`, stored in a `global` struct or captured by a closure that
  outlives the call. The check follows data flow ("returns `user`, which may be local") and needs
  no lifetimes; a mode variable ties a result to one argument.

## 7. Unresolved Questions

- **Names:** `lent`, `ref`, `borrow`? `@invalidates`?
- **Checking the marks:** a hand-written mark can be forgotten, and a missing one is a silent
  hole. In the standard library every reallocation and every `free` assigns a pointer field of
  `self` (`self.data = realloc_n<T>(...)`, `self.data = NULL`), so the compiler could treat a
  method that assigns a pointer field of `self` as invalidating, and keep `@invalidates` for
  the methods that destroy or shift elements in place (`remove`, `pop`, `clear`). The cost is
  false errors on types whose pointer fields are links and not storage: appending to a linked
  list assigns `self.tail`, and no node moves. Should this be the rule (with a way to opt
  out), only a warning inside the standard library, or left out until invalidation is tracked
  per field?
- **Per-parameter marks:** inference covers user code; does the standard library need to mark
  parameters other than `self` (`@invalidates(v)`)?
- **Unknown callees:** should a call through a function pointer, an `extern` function or a
  trait object invalidate every borrow from the places passed to it (safe, noisy), or none
  (quiet, unsafe)?
- **Iteration:** should `for x in v` borrow by default, with `v.drain()` to consume?
- **Reordering:** `sort` and `swap` move elements inside the buffer without freeing it. A borrow
  stays valid memory but points at another element. Mark them `@invalidates`?
- **`take` / `replace`** helpers to move a value out of a slot, leaving another in its place?
- **Typed handles:** `Handle<T>`, so a handle cannot be used with a pool of another type?
- **`ref` bindings:** `match` already has `Some(ref v)`; should it produce a `lent T`?
- **Escaping borrows:** rule 5 of section 3.2 allows `lent` in fields, and section 3.3 does not
  track a borrow stored there. Should a `lent` instead be unable to escape, as a `local` value
  in Ship? A value that comes from a `lent` is a `lent`; it can be passed as a `lent` argument
  and returned as `-> lent T`, but not stored in a field of a struct that owns its fields, nor
  captured by a closure that is stored or returned (such a closure would be a `lent` itself).
  References that must be stored use handles (section 3.4). Starting with the restriction and
  lifting it later breaks nothing; adding it after 0.6 would.
- **Source of a returned borrow:** section 3.3 knows where `players.get(i)` comes from, but not
  where a free function's result does:
  ```zc
  fn find(w: lent World, name: string) -> lent Player { ... }
  let p = find(world, "x");   // borrows from `world`?
  world.players.push(q);      // should invalidate `p`
  ```
  The compiler could infer it from the body, as it infers `@invalidates`: a returned `lent`
  must come from a `lent` parameter or from `self`, the function records which ones, and at
  the call site the borrow takes the matching arguments as its source. Returning a borrow of a
  local would be an error. This is the "borrows tied to their source" of section 3.6, inferred
  instead of written in the signature. Part of 0.6, or later?
- **Threads:** out of scope; a borrow shared with another thread is not tracked.
