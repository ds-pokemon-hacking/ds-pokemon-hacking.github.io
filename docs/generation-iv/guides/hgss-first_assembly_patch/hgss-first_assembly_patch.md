---
title: An Introduction to Assembly and Code Injection in HGSS
tags:
  - Guide (HeartGold)
  - Guide (SoulSilver)
draft: true
---

# An Introduction to Assembly and Code Injection in HGSS

This guide will teach you how to find the code behind a game mechanic, read the relevant Thumb assembly and change how the game behaves. You’ll start by replacing one instruction, then learn how to redirect the game to a routine of your own. We’ll use familiar DSPRE field scripts to help explain what the processor is doing along the way.

For our example, what happens if Mom hands you the Pokégear at the start of the game? Call her on the way to Professor Elm’s lab and she’ll ask how his errand is going. You haven’t even spoken to him yet.

We’ll add one check. Before you choose a starter, Mom will remind you that Elm is waiting. Afterwards, she’ll ask about the errand as usual.

:::info
**Start with a clean, unmodified US HeartGold or US SoulSilver ROM** and a fresh DSPRE project. The examples use US HeartGold. The relevant Overlay 101 and flag checker match in US SoulSilver. We’ll apply DSPRE’s ARM9 Expansion ourselves in section 10. All overlay offsets refer to decompressed files.
:::

## 1. Before you start

