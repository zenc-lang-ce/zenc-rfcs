# RFC: `Option<T*>` is a pointer

- **Author(s):** @pherrymason
- **Status:** Draft
- **Created:** 2026-11-28
- **Target:** the layout of `Option<T>` in the compiler; `std/option.zc` keeps its API
- **Release:** 0.6 (the size and the C type of `Option<T*>` change)

---

## 1. Summary

An `Option` of a pointer is stored as the pointer itself: `None` is the null pointer and
`Some(p)` is `p`. `Option<T*>`, `Option<string>` and `Option<fn*(...)>` take the size of a
pointer, and their C type is that pointer type, so they cross into and out of C as one. The
API of `Option` does not change. A pointer that may be absent can then say so in its type at
no cost, which today it cannot.

## 2. Motivation

### A pointer that may be absent says nothing about it

In Zen C, as in C, every pointer may be null. A function that may find nothing returns a
pointer and documents that it may be null:

```zc
// Returns null when there is no user with that name.
fn find_user(users: Vec<User>*, name: string) -> User* { ... }

let u = find_user(&users, "ada");
println(f"{u.age}");          // compiles; crashes when there is no "ada"
```

The type is the same as the one of a function that never returns null, so neither the reader
nor `zc check` can tell the two apart.

`Option` exists to say "this may be absent", and the standard library uses it for values
(`Vec::pop`, `Map::get`...). For a pointer it is not used, because it is not free:

```zc
struct Option<T> {
    is_some: bool;
    val: T;
}
```

`Option<User*>` is 16 bytes on a 64-bit target (the `bool`, 7 bytes of padding and the
pointer) where the pointer is 8, and its C type is a struct. So:

- it doubles the size of every field, array element and `Vec` element that holds one;
- it cannot be passed to, or returned from, a C function that takes or returns a pointer that
  may be null, which is most of them (`getenv`, `strchr`, `fopen`, `malloc`...);
- it stores the same fact twice: a `None` holds `is_some == false` and a value that means
  nothing, a `Some` holds `true` and a pointer that, in practice, is never null.

The outcome is that code uses bare pointers for "maybe absent", and the absence is only in
the comments.

### What this RFC gives

```zc
fn find_user(users: Vec<User>*, name: string) -> Option<User*> { ... }

let u = find_user(&users, "ada");
println(f"{u.unwrap().age}");     // the absence is in the type: it has to be handled
```

with exactly the C of the version with a bare pointer: an `Option<User*>` is a `User*`.

And a C function whose result may be null can be declared as such:

```zc
extern fn getenv(name: const char*) -> Option<char*>;

let home = getenv("HOME").unwrap_or("/");
```

This RFC does not make pointers non-nullable: a `T*` may still be null, as today. It is the
step that makes `Option<T*>` usable; whether a bare pointer should stop being nullable is a
separate question (see 5 and 7), and it needs this one first.

## 3. Detailed Design

### 3.1 Which types

A type is **pointer-like** when the null pointer is one of its values: a pointer `T*`
(`void*` included), a `string`, and a function pointer `fn*(...)`. An alias or an opaque
alias of one is pointer-like too.

An `Option<T>` with a pointer-like `T` has the **pointer layout**. Every other `Option<T>`
keeps the struct it has today.

### 3.2 Layout and C type

With the pointer layout, the instance `Option<T>` is emitted as a `typedef` of the pointer
type, not as a struct:

```c
// today
typedef struct Option__User_ptr { bool is_some; User *val; } Option__User_ptr;

// with this RFC
typedef User *Option__User_ptr;
```

So `sizeof(Option<User*>) == sizeof(User*)`, and an `Option<User*>` is the same C type as a
`User*` for a C function, a `raw` block or a field read from C.

### 3.3 Values

| | Pointer layout | Struct layout (unchanged) |
|---|---|---|
| `Option<T>::None()` | `NULL` (`nullptr` with `--cpp`) | `{ false, 0... }` |
| `Option<T>::Some(p)` | `p` | `{ true, p }` |
| `o.is_some()` | `o != NULL` | `o.is_some` |
| `o.unwrap()` | `o`, after the check of `unwrap` | `o.val`, after the check |
| `o.unwrap_ref()` | `&o` (the address of the pointer) | `&o.val` |

### 3.4 `Some(null)`

With the pointer layout, `Some(p)` where `p` is null is the same value as `None`. There is no
way to store "present, and null" in one pointer. The rule:

