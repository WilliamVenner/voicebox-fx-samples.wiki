VoiceBox FX also supports integrating your own, completely custom voice FX!

Lua is too slow to handle such processing, and therefore this is achieved via compiled languages such as C, C++, Rust, etc.

To use custom voice FX, compile a `.dll` on Windows or `.so` on Linux and place it in the `garrysmod/lua/bin/voicebox_fx/` directory. If the directory does not exist, create it.

<br/>

# API Stub

* All functions you pass to VoiceBox FX must use the C calling convention.
* Your module should export one symbol, `voicebox_fx_init`.
* Your module can register numerous voice FX at any time, from any thread.
* You cannot "unregister" voice FX.
* It's **NOT** possible to register new kinds of [Immediate Mode FX](Immediate-Mode-FX).
* Each custom voice FX registered will have a name **(MUST be valid UTF-8 and NUL terminated)**, an init function (constructor), a deinit function (destructor), and a processing function.
* When using the [Lua API](Lua-API), your custom FX will be called `Custom::RegisteredNameHere`.

<br/>

## `voicebox_fx_init`

* Defined in your module, called by VoiceBox FX
* Called from the main thread
* Called once when DLL is loaded

| **Argument** | C Type                   | Rust Type                | Description                      |
|--------------|--------------------------|--------------------------|----------------------------------|
| `register`   | `CCustomVoiceFxRegister` | `CCustomVoiceFxRegister` | Pointer to registration function |
|  **Returns** | `void`                   | `()`                     |                                  |

<br/>

## `CCustomVoiceFxRegister`

* Defined by VoiceBox FX, called by your module
* Can be called from any thread
* Can be called at any time

```c
typedef int32_t (*CCustomVoiceFxRegister)(const char*, CCustomVoiceFxInit, CCustomVoiceFxDeinit, CCustomVoiceFxProcess);
```

```rust
type CCustomVoiceFxRegister = unsafe extern "C" fn(name: *const c_char, init: CCustomVoiceFxInit, deinit: CCustomVoiceFxDeinit, process: CCustomVoiceFxProcess) -> i32;
```