You’ll need a working copy of your game in DSPRE, a hex editor with a hex search, an emulator and [armips](https://github.com/Kingcom/armips/releases). We’ll also use [pokeheartgold](https://github.com/pret/pokeheartgold) and [an online assembler and disassembler](https://disasm.will.gl/). You can follow along without installing Git or compiling the decompilation.

I’ll assume you can already edit a field script, save your changes and export a ROM. If assembly and C are new to you, we’ll cover what we need as we go.

Keep your original ROM and any existing saves backed up. Make a working folder outside the DSPRE contents folder. We’ll assemble patches on copies so you can compare the results before replacing anything in the project.

### Choose how to run armips on Windows

Pick one option. We’ll show the command for each when it’s time to assemble.

1. **Run armips from anywhere.** Extract armips to a permanent tools folder. Search Windows for **Edit environment variables for your account**. Under user variables, select **Path --> Edit --> New** and add the folder containing `armips.exe`. Keep the existing entries. Confirm the changes, close and reopen Terminal, then run `Get-Command armips.exe` in PowerShell to check the path.
2. **Keep armips in the working folder.** Put `armips.exe` beside your patch files. No Windows settings need changing. In PowerShell, `.\` means “look in the current folder”.

## 2. Give the player the Pokégear earlier

### Find the files for each location

A map header tells the game which field scripts and text archive to use. You can find both in DSPRE without knowing their file numbers in advance.

1. Open the **Header Editor**, enter `New Bark Town` under **Search Location Name** and click **Go**.
2. Several maps share that name. Select a result and look at **Script File #** under **Scripts** and **Text Archive #** under **Events & Texts**. Use **Open Scripts** and **Open Texts** to open those files directly.
3. If you’re unsure which building you’ve found, check its dialogue and/or events file. In the player’s house, you’ll recognise Mom’s introduction and the lines about the Bag and Trainer Card and see the unique Mom overworld sprite.

| Location | Header | Internal name | Script file | Text archive |
| --- | --- | --- | --- | --- |
| Player’s house, ground floor | 063 | `T20R0201` | 845 | 545 |
| New Bark Town, outdoors | 060 | `T20` | 842 | 542 |

Start with header **063** and click **Open Texts**. We’ll return to **060** for the west exit.

### Write a new introduction for the Pokégear

In DSPRE’s Text Editor, open **archive 545**. Add a message at the end of the archive, after message 38. Enter the following as **message 39** and save. This style matches the other messages associated to provision of menu options/buttons (messages 2-4).

```text
This is your Pokégear...\nStay in touch!\r
```

### Find the original Pokégear acquisition

In DSPRE’s Script Editor, open **script file 845** and search the current file for `SetFlag 156` (`0x9C`). Check message 8 in archive 545 to confirm you’ve found the scene where Mom gives you the Pokégear.

**Copy the four commands** from `Message 8` through `WaitSound`. There is no harm in leaving the original script intact in this case. Skip `TextPlayerName 0` because our new message doesn’t use the player’s name.

### Add it to Mom’s introduction

In **Script 1**, find `SetFlag 286` (`0x11E`), which enables the Options button. Paste the four commands after the following `WaitSound` and before `Message 5`.

In the pasted lines, change `Message 8` to `Message 39` and replace `SEQ_ME_ITEM` with `SEQ_SE_PL_KIRAKIRA` to match the sound of the other menu buttons.

```text
Message 39
SetFlag 156
PlaySound SEQ_SE_PL_KIRAKIRA
WaitSound
```

Leave `Message 5` and `CloseMessage` in place so Mom finishes by encouraging you to try the buttons once they’re all available.

![Script 1 in file 845 with the four new commands highlighted before Message 5](resources/dspre_v2_script_editor_give_pokegear_early.png)

Two things are already taken care of:
- The [phonebook starts with Mom in slot 0](https://github.com/pret/pokeheartgold/blob/master/src/save_pokegear.c#L173-L176), and
- [Her later conversation](https://github.com/pret/pokeheartgold/blob/master/files/fielddata/script/scr_seq/scr_seq_0845_T20R0201.s) checks `156` (or `0x9C`) before offering the Pokégear again.

You may also want to amend message `14` in text archive `545`. Now that the player already has the Pokégear, Mom skips message `7` when you return with your starter. To keep her brief reaction to Elm’s errand, add the following to the **beginning** of message `14`, leaving the existing directions in place.

```text
Oh, Professor Elm has a task for you,\nyou say?\fWhat kind of task?\r...\r
```

### Keep the west exit working

Try walking west before visiting Elm. In vanilla, the woman stops you. After you’ve received the Pokégear, the same event brings Elm outside to register his number. Moving the acquisition earlier changes what that check means.

Return to header **060** in the Header Editor and click **Open Scripts**. In **script file 842**, find the west exit script that checks `156` (or `0x9C`) just after locking the player (search `CheckFlag 156`). Change **only the flag ID** in that check to `0x6A` (`106`, received starter). Keep the branch destination and the trigger. This preserves the woman’s intervention before the starter and lets Elm register his number afterwards.

![Prevent_elm_giving_phone_number_early](resources/dspre_v2_script_editor_prevent_elm_number_early.png)

You may also want to amend Messages `15` and `16` in text archive `542` to prevent the Childhood Friend from suggesting you go talk to your Mom by *removing* the following from each:

```
\rOh, that’s right!\nWhy don’t you show it to your mom?
```

### Test the acquisition and make a reusable save

Export the ROM and **start a new game**. Mom enables the Save button during the very scene we’ve just edited. A save from after that scene won’t replay it. Check the Pokégear opens, Mom is listed and you can’t walk to Route 29 before receiving your starter.

Once the scene has finished, go outside and use the game’s **Save** button before visiting Elm. Keep a copy of that save file. Now you can repeat the same phone call after each code change without replaying the introduction.

:::warning Save file or save state?
An in-game save records your progress. An emulator save state also captures RAM, including any code already loaded. After rebuilding the ROM, boot the new build and choose **Continue**. Warping to another map and back can reload map data, but a change of map header doesn’t guarantee that the code you edited will reload. The ARM9 expansion used later loads at startup.
:::

## 3. Call Mom

Stand outside in New Bark Town and call Mom before visiting Elm. She asks about the errand. Call from downstairs in the house and you’ll get a different response because you’re on her map. Keep that local response in mind when we test the patch.

## 4. Find the right conversation

### Find Mom’s messages

You’ve just heard Mom’s line, so you already have a search term. In DSPRE’s Text Editor, search across all archives for `how goes the errand`. Look for **archive 664, message 5**.

Why search for only part of the line? The [original message](https://github.com/pret/pokeheartgold/blob/master/files/msgdata/msg/msg_0664.json) has a text control code between “you’re” and “helping”. Searching for `you’re helping` with a space can miss it. Pick a distinctive phrase from a single line. Line breaks, colour or size changes and placeholders like the player’s name can all interrupt the stored text.

![DSPRE search across archives for how goes the errand](resources/dspre_v2_text_editor_search.png)

The [Pokégear Phone System guide](../hgss-pokegear_phone_system/hgss-pokegear_phone_system.md) also lists Mom’s archive. Open it and read the nearby messages. IDs are local to each archive, so message 5 here differs from message 5 in the house.

| ID | What Mom says |
| --- | --- |
| 3 | General encouragement |
| 4 | “Wasn’t Professor Elm waiting for you?” |
| 5 | “So, how goes the errand you’re helping Professor Elm with?” |

### Why keep message 5?

Replacing it with message 4 would fix this call. After you accept the errand, though, Mom would still be telling you to visit Elm. We need to keep both lines and decide when to use each one. You may decide to alter the exact wording of either message, which is easily edited in DSPRE's Text Editor.

### Prepare phone script 024

The [Pokégear Phone System guide](../hgss-pokegear_phone_system/hgss-pokegear_phone_system.md#reusing-existing-phone-script-records) lists two of Mom’s records with no known vanilla selection path. Expand **Unreferenced records and Overlay 101 offsets** to find IDs 24 and 28. We’ll reuse **024** because it sits beside the errand record (025), which makes them easy to compare.

A **phone script** is a six-byte record, unlike a DSPRE field script which contains commands. The [phone script table](../hgss-pokegear_phone_system/hgss-pokegear_phone_system.md#phone-scripts-message-and-automatic-effect) starts at `0x1143C` in Overlay 101.

Count six bytes per record, starting at ID 0. The leading zeroes in `024` are part of the label. The ID is **24 decimal**.

```text
0x1143C + (24 × 6) = 0x114CC
```

Close DSPRE after saving. Copy `arm9_overlays/ov101.bin` from your extracted project into the working folder. Keep an untouched copy named `ov101_vanilla.bin`. Open the working copy in HxD and scroll to the bottom. Left-click after the very last visible byte, the cursor's offset will display in the bottom left corner, since this placement is after the last byte, this value is the binary file size: `0x13BC0` (**80,832 bytes**).

![HxD: Find binary file size](resources/hxd_find_binary_file_size.png)

Now inspect these offsets in your hex editor (either by `CTRL` + `G` or "Search" > "GoTo..." menu option).

| Script | Offset | Original bytes | Purpose |
| --- | --- | --- | --- |
| 023 | `0x114C6` | `01 02 00 00 00 00` | Local call |
| 024 | `0x114CC` | `03 03 00 00 00 00` | No known vanilla selection here |
| 025 | `0x114D2` | `05 05 00 00 00 00` | Errand |
| 026 | `0x114D8` | `06 06 00 00 00 00` | Come home |

If these differ, first check the game version, compression and any previous edits.

Script 024 already points to message 3 for both player genders. You could copy the text of message 4 into message 3 instead. If another part of the game ever displays message 3, it would pick up that edit too. We’ll point 024 at the existing message 4 so the original text stays available.

In your working `ov101.bin`, overwrite the first two bytes of **024** with `04 04`. These select message 4 for both player genders. Leave the type and two parameters alone. Save without inserting bytes.

We now have a record that displays the right line. What makes the game choose it?

## 5. Find the decision in the decompilation

[pokeheartgold](https://github.com/pret/pokeheartgold) gives us a readable C version of the game. Sign in to GitHub for code search, or use the links below. Search `repo:pret/pokeheartgold PHONE_SCRIPT_025`. The [constants](https://github.com/pret/pokeheartgold/blob/master/include/constants/phone_scripts.h) tell us its number and the [record definitions ("defs")](https://github.com/pret/pokeheartgold/blob/master/src/application/pokegear/phone/phone_script_defs.c) tell us which text it uses. We want the result that **returns** it.

Open [phone_scripts_mother.c](https://github.com/pret/pokeheartgold/blob/master/src/application/pokegear/phone/scripts/phone_scripts_mother.c) and find `PhoneCall_GetScriptId_Mother`. Read from the top. A `return` ends the function immediately, so order matters.

1. A special scripted call sets the savings conversation flag and uses Mom’s own dialogue handler.
2. Calling from her map returns 023.
3. An incoming call can supply its own ID.
4. An ordinary call from elsewhere reaches the two flag checks.

```c
if (!Save_VarsFlags_CheckFlagInArray(ctx->saveVarsFlags, FLAG_GAVE_RIVAL_NAME_TO_OFFICER)) {
    return PHONE_SCRIPT_025;
}
```

Think of `ctx` as the information available for this call. `ctx->saveVarsFlags` picks out the saved flags. The function in parentheses checks one of them. The `!` reverses its answer, so we return 025 if the rival **hasn’t** been named.

Look up the names in [flags.h](https://github.com/pret/pokeheartgold/blob/master/include/constants/flags.h). Then search for each name to see where the game sets it.

| Flag | ID | When it changes |
| --- | --- | --- |
| `FLAG_GOT_STARTER` | `0x6A` | [Elm’s lab](https://github.com/pret/pokeheartgold/blob/master/files/fielddata/script/scr_seq/scr_seq_0843_T20R0101.s#L167-L170) sets it after `ChooseStarter` |
| `FLAG_GAVE_RIVAL_NAME_TO_OFFICER` | `0x79` | You name your rival for the officer |
| `FLAG_TALKED_TO_MOM_AFTER_NAMING_RIVAL` | `0xA7` | The savings conversation is triggered, even if you decline |

<details>
<summary>Using DSPRE Avalonia or Rotom?</summary>

If your script command database shows flag and variable names, you can search the decompilation for those names directly. Check the numeric ID if names differ.

</details>

**Our plan** is to split the 025 outcome. Before the starter, return 024. After the starter, return 025. Once the rival is named, the original savings check decides between 026 and Mom’s normal handler.

## 6. Which file contains this function?

The DS loads code into RAM to run it. The main ARM9 program stays in memory. An **overlay** is a separate file loaded when its code is needed. For example, the phone app can call a flag checker in ARM9 while the code choosing Mom’s dialogue lives in an overlay.

Search [main.lsf.in](https://github.com/pret/pokeheartgold/blob/master/main.lsf.in) for `phone_scripts_mother.c`. Scroll up to `Overlay pokegear_app`. Nearby files under this group or "heading" have `overlay_101` in their names. In the [build list](https://github.com/pret/pokeheartgold/blob/master/meson.build#L295-L299), `pokegear_app` sits between `pokegear` (100) and `OVY_102`. That’s why we’re looking in **Overlay 101**.

Open DSPRE’s Overlay Editor and select 101. Find its load address, **0x021E7740**. That’s where byte zero of the decompressed file goes in RAM. A hex editor counts from the start of the file. The processor uses the address in RAM.

```text
RAM address = overlay load address + file offset
File offset = RAM address − overlay load address
```

![Overlay editor shows memory load location](resources/dspre_v2_overlay_editor_overlay101.png)

<details>
<summary>How can I find the address from a decomp build?</summary>

In `main.lsf.in`, `After pokegear` tells the linker where to place `pokegear_app` relative to another overlay. For a matching build, look for the start of `pokegear_app` in the linker map, or read the RAM address in entry 101 of the built ROM’s ARM9 overlay table. You can also look up `PhoneCall_GetScriptId_Mother` in a symbol listing and subtract the overlay base to find the function’s file offset.

For a source-only cross-check, `OVY_102` has the same placement rule. Its [first assembly routine](https://github.com/pret/pokeheartgold/blob/master/asm/overlay_102.s#L8) starts at `0x021E7740`. Overlays that use the same memory at different times can have the same load address. Always identify the overlay as well as the address.

</details>

## 7. Find one instruction

### Predict what to search for

The compiler translates C into instructions the processor can run. **Assembly** gives those instructions names. An assembler turns the names into bytes and a disassembler reads the bytes back.

Start with `return PHONE_SCRIPT_025;`. The processor has small working storage locations called **registers**. This function returns its number in register `r0`. One way to put 25 there is a move instruction.

```text
movs r0, #0x19
```

The `#` marks a number written into the instruction. Decimal 25 is hex `19`. The compiler could also load a stored value with `ldr` or use `adds r0, #1` if `r0` already held 24. We’ll try the direct move first. A match might belong to a completely different function that also returns 25, so we’ll check the instructions on either side.

The DS ARM9 can run code in two modes. ARM instructions are four bytes long. Thumb instructions on this processor usually occupy two bytes, with a long call (`bl`) using a pair. The processor’s name alone won’t tell you the mode.

For our first search, try **Thumb**. We’ll check that choice against the surrounding instructions and, optionally, the running game. Select 32-bit ARM’s **Thumb** mode, little-endian, in [the online assembler](https://disasm.will.gl/). Use the assembly input for this instruction (`movs r0, #0x19` as above). We can see that we’re looking for the two-byte encoding `19 20`. The 16-bit encoding is `0x2019` and the low byte comes first. armips uses `mov` for this Thumb instruction.

![https://disasm.will.gl/: disassemble an instruction](resources/online_disasm_thumb_to_binary.png)

Search the working overlay for **hex bytes** `19 20`. In the clean US file there’s one match at `0xB0EA`. Let’s see whether the code around it matches Mom’s flag checks. Using the overlay in-memory location we learned above from the Overlay Editor, calculate the memory address of these bytes:

```text
0x021E7740 + 0xB0EA = 0x021F282A
```

### Disassemble a complete decision

In the hex editor select **0x28 bytes** starting at `0xB0DE`, through `0xB105` inclusive. Copy as hex and paste into the disassembly input. Set the base to **`0x021F281E`**, the RAM address of the **first byte you copied**. This lets the disassembler calculate branch destinations correctly.


![https://disasm.will.gl/: assemble some binary](resources/online_disasm_binary_to_thumb.png)

## 8. Read the result

Here’s the first check. The exact spelling of instructions and number format can vary between tools.

```text
021F281E  ldr  r0, [r5, #0x28]
021F2820  movs r1, #0x79
021F2822  bl   0x020503DC
021F2826  cmp  r0, #0
021F2828  bne  0x021F282E
021F282A  movs r0, #0x19
021F282C  pop  {r3, r4, r5, pc}
```

Read it like a field script with a flag check and a conditional jump.

1. **Prepare the arguments.** `r5` holds the address of the call context. On ARM9 a **word** is four bytes (32 bits). `ldr` reads the word at that address plus `0x28` into `r0`. That word points to the save variables and flags. `r1` gets the flag ID, `0x79`.
2. **Call the checker.** `bl` means branch with link. It calls `0x020503DC` and saves a **return address** in `lr` (the link register). This tells the checker where to resume when it finishes, here the `cmp` at `0x021F2826`. The [flag checker](https://github.com/pret/pokeheartgold/blob/master/src/save_vars_flags.c#L19-L27) returns 0 or 1 in `r0`.
3. **Choose a path.** `cmp` compares the result with zero. `bne` means **branch if not equal**. A set flag skips over the next two instructions. Otherwise we put 25 in `r0` and return.

At `0x021F282E` look for another load, `0xA7` in `r1`, a call to the **same address** and a possible return of `0x1A` (26). Both flag IDs and both outcomes match the C. That’s much stronger evidence than the search result alone.

### How can we tell it’s Thumb?

`0x021F282A` is two bytes past a four-byte boundary. An ARM instruction couldn’t start there. Thumb decoding also gave us both flag checks in the right order. That’s good evidence, provided we’ve found executable code. A hit in a hex search alone can’t tell you the mode.

<details>
<summary>Optional check in DeSmuME. Does this instruction actually run?</summary>

A breakpoint pauses the game when the processor reaches an address. Our prediction is that a call from outside before the starter will reach `0x021F282A` and a call from Mom’s map will skip it.

DeSmuME may not be the most hardware-accurate emulator, but it comes with an easy to use debugging tool.

1. Boot the build from section 2, before either assembly patch. Open the Pokégear phone outside the house.
2. Open **Tools --> Disassembler** and use the **ARM9** window. Enter `021F282A` in the breakpoint box and click **Add Breakpoint**.
3. Call Mom. When the game pauses, check the current instruction is the move of `0x19` into `r0`. If your debugger shows the CPU status register (CPSR), look at bit 5 (the **T** bit). It’s 1 in Thumb mode and 0 in ARM mode.
4. Step one instruction. You should now see `0x19` in `r0`. Resume and check the dialogue. Repeat from downstairs at home. You should get the local reply without hitting that instruction. Remove the breakpoint when finished.

See [Starcube Labs’ illustrated debugger walkthrough](https://www.starcubelabs.com/reverse-engineering-ds/#breakpoints) for the controls.

</details>

### Why does the function end with POP?

Disassemble from file offset `0xB0A4` with base `0x021F27E4` to see the beginning. The first instruction, `push {r3, r4, r5, lr}`, saves four registers on the stack. The stack pointer (`sp`) tracks the top. The next two instructions copy the context and call state into `r5` and `r4` so they survive calls to other functions.

The matching `pop` restores the saved registers and puts the saved return address into `pc`, the program counter. Execution resumes in the caller with the chosen ID in `r0`. We’ll keep that same exit in our new code.

## 9. Change one instruction with armips

Before we add a starter check, let’s test our understanding of Mom’s code. If we’ve found the right instruction, changing just the phone script ID should make Mom say “Wasn’t Professor Elm waiting for you?” every time she’d normally ask about the errand.

Look back at the disassembly in section 8. **Which instruction puts the errand script ID into `r0`?** What value would you put there instead to select the record we prepared in section 4? Try writing the replacement in hex, then predict what you’ll hear if you call again after choosing a starter.

<details>
<summary>Check your answer and see the armips patch</summary>

At `0x021F282A`, `movs r0, #0x19` puts **25** in `r0`. We want **24** instead. That’s the ID of the phone script that points to message 4. Putting 4 in `r0` would select phone script 004.

In armips, `#` marks a literal number and `0x` tells the assembler to read it as hexadecimal. Either spelling in each row produces the same bytes.

| Phone script | Hexadecimal | Decimal | Bytes |
| --- | --- | --- | --- |
| 025 (errand) | `mov r0, #0x19` | `mov r0, #25` | `19 20` |
| 024 (Elm is waiting) | `mov r0, #0x18` | `mov r0, #24` | `18 20` |

We’ll use `#24` so the number matches the script ID in the table. The game still checks whether you’ve named your rival. This branch doesn’t check whether you’ve chosen a starter yet, so you’ll hear the reminder both before and after choosing a starter.

Save the following as `demo.asm` in your working folder beside the prepared `ov101.bin` with the `04 04` edit. Any plain text editor will do (or an IDE or something like Notepad++ if you prefer/have them).

```text
; Early Pokégear v1.0.0 | US HG/SS | Overlay 101
; In-place edit at 0x021F282A | r0 = phone script ID
.nds
.thumb
.open "ov101.bin", "demo.bin", 0x021E7740
.org 0x021F282A
    mov r0, #24
.close
```

`.nds` and `.thumb` select the target. `.open` reads our prepared file and writes a separate output using the load address we found. `.org` positions the assembler at a RAM address. Lines beginning with a semicolon are comments.

</details>

### Run armips from PowerShell

1. Press **Win + X** and open **Windows PowerShell** or **Terminal** with a PowerShell tab.
2. Type `cd` followed by a space. Drag the working folder from File Explorer into the window with the left mouse button. Check that the path is quoted if it contains spaces. You can also type it yourself, for example `cd "C:\ROM Hacks\Early Gear"`. Press **Enter**.
3. Run `Get-ChildItem`. Check that `demo.asm` and `ov101.bin` are listed.
4. Run the command for the option you chose in section 1.

| Setup | PowerShell command |
| --- | --- |
| 1. On your Path | `armips demo.asm` |
| 2. In the working folder | `.\armips.exe demo.asm` |

In both cases armips looks for the files named in `.open` relative to PowerShell’s current folder by default. That’s why we changed to the working folder first.

### Compare the files

Open your prepared `ov101.bin` and `demo.bin` in HxD. Choose **Analysis --> Data comparison --> Compare** and select the two files. The first difference will be selected, you can toggle through all differences in the file with `F6`. The only difference should be at `0xB0EA`, where `19` becomes `18`. The next byte stays `20`. If you also see two message IDs change, check whether you compared against `ov101_vanilla.bin` by mistake.

With DSPRE closed, copy **demo.bin** into the project’s `arm9_overlays` folder under the name **ov101.bin**, replacing the project copy. Keep the prepared input in the separate working folder. Reopen the project in DSPRE, export the ROM and boot it with your in-game save.

**Try two calls outside the house.** Before the starter, Mom should remind you about Elm. After the starter, she’ll still say the same thing. We’ve proved we can choose a different conversation. Now we need to choose between them.

## 10. Make room for another check

At `0x021F282A` the game has already ruled out local and incoming calls and checked that the rival hasn’t been named. That’s exactly where we want to ask one more question. The trouble is that `mov` and `pop` give us just four bytes. Immediately afterwards, at `0x021F282E`, the savings check begins. 

Four bytes are enough for one Thumb `bl`. We’ll replace the two instructions with a branch to a routine in a separate file. The branch is our **hook** and the new routine is our **payload**. This keeps the rest of Mom’s function intact. There’s a second way to do it without an extra file in the advanced exercise below.

### Prepare the synthetic overlay

The most common and accessible way to generate additional space for a HGSS ROM Hack using DSPRE is the **Synthetic Overlay** (otherwise know as the ARM9 Expansion).

1. Open DSPRE’s **Patch Toolbox** and apply **ARM9 Expansion** if it hasn’t already been applied. Save and close DSPRE.
2. Find `unpacked/synthOverlay/0000` in the project. The filename has four zeroes and no extension. 
3. Copy it to the working folder beside the prepared `ov101.bin` from section 4. Keep an untouched backup of each input (e.g. `0000_vanilla`).

![DSPRE: Patch Toolbox ARM9 Expansion](resources/dspre_v2_applying_arm9_expansion.png)

The standard HGSS patch loads this **synthetic overlay** into RAM at `0x023C8000`. A fresh expansion gives us `0x16000` bytes (88 KiB). In this exercise the synthetic overlay is empty, but let's pretend that other code has been injected into early space, and we'll inject our payload at file offset `0x2000` for this example.

```text
0x023C8000 + 0x2000 = 0x023CA000
```

If the file is missing or the size differs, check the expansion before continuing. If you’ve already installed other patches, check their allocations first. `0x2000` is a choice for this clean example. Zero bytes alone can’t tell you whether a range is available.

### Keep a record of your edits

Months from now, how will you know which space is still available or which hook leads to a particular routine? A text file, an Excel sheet or comments in the patch can all work. Here’s one way to record this example, with both ends of each range included.

| Mom’s early call | File | File offsets | RAM start |
| --- | --- | --- | --- |
| Hook, 4 bytes | `arm9_overlays/ov101.bin` | `0xB0EA–0xB0ED` | `0x021F282A` |
| Payload, 20 bytes | `unpacked/synthOverlay/0000` | `0x2000–0x2013` | `0x023CA000` |
| Message IDs, 2 bytes | `arm9_overlays/ov101.bin` | `0x114CC–0x114CD` | `0x021F8C0C` |

The game version, original bytes and assembly filename are useful too. Update your notes if the routine moves or grows. For example, the [Editing Moves guide](../editing_moves/editing_moves.md) puts a table in the same synthetic overlay.

## 11. Add the starter check

### Follow the two paths

Our routine will load the flags pointer from `r5` and call the same checker we found in section 8, this time with `0x6A`. If the result is zero, return 024. Otherwise branch to `Errand` and return 025.

There’s one detail to get right. The hook’s `bl` puts a new return address in `lr`. Returning there would drop us into the savings check. We want to finish Mom’s function instead. Its original `push` already saved its caller’s return address on the stack, so **both paths end with the original** `pop {r3, r4, r5, pc}`. That’s why we can call the flag checker and then return directly to the caller.

### Assemble both files

Check the working copy of `ov101.bin` contains `19 20 38 BD` at `0xB0EA` and `04 04` at `0x114CC`. If you see `18 20 38 BD`, you’re looking at the demo. Use the prepared input from section 4.

Save this as `synth.asm` alongside the two inputs. The first `.open` writes the hook to a copy of Overlay 101. The second writes the new routine to a copy of `0000`.

```text
; Early Pokégear v1.1.0 | US HG/SS | DSPRE ARM9 Expansion
; Hook: Overlay 101 at 0x021F282A, replacing mov and pop
; r5 = call context, r0/r1 = arguments, r0 = script ID
; The original function already saved r3, r4, r5 and lr.
.nds
.thumb

HOOK_ADDR        equ 0x021F282A
SYNTH_BASE       equ 0x023C8000
INJECT_ADDR      equ SYNTH_BASE + 0x2000
FLAG_GOT_STARTER equ 0x6A
.definelabel Save_VarsFlags_CheckFlagInArray, 0x020503DC

; Hook in Overlay 101
.open "ov101.bin", "early.bin", 0x021E7740
.org HOOK_ADDR
    bl CheckStarter
.close

; Payload in the synthetic overlay
.open "0000", "synth.bin", SYNTH_BASE
.org INJECT_ADDR
CheckStarter:
    ldr r0, [r5, #0x28]    ; Pointer to the saved flags
    mov r1, #FLAG_GOT_STARTER
    bl Save_VarsFlags_CheckFlagInArray
    cmp r0, #0
    bne Errand
    mov r0, #24            ; Elm is waiting
    pop {r3, r4, r5, pc}
Errand:
    mov r0, #25            ; How is the errand going?
    pop {r3, r4, r5, pc}
.close
```

`equ` gives a value a name. You’ll see names like `INJECT_ADDR` in other patches. They’re chosen by the author, so check how each patch defines them.

- `HOOK_ADDR` is where we replace two instructions in Mom’s function.
- `SYNTH_BASE` tells `.open` where byte zero of `0000` loads in RAM.
- `INJECT_ADDR` tells `.org` where to write our routine. Adding `0x2000` to the base gives `0x023CA000`, the address we calculated in section 10.

In section 8 we saw `bl 0x020503DC`. The decompilation calls that function `Save_VarsFlags_CheckFlagInArray`, but the game binary doesn’t store that name. We use `.definelabel` to tell armips which address the name refers to.

We could write `bl 0x020503DC` directly. Writing `bl Save_VarsFlags_CheckFlagInArray` tells us what the call does without having to look up the address (and is useful when looking back at older patches, or those created by others). Both assemble to the same instruction at this location.

For our own labels, `CheckStarter:` and `Errand:`, armips works out the addresses from where we place them in the patch.

:::info[Optional size check]
To have armips check that the hook fits, put `.area 4` immediately before `bl CheckStarter` and `.endarea` immediately after it. If the enclosed code exceeds four bytes, armips reports an error. You can do the same for the 20-byte routine with `.area 0x14` before `CheckStarter:` and `.endarea` after the last `pop`.
:::

From the same working folder, run the command for your setup.

| Setup | PowerShell command |
| --- | --- |
| 1. On your Path | `armips synth.asm` |
| 2. In the working folder | `.\armips.exe synth.asm` |

### Check and install both outputs

Use the same file comparison as before. Both outputs should keep the size of their respective inputs. Differences must stay within the ranges below. Some bytes inside a range may already match.

| Compare | Allowed differences | Install the output as |
| --- | --- | --- |
| `ov101.bin` and `early.bin` | `0xB0EA–0xB0ED` | `arm9_overlays/ov101.bin` |
| `0000` and `synth.bin` | `0x2000–0x2013` | `unpacked/synthOverlay/0000` |

With DSPRE closed, copy **both** outputs into the project under the names shown. The hook needs its destination. Reopen DSPRE, export the ROM, boot it and choose **Continue** with your pre-starter save.

<details>
<summary>Can I keep my patches elsewhere or edit the project files directly?</summary>

Yes. For repeat builds, close DSPRE and `cd` to the contents folder containing `arm9_overlays` and `unpacked`. If armips is on your Path, run `armips "C:\My Patches\synth.asm"` after making the changes below. If you chose option 2, replace `armips` in that command with `&` followed by the quoted full path to your copy of `armips.exe`. Substitute your own patch path in either case.

You’d need to change **both** `.open` lines to match that layout. With only a filename and a load address, armips edits each file in place.

```text
.open "arm9_overlays/ov101.bin", 0x021E7740
.open "unpacked/synthOverlay/0000", SYNTH_BASE
```

These replace the two lines in their original positions. Keep the code and `.close` between them. Back up both files first and make sure the project overlay already includes section 4’s `04 04` edit. The assembly only writes the hook and payload. For this first walkthrough, the separate outputs let you inspect both changes before installing either.

</details>

## 12. Test the change

Make ordinary calls from outside the house unless specified. Save before each major story event if you want to repeat a check.

| Test | Expected result |
| --- | --- |
| Downstairs on Mom’s map | Local response (023) |
| Outside before the starter | Elm is waiting (024) |
| After choosing a starter | Errand (025) |
| Leave town westwards | Elm registers his number once |
| After collecting the Mystery Egg, before naming the rival | Still the errand (025) |
| After naming the rival, before the savings conversation | Come home (026) |
| After naming your rival and finishing the lab scene, skip the visit home. Follow Route 30 north past Bug Catcher Don towards Route 31 to trigger a call from Mom. | Mom calls and asks whether to save money for you. |
| Call again after accepting or declining | Normal location and savings conversation |

Repeat the early calls with both player genders. Save, restart and call again. Check that speaking to Mom after getting the starter doesn’t replay the dialogue announcing that you received the Pokégear.

{/* Screenshots: the two calls from the same spot before and after choosing the starter. */}

### If something goes wrong

| Symptom | First check |
| --- | --- |
| Can’t find the original bytes | File size, game version, decompression and hex search mode |
| armips reports a branch error | Check Thumb mode, both load addresses and the labels against the listing. |
| Nothing changed | Reopen the project copy of `ov101.bin` and check the bytes. Boot the newly exported ROM. |
| Always getting the reminder | Check that the demo has been replaced and that the lab still sets `0x6A`. |
| Wrong line for one player gender | Check both message IDs at `0x114CC`. |
| The call freezes or crashes | Restore your backup. Check that ARM9 Expansion is active, both outputs were installed and the hook points to the loaded routine. |

<details>
<summary>Optional debugger check</summary>

With the example addresses, break at `0x023CA000` to check the hook gets you into the new routine. Then break at `0x023CA008`, just after the flag check. Before choosing a starter, `r0` should be 0. Afterwards it should be 1. After naming the rival, neither breakpoint should trigger on an ordinary call. If the hook at `0x021F282A` runs but the new routine looks wrong, check the contents of `0000` and whether the expansion loaded it.

</details>

## 13. Follow-up Exercises

### Give Professor Elm another conversation

After you’ve received the Everstone and before your seventh badge, Elm can choose between two conversations about Eggs. Can you add his Pokérus conversation to that pool once the player has heard about Pokérus?

Keep his local and story calls intact. Try solving each part before opening the next hint.

<details>
<summary>Hint 1. Where is the decision?</summary>

Look for `PHONE_SCRIPT_014` in [Elm’s selector](https://github.com/pret/pokeheartgold/blob/master/src/application/pokegear/phone/scripts/phone_scripts_prof_elm.c). Find the branch that checks the badge count, hatched Egg and Everstone.

</details>

<details>
<summary>Hint 2. Which flag and possible outcomes?</summary>

Further down, Elm already checks `FLAG_WAS_TOLD_ABOUT_POKERUS`. Keep 014 and 015 available in both cases. Allow 022 only when the flag is set.

</details>

<details>
<summary>Hint 3. Why won’t changing 2 to 3 work?</summary>

Adding a random number from 0 to 2 to 014 gives 014, 015 or **016**. Find a way to map the third outcome to 022. Test each outcome with the flag clear and set. A few calls without hearing the new line won’t tell you whether it’s reachable.

</details>

<details>
<summary>Hint 4. Test without waiting for Pokérus</summary>

In a test copy, give a nearby NPC a temporary field script that runs `SetFlag 0x65` before it ends. That’s [`FLAG_WAS_TOLD_ABOUT_POKERUS`](https://github.com/pret/pokeheartgold/blob/master/include/constants/flags.h). This simulates having been told about Pokérus without infecting a Pokémon. Keep a save from before the test, call Elm with the flag clear, speak to the NPC and try again. Restore your save and remove the test edit afterwards.

</details>

### Advanced exercise. Can you fit Mom’s check inside Overlay 101?

Start with the prepared section 4 file on a separate copy. Leave out the synthetic overlay hook. Can you fit the savings check and starter check, including their returns, into the **30 bytes** from `0xB0E8` through `0xB105`? Keep the rival comparison immediately before this range.

<details>
<summary>Hint 1. Look for a repeated exit.</summary>

Disassemble the original code at `0x021F27FC` and `0x021F283E`. Both places end with the same four instructions.

```text
movs r0, #4
strh r0, [r4, #0x20]
movs r0, #0
pop  {r3, r4, r5, pc}
```

`strh` writes two bytes. Here it selects Mom’s type 4 handler. Can the savings path branch directly to the first copy? Check that `r4` and the stack still have the right values. Land **after** the scripted call’s flag write. Sharing that exit saves eight bytes.

</details>

<details>
<summary>Hint 2. Use consecutive script IDs.</summary>

The original 025 return contributes another four bytes. With twelve bytes for your new path, try replacing the second comparison and two separate returns with `add r0, #24` and one `pop`. The checker returns exactly 0 or 1. Work out which script each sum selects.

That leaves two bytes for the branch after the rival comparison and sixteen for the savings check and 026 return. Reassemble any calls you move, then repeat the section 12 tests.

</details>

<details>
<summary>Using HG Engine or Dynamic Headers?</summary>

**HG Engine** uses the memory that DSPRE’s synthetic overlay would occupy, so skip the ARM9 Expansion setup in section 10 on an HG Engine project. [HG Engine’s configuration guide](https://github.com/BluRosie/hg-engine/blob/main/CONFIG.md) recommends making code edits through the engine’s own build.

You can still use **Dynamic Headers** with HG Engine. In HGSS, this DSPRE patch moves the map headers out of the original ARM9 table and into separate files packed in `a/0/5/0`. The original table occupies 12,960 bytes ([540 headers](https://github.com/pret/pokeheartgold/blob/master/include/constants/maps.h#L544) × [24 bytes](https://github.com/pret/pokeheartgold/blob/master/include/map_header.h#L12-L40)) in vanilla HGSS. That makes it a sizeable potential code cave, an area you can reuse for your own code once you’ve verified it’s no longer needed. The old bytes can still be visible in `arm9.bin`.

One way to keep track of reclaimed space is to back up ARM9, verify the old table’s exact boundaries and check that the game, tools and other patches no longer read or write that range. Only then overwrite the retired bytes with `00`, keeping the file size unchanged. This makes the remaining space easy to spot in a hex editor.

Keep a list of each allocation’s start, size and purpose. Code and data can contain zeroes too, so use the list to decide where the next patch can go. If you can’t account for the old table’s references, leave it alone.

</details>

## 14. Further reading

### Instructions and assembler directives

The processor executes instructions like `mov` and `bl`. GBATEK’s [Thumb instruction summary](https://mgba-emu.github.io/gbatek/#thumb-instruction-summary) and [ARM instruction summary](https://mgba-emu.github.io/gbatek/#arm-instruction-summary) list them by instruction set.

Directives tell the assembler how to build a file. The [armips manual](https://github.com/Kingcom/armips/blob/master/Readme.md) covers the directives we’ve used and others you’ll see in patches.

- `.fill 8, 0x00` writes eight zero bytes, for example to clear the unused end of a block you’ve replaced.
- `.align 4` adds padding as needed so the next item starts on a four-byte boundary.
- `.pool` places pending constants used by instructions such as `ldr r0, =0x12345678`. Put the pool within reach of the load and somewhere execution won’t fall through into the data, such as after a return.

### More projects and tutorials

- **Read someone else’s patch.** Browse the [HGSS patches in G4Patcher](https://github.com/KalaayPT/G4Patcher/tree/master/patches/HG_SS). Try [ButtonScript_HG_SS.asm](https://github.com/KalaayPT/G4Patcher/blob/9db7b5a6486189590ab240d787cd778ca5b67209/patches/HG_SS/Code%20Injection%20%28needs%20arm9%20expansion%29/ButtonScript_HG_SS.asm). Can you find the hook, follow `bl PortaPC` and work out which button starts which field script? Which lines make more sense now than they did before this guide?
- **Find a mechanic from scratch.** [Reverse Engineering a DS Game](https://www.starcubelabs.com/reverse-engineering-ds/) uses Explorers of Sky to introduce Ghidra, breakpoints and following values through code.
- **Write a larger modification.** BluRose’s [Code Injection](../hgss-code_injection/hgss-code_injection.md) explains hooks and linking C functions. The [transparent textbox project](https://github.com/BluRosie/hg-transparent-textbox) is an example for English HeartGold.
- **Explore other conversations.** The [Pokégear Phone System](../hgss-pokegear_phone_system/hgss-pokegear_phone_system.md) covers contact data, triggers and phone records.
- **Research another game mechanic.** Search [pokeheartgold](https://github.com/pret/pokeheartgold) or [pokeplatinum](https://github.com/pret/pokeplatinum) for a familiar constant and follow its uses. Addresses differ between games.

## 15. Asking for help

Include the game, region, revision and any existing patches. Link the function you’re modifying, name the overlay and give both the file offset and RAM address. Share your assembly, any error text and the shortest steps that reproduce the problem.

For example, “On US HeartGold, calling Mom outside before the starter still gives 025. My breakpoint at `0x023CA000` is never reached. I checked `0xB0EA` in the exported overlay and found …” gives someone a specific place to start.
