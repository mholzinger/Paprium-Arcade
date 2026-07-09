# Technical breakdown — `paprium_arcade.ips`

The patch makes 2 independent functional changes, totaling 32 modified bytes in an 8MB ROM.

## 1. Forcing Arcade Mode on (2 bytes changed)

The game stores the Grand Stick III DIP switch state in a RAM byte, `$FF7034` — **bit
5** corresponds to the "ARCADE MODE" switch. When set, the game sends command
`0x810F` to the cartridge's coprocessor to switch into arcade mode.

**Before:**
```asm
0xB5AB2:  tst.b   $ff7032.l        ; "system ready" gate
0xB5AB8:  beq.b   $b5b22            ; if zero -> skip the whole block
...
0xB5AC2:  move.b  $ff7034.l, d2      ; load DIP switch flags
0xB5AC8:  btst.b  #$5, d2             ; test the Arcade Mode bit
0xB5ACC:  beq.b   $b5b22               ; if not set -> command never sent
0xB5ACE:  move.l  #$810f, -(a7)          ; else: Arcade Mode command
0xB5AD4:  jsr     $b43a0.l                 ; send to coprocessor
```

**After** (`67 68`→`4E 71` at `0xB5AB8`, `67 54`→`4E 71` at `0xB5ACC`):
```asm
0xB5AB2:  tst.b   $ff7032.l
0xB5AB8:  nop                        ; former BEQ neutralized -> never branches away
...
0xB5AC8:  btst.b  #$5, d2
0xB5ACC:  nop                        ; former BEQ neutralized -> never branches away
0xB5ACE:  move.l  #$810f, -(a7)       ; now always executes
0xB5AD4:  jsr     $b43a0.l
```

Both `BEQ` (conditional branch) instructions become `NOP` — execution always falls
through, regardless of the actual flag state.

## 2. Mode button = +1 credit (6 + 22 bytes)

The game has a genuine 6-button controller read routine (full TH-toggle protocol)
that updates a per-port struct in RAM. For port 1, the "button just pressed" word
lives at `$FF702A`, and the **Mode** button is bit 11 (`0x0800`, matching SGDK's own
`BUTTON_MODE` constant from `joy.h`).

**Hook point** — the tail end of the function that drives the controller read
(`0xB2392`):

Before:
```asm
0xB238C:  movem.l -$c(a6), d2/a2-a3   ; restore registers
0xB2392:  unlk    a6                    ; free stack frame
0xB2394:  rts                             ; normal return
```

After (`4E F9 00 11 C5 60` replaces the 6 bytes of `unlk a6` + `rts`):
```asm
0xB238C:  movem.l -$c(a6), d2/a2-a3
0xB2392:  jmp     $11c560.l              ; redirect to our added code
```

**Added code**, placed in an unused ROM padding region (a genuine 512-byte block of
`0xFF`, no existing data overwritten):
```asm
0x11C560: unlk    a6                    ; redo what the hook skipped
0x11C562: move.w  $ff702a.l, d0          ; load port 1's "just pressed" state
0x11C568: andi.w  #$800, d0               ; isolate the Mode bit
0x11C56C: beq.b   $11c574                  ; not pressed -> return directly
0x11C56E: jsr     $b5960.l                    ; else: the game's real credit routine
0x11C574: rts
```

`0xB5960` is the game's **authentic** credit-increment routine (the one normally
triggered by a real coin signal): it increments the `$FF98D5` counter, caps it at 31,
and plays the coin-insert sound. So the patch doesn't fake a credit out of thin air —
it triggers the exact same code path a real coin input would.

## 3. 3-button variant — `paprium_arcade_3button.ips`