- `Some(null)` written as such is a compile error ("`Some(null)` is `None`: write
  `Option<T>::None()`").
- `Some(p)` with a `p` that is null at run time is `None`. In a debug build (`-g`, and not
  `--release`) it panics instead, with the position of the `Some`, as an `unwrap` of a
  `None` does. Which of the two is the rule is the first unresolved question (7).

A program that needs "present, and null" has a pointer that may be null, which is what a bare
`T*` already is; or it uses `Option<Option<T*>>`, whose outer `Option` has the struct layout.

### 3.5 The methods of `Option`

`std/option.zc` keeps its API: `Some`, `None`, `is_some`, `is_none`, `unwrap`, `unwrap_ref`,
`unwrap_or`, `unwrap_or_else`, `expect`, `or_else`, `is_some_and`, `is_none_or`, `filter`,
`forget`. Their bodies read the fields `is_some` and `val`, which the pointer layout does not
have. Two ways to keep one source for them:

1. **The compiler maps the fields** of an `Option` with the pointer layout: reading `is_some`
   is `val != NULL`, reading `val` is the pointer, `is_some = false` stores `NULL`, and
   `is_some = true` stores nothing. The library does not change.
2. **The library stops reading the fields**: every method goes through `is_some()` and
   `unwrap()`, and only those two and the constructors are written per layout (with a
   `comptime` choice on the layout, or by the compiler).

This RFC proposes the first one: it keeps the layout a fact of the compiler, and a program
that reads `o.is_some` or `o.val` keeps working (nothing in `std/` outside `option.zc` does).
The fields stay readable, but `val` of a `None` is the null pointer, not a zeroed `T`.

### 3.6 Generic code

Zen C instantiates generics per type, so the layout is decided per instance: `fn f<T>(o:
Option<T>)` instantiated with `T = int*` reads the pointer layout, and with `T = int` the
struct. Nothing changes for the generic code itself.

### 3.7 What else reads the layout

- `@derive(Eq, Debug, ToJson, FromJson)` on a struct with an `Option<T*>` field: whatever
  the derived code reads of the field goes through the mapping of 3.5.
- `sizeof`, `@fields` and the language server's hover show the pointer layout.
- `--misra`: `Option<T*>` is a pointer; no MISRA rule on conversions applies to `None`, which
  is the null pointer constant.

### 3.8 Before and after

```zc
// Before: the absence is only a comment, and the C caller sees a User*.
fn find_user(users: Vec<User>*, name: string) -> User* {
    for i in 0..users.length() {
        let u = users.get_ref(i);
        if strcmp(u.name, name) == 0 { return u; }
    }
    return null;
}

// After: the absence is in the type, and the C is the same.
fn find_user(users: Vec<User>*, name: string) -> Option<User*> {
    for i in 0..users.length() {
        let u = users.get_ref(i);
        if strcmp(u.name, name) == 0 { return Option<User*>::Some(u); }
    }
    return Option<User*>::None();
}
```

## 4. Drawbacks

- **The size and the C type of `Option<T*>` change.** A program that passes one to C as a
  struct, or that depends on its size, breaks. That is why it targets 0.6.
- **`Some(null)` stops being representable.** Today `Some(null)` and `None` are different
  values; with this RFC they are the same, or an error. Code that relied on the difference
  (unlikely, but possible) changes meaning.
- **One more rule in the compiler**: a generic struct of the library whose layout depends on
  its argument. It is one rule for one type, but `Option` is no longer an ordinary struct of
  `std/`.
- **Two layouts for one type** can surprise someone who reads the generated C, or who takes
  `&o.is_some` (which has no address with the pointer layout: a compile error).

## 5. Alternatives Considered

- **Do nothing.** `Option<T*>` stays a struct of 16 bytes that C cannot take, and "may be
  absent" stays a comment on a bare pointer.
- **A separate type, `Nullable<T>` (or a `T*?` syntax), for pointers only.** It avoids
  changing `Option`, but adds a second "maybe" type with its own API, and generic code over
  `Option<T>` would not cover it.
- **Specialization: `impl Option<T*>` written in the library.** It keeps the rule in Zen C
  code instead of the compiler, but needs specialization in the language, which it does not
  have; and the layout of the struct would still have to be chosen by the compiler.
- **Non-nullable pointers, with `Option<T*>` the only way to say "may be null".** That is the
  model of Rust, Zig and Swift. It is a much larger change (the C boundary, zeroed structs,
  the standard library) and it needs this RFC first: without a free `Option<T*>`, making
  pointers non-nullable would cost every nullable pointer twice its size.

## 6. Prior Art

- **Rust** guarantees the "null pointer optimization": `Option<&T>`, `Option<&mut T>`,
  `Option<Box<T>>`, `Option<NonNull<T>>` and `Option<fn(...)>` have the size of a pointer,
  with `None` as null, and are FFI-safe as nullable pointers. A reference cannot be null, so
  `Some(null)` does not arise.
- **Zig**: an optional pointer `?*T` has the size of `*T`, with `null` as zero; a plain `*T`
  cannot be null (unless it is `allowzero`).
- **Swift** imports a C pointer that may be null as `UnsafePointer<T>?` (an `Optional`) with
  the layout of the C pointer.
- **C++**: `std::optional<T*>` keeps a separate flag, as `Option<T*>` does today.
- **C** has only the nullable pointer.

## 7. Unresolved Questions

1. **`Some(p)` with a null `p` at run time**: is it `None`, or a panic in debug builds (and
   `None` in release)? A compile error for the literal `Some(null)` seems clear; the run-time
   case is not.
2. **The fields `is_some` and `val`**: keep them readable through the compiler's mapping
   (3.5, option 1), or make them private to `std/option.zc` and have code outside use the
   methods?
3. **Which types are pointer-like**: is `string` one (it is a `char*`)? A `T*` to an opaque C
   type? An `Option<T>` where `T` is a struct with a single pointer field?
4. **The release**: the change is in the layout, not in the syntax. Could it go to 0.5.x
   behind a flag, and be the default in 0.6?
5. **A shorter spelling** (`T*?`, `?T*`) for `Option<T*>`: in this RFC, or in the RFC on
   non-nullable pointers, if there is one?