| **Argument** | C Type                  | Rust Type               | Description                                                          |
|--------------|-------------------------|-------------------------|----------------------------------------------------------------------|
| `name`       | `const char*`           | `*const c_char`         | NUL-terminated, UTF-8 name of the voice FX to register               |
| `init`       | `CCustomVoiceFxInit`    | `CCustomVoiceFxInit`    | See [`CCustomVoiceFxInit`](#CCustomVoiceFxInit)                      |
| `deinit`     | `CCustomVoiceFxDeinit`  | `CCustomVoiceFxDeinit`  | See [`CCustomVoiceFxDeinit`](#CCustomVoiceFxDeinit)                  |
| `process`    | `CCustomVoiceFxProcess` | `CCustomVoiceFxProcess` | See [`CCustomVoiceFxProcess`](#CCustomVoiceFxProcess)                |
|  **Returns** | `int32_t`               | `i32`                   | `1` if registration succeeds, `0` on fail (check console for reason) |

<br/>

## `CCustomVoiceFxInit`

* Defined in your module, called by VoiceBox FX
* The constructor to your custom voice FX
* Called from any thread
* Called when a player is switched to the respective custom voice FX and therefore needs a new processor
* Allows you to define custom state for the processing function ([`CCustomVoiceFxProcess`](CCustomVoiceFxProcess))
* Returning a NULL pointer here is OK if your custom voice FX doesn't need state
* **This is a unique instance for each player using your effect**, so if you're returning a pointer to some static data, you're probably doing it wrong
* If you allocate any memory on the heap, you can clean it up in the destructor function ([`CCustomVoiceFxDeinit`](#CCustomVoiceFxDeinit))

| **Argument** | C Type  | Rust Type     | Description                                |
|--------------|---------|---------------|--------------------------------------------|
|  **Returns** | `void*` | `*mut c_void` | Pointer to your custom state. Can be NULL. |

<br/>

## `CCustomVoiceFxDeinit`

* Defined in your module, called by VoiceBox FX
* The destructor to your custom voice FX
* Called from any thread
* Called when a player disconnects or switches to a different voice FX

| **Argument** | C Type  | Rust Type     | Description                  |
|--------------|---------|---------------|------------------------------|
| `this`       | `void*` | `*mut c_void` | Pointer to your custom state |
|  **Returns** | `void`  | `()`          |                              |

<br/>

## `CCustomVoiceFxProcess`

* Defined in your module, called by VoiceBox FX
* Called from any thread
* May be called many times per second

```rust
type CCustomVoiceFxProcess = unsafe extern "C" fn(*mut c_void, samples: *mut i16, samples_count: usize, tick: usize);
```

```c
typedef void (*CCustomVoiceFxProcess)(void*, int16_t*, uintptr_t, uintptr_t);
```

| **Argument**    | C Type      | Rust Type     | Description                                   |
|-----------------|-------------|---------------|-----------------------------------------------|
| `this`          | `void*`     | `*mut c_void` | Pointer to your custom state                  |
| `samples`       | `int16_t*`  | `*mut i16`    | Pointer to sample data                        |
| `samples_count` | `uintptr_t` | `usize`       | Length of `samples`                           |
| `tick`          | `uintptr_t` | `usize`       | Game tick count when voice packet was created |
| **Returns**     | `void`      | `()`          |                                               |

<br/>

# C Example

```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#include <stdint.h>

#if defined(_MSC_VER)
    #define EXPORT __declspec(dllexport)
#elif defined(__GNUC__)
    #define EXPORT __attribute__((visibility("default")))
#endif

#define SAMPLE_RATE_F32 24000.0f

#ifndef M_PI
#define M_PI 3.14159265358979323846
#endif

typedef void* (*CCustomVoiceFxInit)();
typedef void (*CCustomVoiceFxDeinit)(void*);
typedef void (*CCustomVoiceFxProcess)(void*, int16_t*, uintptr_t, uintptr_t);
typedef int32_t (*CCustomVoiceFxRegister)(const char*, CCustomVoiceFxInit, CCustomVoiceFxDeinit, CCustomVoiceFxProcess);

typedef struct {
    float phase;
} SineProcessor;

void* SineProcessor_init() {
    printf("SineProcessor::init\n");
    SineProcessor* processor = malloc(sizeof(SineProcessor));
    processor->phase = 0.0f;
    return processor;
}

void SineProcessor_deinit(void* this) {
    printf("SineProcessor::deinit\n");
    free(this);
}

void SineProcessor_process(void* this, int16_t* samples, uintptr_t samples_count, uintptr_t _tick) {
    SineProcessor* processor = (SineProcessor*)this;
    float phase = processor->phase;

    for (uintptr_t i = 0; i < samples_count; i++) {
        samples[i] = (int16_t)(sin(phase) * INT16_MAX);
        phase += 440.0f / SAMPLE_RATE_F32 * M_PI * 2.0f;
    }

    processor->phase = phase;
}

EXPORT void voicebox_fx_init(CCustomVoiceFxRegister register) {
    register("CSine", SineProcessor_init, SineProcessor_deinit, SineProcessor_process);
}
```

<br/>

# Rust Example

```toml
[package]
name = "custom_fx_dll"
version = "0.0.0"
authors = ["William Venner <william@venner.io>"]
edition = "2021"

[lib]
crate-type = ["cdylib"]

[dependencies]
rand = "0.8"
```

```rust
use std::{ffi::c_void, os::raw::c_char};

const SAMPLE_RATE_F32: f32 = 24000.;

type CCustomVoiceFxRegister = unsafe extern "C" fn(name: *const c_char, init: CCustomVoiceFxInit, deinit: CCustomVoiceFxDeinit, process: CCustomVoiceFxProcess) -> i32;
type CCustomVoiceFxInit = unsafe extern "C" fn() -> *mut c_void;
type CCustomVoiceFxDeinit = unsafe extern "C" fn(*mut c_void);
type CCustomVoiceFxProcess = unsafe extern "C" fn(*mut c_void, samples: *mut i16, samples_count: usize, tick: usize);

#[repr(C)]
struct SineProcessor {
    phase: f32,
}
impl SineProcessor {
    extern "C" fn init() -> *mut c_void {
        println!("SineProcessor::init");
        Box::into_raw(Box::new(Self { phase: 0., })) as *mut c_void
    }

    extern "C" fn deinit(this: *mut c_void) {
        println!("SineProcessor::deinit");
        unsafe { drop(Box::from_raw(this as *mut Self)); }
    }

    extern "C" fn process(this: *mut c_void, samples: *mut i16, samples_count: usize, _tick: usize) {
        let this = unsafe { &mut *(this as *mut Self) };
        let samples = unsafe { std::slice::from_raw_parts_mut(samples, samples_count) };

        use std::f32::consts::PI;

        let mut phase = this.phase;
        for sample in samples.iter_mut() {
            *sample = (phase.sin() * i16::MAX as f32) as i16;
            phase += 440. / SAMPLE_RATE_F32 * PI * 2.;
        }
        this.phase = phase;
    }
}

#[no_mangle]
pub extern "C" fn voicebox_fx_init(register: CCustomVoiceFxRegister) {
    unsafe {
        register(
            b"Sine\0".as_ptr() as *const c_char,
            SineProcessor::init,
            SineProcessor::deinit,
            SineProcessor::process,
        );
    }
}
```