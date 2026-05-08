# CLAUSTRUM

A clustered distributed lock manager (DLM) written in BLISS-32, modelled on
the OpenVMS Distributed Lock Manager. Provides resource-name based locking
with six lock modes (NL, CR, CW, PR, PW, EX), asynchronous notification
(blocking and completion ASTs), lock value blocks (LVB), conversion-queue
priority, deadlock detection across the cluster, and master rebuild on
node failure.

The library is intended to be linked into a privileged kernel-mode image
running on a VAX/Alpha cluster (or modern OpenVMS Itanium / x86-64). It
assumes the SCS (System Communications Services) layer is available for
cross-node messaging.

## Layout

    src/        BLISS-32 sources (.B32)
    include/    Common REQUIRE files (.REQ)
    macro/      MACRO-32 atomic primitives
    tests/      Functional / soak tests
    doc/        Theory of operation, protocol notes

## Build

Build with the supplied DCL procedure on OpenVMS:

    $ @BUILD.COM

This produces CLAUSTRUM.OLB and CLAUSTRUM_SHR.EXE (sharable image).

## Public API

    DLM$ENQ      acquire / convert a lock on a named resource
    DLM$DEQ      release a lock; optionally write the LVB
    DLM$GETLKI   query lock information
    DLM$CANCEL   cancel a pending request

Each routine returns a 32-bit VMS-style condition value (low bit set on
success). Status codes are defined in `include/dlmdef.req`.

## Lock modes & compatibility

| Held \ Req | NL | CR | CW | PR | PW | EX |
|------------|----|----|----|----|----|----|
| NL         | Y  | Y  | Y  | Y  | Y  | Y  |
| CR         | Y  | Y  | Y  | Y  | Y  | -  |
| CW         | Y  | Y  | Y  | -  | -  | -  |
| PR         | Y  | Y  | -  | Y  | -  | -  |
| PW         | Y  | Y  | -  | -  | -  | -  |
| EX         | Y  | -  | -  | -  | -  | -  |

## Threading model

`DLM$ENQ` may be called from process context (any access mode at or
inboard of the caller's previous mode); blocking and completion ASTs are
delivered via `$DCLAST` at the access mode supplied at enqueue time.
Internal data structures are protected by a per-resource spinlock (the
RSB lock); the global resource hash table is protected by a single
reader/writer SMP spinlock (`DLM$GL_HASHLOCK`).

## License

Proprietary. Internal use only.