The MiSTer Mega Drive Paprium port
([MisterPezz82/Paprium_MegaDrive_MiSTer](https://github.com/MisterPezz82/Paprium_MegaDrive_MiSTer))
does **not** implement Paprium's 6-button controller handshake — the V.04 release notes
state this outright ("Paprium's 6-button handshake doesn't function on this port"). As a
result the 6-button-only bits (X / Y / Z and **Mode**) are never written into the
controller struct, so the Mode-button coin trigger in `paprium_arcade.ips` can never fire
on that core.

This variant keeps change #1 (force Arcade Mode) and the same hook at `0xB2392`, but
swaps the added routine for one that reads only **3-button** bits — which the game
populates on every screen. The coin trigger becomes **hold Start + tap C**:

```asm
0x11C560: unlk    a6                     ; redo what the hook skipped
0x11C562: move.w  $ff702a.l, d0           ; port 1 "just pressed"
0x11C568: andi.w  #$20, d0                 ; isolate C (bit 5)
0x11C56C: beq.b   $11c580                   ; C not tapped -> return
0x11C56E: move.w  $ff7028.l, d1              ; port 1 "currently held"
0x11C574: andi.w  #$80, d1                   ; isolate Start (bit 7)
0x11C578: beq.b   $11c580                     ; Start not held -> return
0x11C57A: jsr     $b5960.l                     ; else: the game's real credit routine
0x11C580: rts
```

`$FF7028` is the port-1 "held" (level) word and `$FF702A` the "just pressed" (edge) word,
both filled by the controller-read routine (`0xB1FC0`, tail at `0xB2392`). Using **C** as
the edge and **Start** as the level makes it a deliberate two-button gesture that fires
once per C tap and won't collide with the core's own 3-button combo workarounds for X/Y/Z
(Down+B / B+C / A+B — all B-based). It calls the same authentic credit routine `0xB5960`
as the 6-button patch. On the MiSTer core, set **"6 Buttons Mode" → OFF** and use this
patch.

## Why patch the checks instead of forcing the values directly

Patching the *checks* (the `BEQ` instructions) rather than forcing the *values*
themselves (`$FF7034`, `$FF98D5`) directly is safer: the rest of the game's logic
(sound, cap, state machine) keeps working normally — only the trigger condition
changes.

---

## Appendix: how is the real coin signal normally triggered? (unsolved)

`0xB5960` (the credit-increment routine used by this patch) is normally called from
`FUN_000B5924`, gated by **bit 5 of `$FF7032`**:

```c
if (((DAT_00ff7036 & 4) == 0) && ((DAT_00ff7032 & 0x20) != 0)) {
    // ... increments the credit counter, plays the coin sound
    DAT_00ff7032 = DAT_00ff7032 & 0xdf;   // clears the bit after handling it
}
```

What we were never able to find: **who sets that bit in the first place.** An
exhaustive search (full recursive disassembly + Ghidra cross-reference confirmation)
found **zero 68000 instructions anywhere in the ROM that write to `$FF7032`** — the
only related instruction is the one above that clears it after the fact. From the
68000's point of view, the bit simply appears.

Leads investigated and ruled out (or left unresolved):

1. **Cartridge coprocessor bus-mastering (BR/BG)** — ruled out, no such signal exists
   in the MiSTer core's RTL.
2. **Dual-port mailbox RAM** — ruled out, the only one found in the core is limited to
   `$000000-$001FFF`, which can't physically reach a `$FF70xx` address.
3. **The MCU firmware's native GPIO** — never used anywhere in the RISC-V firmware
   (exhaustive search), and hard-wired to zero in the current MiSTer core anyway
   (`.gpio_i(32'd0)` in `paprium_cart.sv`).
4. **I2C (TWI)** — the firmware does use the TWI peripheral, but we haven't pinned
   down which register/device on that bus would correspond to the coin signal.

This is exactly why this patch takes the shortcut it does (calling `0xB5960`
directly from a Mode-button check, bypassing `$FF7032` entirely) instead of
reproducing a real coin signal. On real hardware, that bit most likely originates
from the cartridge's own coprocessor chip through a mechanism we couldn't observe
without physical hardware access or a full dump/disassembly of the real STM32
firmware (the RISC-V firmware in the MiSTer core is a reimplementation, and may not
be complete on this specific point). If the core's maintainer ever responds, this is
the first thing worth asking.

