# include: bw_pipeline

*Community 5 | 4 files | cohesion 0.60*

## Definition

This community groups 4 file(s) rooted at `include` with dominant language c (cohesion 0.60). Central symbols: `BW_IO_H`, `BW_PIPELINE_H`, `_GNU_SOURCE`, `bw_compile`, `bw_compile_free`, `bw_memfd_new`, `bw_pipeline_compile`, `bw_read_fd_all`. Core file: [`include/bw_pipeline.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.c) (8 symbols).

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/bw_io.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.c) | c | utility | 5 | no |
| [`include/bw_io.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.h) | h | utility | 5 | no |
| [`include/bw_pipeline.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.c) | c | utility | 8 | no |
| [`include/bw_pipeline.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.h) | h | utility | 4 | no |

## Key Symbols

- `_GNU_SOURCE` (macro, [`include/bw_io.c:2`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.c#L2)) `#define _GNU_SOURCE`
- `bw_memfd_new` (function, [`include/bw_io.c:15`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.c#L15)) `int bw_memfd_new(const char *name)`
- `bw_write_all` (function, [`include/bw_io.c:20`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.c#L20)) `int bw_write_all(int fd, const void *buf, size_t len)`
- `bw_read_fd_all` (function, [`include/bw_io.c:36`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.c#L36)) `uint8_t *bw_read_fd_all(int fd, size_t *out_len)`
- `bw_read_file` (function, [`include/bw_io.c:74`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.c#L74)) `uint8_t *bw_read_file(const char *path, size_t *out_len)`
- `BW_IO_H` (macro, [`include/bw_io.h:2`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.h#L2)) `#define BW_IO_H`
- `bw_memfd_new` (function, [`include/bw_io.h:7`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.h#L7)) `int bw_memfd_new(const char *name);`
- `bw_write_all` (function, [`include/bw_io.h:8`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.h#L8)) `int bw_write_all(int fd, const void *buf, size_t len);`
- `bw_read_fd_all` (function, [`include/bw_io.h:9`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.h#L9)) `uint8_t *bw_read_fd_all(int fd, size_t *out_len);`
- `bw_read_file` (function, [`include/bw_io.h:10`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.h#L10)) `uint8_t *bw_read_file(const char *path, size_t *out_len);`
- `_GNU_SOURCE` (macro, [`include/bw_pipeline.c:2`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.c#L2)) `#define _GNU_SOURCE`
- `minigcc_main` (function, [`include/bw_pipeline.c:18`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.c#L18)) `int minigcc_main(int argc, char **argv);`
- `ld_main` (function, [`include/bw_pipeline.c:19`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.c#L19)) `int ld_main(int argc, char **argv);`
- `wait_child` (function, [`include/bw_pipeline.c:21`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.c#L21)) `static int wait_child(pid_t pid, int *status)`
- `run_tool` (function, [`include/bw_pipeline.c:32`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.c#L32)) `static int run_tool(int (*fn)(int, char **), int argc, char **argv, int out_fd,`
- `run_ld` (function, [`include/bw_pipeline.c:64`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.c#L64)) `static int run_ld(int in_fd, int out_fd, const char *fmt, int err_fd)`
- `bw_pipeline_compile` (function, [`include/bw_pipeline.c:81`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.c#L81)) `int bw_pipeline_compile(const uint8_t *src, size_t srclen, struct bw_compile *ou`
- `bw_compile_free` (function, [`include/bw_pipeline.c:146`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.c#L146)) `void bw_compile_free(struct bw_compile *c)`
- `BW_PIPELINE_H` (macro, [`include/bw_pipeline.h:2`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.h#L2)) `#define BW_PIPELINE_H`
- `bw_compile` (struct, [`include/bw_pipeline.h:7`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.h#L7))
- `bw_pipeline_compile` (function, [`include/bw_pipeline.h:19`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.h#L19)) `int bw_pipeline_compile(const uint8_t *src, size_t srclen, struct bw_compile *ou`
- `bw_compile_free` (function, [`include/bw_pipeline.h:20`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.h#L20)) `void bw_compile_free(struct bw_compile *c);`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 3
- Cross-boundary resolved imports (EXTRACTED): 2

## Connections

- [EXTRACTED] depends_on community 0 <-> 5 (strength 0.9): Extracted import edge crosses communities: beacons/v4/beacon.c imports include/bw_io.h.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- Why do 4 file(s) lack file-level docs (e.g. [`include/bw_io.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.c))? What purpose do they serve?
- What would break if the most connected file in include: bw_pipeline changed?
- Should include: bw_pipeline be split, given cohesion 0.60?

## Sources

- [`include/bw_io.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.c)
- [`include/bw_io.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_io.h)
- [`include/bw_pipeline.c`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.c)
- [`include/bw_pipeline.h`](https://github.com/grisuno/blacksandbeacon/blob/335af700a6d98a6a7d0e11c9f2f3a0048426c29a/include/bw_pipeline.h)
