# include: bw_stealth

*Community 6 | 4 files | cohesion 0.60*

## Definition

This community groups 4 file(s) rooted at `include` with dominant language c (cohesion 0.60). Central symbols: `BW_MAX_SLOTS`, `BW_SLOT_H`, `BW_STEALTH_H`, `PR_SET_DUMPABLE`, `PR_SET_NAME`, `PR_SET_NO_NEW_PRIVS`, `QR`, `SYS_close`. Core file: [`include/bw_stealth.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_stealth.c) (42 symbols).

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/bw_slot.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c) | c | utility | 17 | no |
| [`include/bw_slot.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.h) | h | utility | 8 | no |
| [`include/bw_stealth.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_stealth.c) | c | utility | 42 | no |
| [`include/bw_stealth.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_stealth.h) | h | utility | 21 | no |

## Key Symbols

- `_GNU_SOURCE` (macro, [`include/bw_slot.c:2`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L2)) `#define _GNU_SOURCE`
- `func_name` (function, [`include/bw_slot.c:13`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L13)) `static const char *func_name(CvmState *vm, uint32_t idx)`
- `resolve_func` (function, [`include/bw_slot.c:24`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L24)) `static int resolve_func(CvmState *vm, const char *name, uint32_t *out)`
- `data_r64` (function, [`include/bw_slot.c:45`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L45)) `static uint64_t data_r64(CvmState *vm, size_t off)`
- `data_w64` (function, [`include/bw_slot.c:53`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L53)) `static void data_w64(CvmState *vm, size_t off, uint64_t v)`
- `ensure_guest_stack` (function, [`include/bw_slot.c:59`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L59)) `static void ensure_guest_stack(CvmState *vm)`
- `reset_frames` (function, [`include/bw_slot.c:81`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L81)) `static void reset_frames(CvmState *vm)`
- `call_func` (function, [`include/bw_slot.c:90`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L90)) `static int call_func(CvmState *vm, uint32_t idx, int argc, uint64_t *args, int64`
- `find_slot` (function, [`include/bw_slot.c:127`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L127)) `static struct bw_slot *find_slot(struct bw_slot *slots, int max, const char *nam`
- `free_slot` (function, [`include/bw_slot.c:135`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L135)) `static struct bw_slot *free_slot(struct bw_slot *slots, int max)`
- `slot_release` (function, [`include/bw_slot.c:143`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L143)) `static void slot_release(struct bw_slot *s)`
- `bw_slot_load` (function, [`include/bw_slot.c:156`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L156)) `int bw_slot_load(struct bw_slot *slots, int max, const char *name, const uint8_t`
- `slot_save_globals` (function, [`include/bw_slot.c:196`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L196)) `static int slot_save_globals(struct bw_slot *s, CvmState *vm)`
- `bw_slot_call` (function, [`include/bw_slot.c:213`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L213)) `int bw_slot_call(struct bw_slot *slots, int max, const char *name, const char *f`
- `bw_slot_drop` (function, [`include/bw_slot.c:286`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L286)) `int bw_slot_drop(struct bw_slot *slots, int max, const char *name)`
- `bw_slot_destroy_all` (function, [`include/bw_slot.c:295`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L295)) `void bw_slot_destroy_all(struct bw_slot *slots, int max)`
- `bw_slot_list` (function, [`include/bw_slot.c:302`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c#L302)) `int bw_slot_list(struct bw_slot *slots, int max, FILE *out)`
- `BW_SLOT_H` (macro, [`include/bw_slot.h:2`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.h#L2)) `#define BW_SLOT_H`
- `BW_MAX_SLOTS` (macro, [`include/bw_slot.h:8`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.h#L8)) `#define BW_MAX_SLOTS`
- `bw_slot` (struct, [`include/bw_slot.h:10`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.h#L10))
- `bw_slot_load` (function, [`include/bw_slot.h:21`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.h#L21)) `int bw_slot_load(struct bw_slot *slots, int max, const char *name, const uint8_t`
- `bw_slot_call` (function, [`include/bw_slot.h:23`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.h#L23)) `int bw_slot_call(struct bw_slot *slots, int max, const char *name, const char *f`
- `bw_slot_drop` (function, [`include/bw_slot.h:25`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.h#L25)) `int bw_slot_drop(struct bw_slot *slots, int max, const char *name);`
- `bw_slot_destroy_all` (function, [`include/bw_slot.h:26`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.h#L26)) `void bw_slot_destroy_all(struct bw_slot *slots, int max);`
- `bw_slot_list` (function, [`include/bw_slot.h:27`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.h#L27)) `int bw_slot_list(struct bw_slot *slots, int max, FILE *out);`
- `_GNU_SOURCE` (macro, [`include/bw_stealth.c:2`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_stealth.c#L2)) `#define _GNU_SOURCE`
- `SYS_read` (macro, [`include/bw_stealth.c:16`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_stealth.c#L16)) `#define SYS_read`
- `SYS_write` (macro, [`include/bw_stealth.c:17`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_stealth.c#L17)) `#define SYS_write`
- `SYS_open` (macro, [`include/bw_stealth.c:18`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_stealth.c#L18)) `#define SYS_open`
- `SYS_close` (macro, [`include/bw_stealth.c:19`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_stealth.c#L19)) `#define SYS_close`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 3
- Cross-boundary resolved imports (EXTRACTED): 2

## Connections

- [EXTRACTED] depends_on community 0 <-> 6 (strength 0.9): Extracted import edge crosses communities: beacons/v4/beacon.c imports include/bw_slot.h.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`include/bw_slot.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c))? What purpose do they serve?
- What would break if the most connected file in include: bw_stealth changed?
- Should include: bw_stealth be split, given cohesion 0.60?

## Sources

- [`include/bw_slot.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.c)
- [`include/bw_slot.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_slot.h)
- [`include/bw_stealth.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_stealth.c)
- [`include/bw_stealth.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_stealth.h)
