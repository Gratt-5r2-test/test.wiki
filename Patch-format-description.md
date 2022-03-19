# Main
It is recommended to use Notepad++ to edit patch files, and also install the syntax highlighting extension from the Resource manager under the `Syntax .patch` section. It is advisable to use only `ANSI` encodings, or `UTF-8` with BOM and `Unicode` with BOM. The rest can lead to unexpected consequences. The startup priority is defined by the underscore at the prefix of the file name. The more underscores, the higher the priority. If there are no underscores, then `Union.patch` is run first, then all the others.

<details>
  <summary>Syntax</summary>

```
/*
 * Union PATCH
 * -----------
 * The patch file is a script that allows you to change any areas
 * process memory. Does not require pre-compilation, but
 * all .patch files located in game directories or VDF volumes,
 * will be launched by the game automatically. The script is
 * case-insensitive, for each block of operators allocated
 * one line at a time.
 *
 * Below is a short example of a typical file
 * patches and comments for each instruction.
 */


// The #disable [<PATCH NAME>] instruction is used to disable the execution of patches.
// It has the highest priority. This means that in whatever file
// the listed patches were found - they will definitely be disabled.
#disable [Reference]
#disable [Cast]


// Patch routines are executed inside #engine [<ENGINE>] blocks.
// These are the blocks that are executed when specific exe files are run.
// exe can be specified as crc32 from exe file,
// and tags (G1, G1A, G2, G2A). To perform patches for multiple
// platforms, separate them with commas. Or do not specify
// arguments in general, then the block will be executed regardless of exe.
// There can be several such #engine blocks per file.

  // The #patch [<NAME>] block works as a patch procedure.
  // All patch blocks are executed automatically one by one.
  // Each block can have its own set of local variables,
  // however, if the block is called `GLOBAL DATA`, then the variables inside it
  // can be used Globally - by all other patch blocks.
  #patch [GLOBAL DATA]
     // Any patch can be declared and used inside patch blocks.
     // types described below. By default, patches are of 4 basic types:
     // INT is an integer associated with 12345, 0x12345
     // FLOAT - real, associated with 123.45
     // BOOL - boolean, associated with True, False
     // HEX - string / bytecode, associated with "12345", '12 34 05 '
     //
     // Let's get deeper on the last type in more detail. This type can be used
     // both a string and a regular byte array. Moreover, the dimension is
     // variable can be calculated using the GetHexSize function, or set via SetHexSize.
     // or SetHexAutoSize. The HEX + HEX operator will work on the principle of addition
     // lines. The use of a single quote (') is interpreted by the patch as

     // a sequence of bytes separated by a space.
    INT GlobalInteger = 100
    FLOAT GlobalFloat = 200.0
    HEX GlobalHex     = "300" + "400"
    BOOL GlobalDeclaration
  #/patch


  #patch [Reference]
    // Besides regular types, there are also reference types. These are the types
    // memory which is not defined by the patch program, but by some area in
    // process. The peculiarity of such links is not only that through
    // they can be assigned values to any area of the process memory, but even then
    // that they are unlocking the write-protected memory on their own.
    // Unlike variables, reference variables must be defined with a specific address.
    // To do this, add the @ symbol after specifying the link type.

    // An integer is specified as the address.
    INT @IntegerRef = 0x12345678 + GlobalInteger
    HEX @HexRef     = 0x87654321

    // After defining the link, it can take part in expressions, and
    // its value will be strictly linked to the address it was defined by.
    IntegerRef = GlobalIntegerRef + 800
    HexRef     = '12 34 56 78 9A BC'


     // a reference variable (a warning will be displayed in the debug console).
     // Also, if necessary, you can directly work with links without creating any
     // variables. To do this, instead of a unique identifier, either
     // number, or INT variable with address. Be careful when using a variable
     // as the address of such a link, because syntactically this is identical to the definition

     // a reference variable (a warning will be displayed in the debug console).
    FLOAT @0x12345678         = 50.5
    FLOAT @(0x12345678 + 400) = 35.3
    FLOAT @GlobalInteger      = 10.1 // Not a variable! GlobalInteger is an INT variable from
                                      // GLOBAL DATA block, which defines the link address!

     // Links can not only define some memory area, but also parameters
     // INI files. To do this, instead of the address, you should specify the file: block: parameter.
     // SystemPack, Game (Gothic.ini), Mod (<Mod> .ini) and Overrides_SP. can be specified as a file.
    // The latter allows you to override the SystemPack values without editing its original object,
    // but having higher priority over it.
    INT @SystemPack:Core:ShowDebugWindow = true
  #/patch


  #patch [Cast]
    // Type casts in patches can be either automatic or explicit.
    // Automatic type casting means that the type of the right operand in the expression
    // will be cast to the type of the left operand. To make an explicit cast,
    // put the name of this type before the operand.
    INT   Value        = 5

   FLOAT AutoCast = 10.0 + Value * 5.3 // = 35.0 - data loss, as INT * FLOAT is converted to INT * INT
   FLOAT ExplicitCast = 10.0 + FLOAT Value * 5.3 // = 36.5 - accuracy does not suffer, since FLOAT INT * FLOAT is converted to FLOAT * FLOAT


     // Casting to HEX and back works differently. HEX, as it were, removes the type from the object,
     // converting it to a set of bytes. The reverse operation works according to this principle,
     // when a set of bytes is cast to some type.
    INT SourceInt   = 65535
    HEX CastedHex   = HEX SourceInt // = '00 00 FF FF', data size 4 bytes
    INT RestoredInt = INT CastedHex // = 65535
  #/patch


  #patch [Operetor IF]
    // Patches support conditional IF blocks. The expression passed to them must
     // cast to BOOL. If the value is True, then the block will be executed.
     // Otherwise - skipped, and if there is an ELSE block, the last one will be executed.
    IF BOOL @SystemPack:Core:ShowDebugWindow != true
      MessageBox("Debug window disabled")
    ELSE
      MessageBox("Debug window enabled")

      // sub if
      IF INT @0x12345678 > 500
        MessageBox("Block works")
      END
    END
  #/patch


  #patch [Memory pages]
     // Sometimes patches need enough space in memory to store any
     // bytecodes, or for storing information. In this case, using patches you can
     // allocate memory pages with read, write and execute access. Use
     // function AllocPage (INT index, INT size) to allocate the page with the index index
     // (any free, but not less than 1) and size.
     AllocPage(15, 1024)


     // To refer to the page, use the hexadecimal address format, where instead of
     // `0x` indicates the index of the selected page in decimal format. Then the address will be calculated as
     // <page address> + <offset>
     HEX @pageStart = 15x00000000 // Create a link, the address of which corresponds to the beginning of the 15th memory page
     HEX @pageRandom = 15x00000111 // Create a link whose address corresponds to the beginning of the 15th page of memory + 0x111 bytes
  #/patch


  #patch static [Keyword 'static']
    // The static keyword is used when it is necessary to optimize loading
    // patches that have no conditional statements or dynamic operations. Patch,
    // containing only bytecode is great for this purpose. Union
    // writes all static patched memory and saves it to disk
    // in one big piece. At the next start, if the patch has not changed,
    // binary data will be immediately put into memory, and static blocks
    // patches - excluded from parsing.
 
    HEX @ 0x007524A6 = 'E9 EB C2 F1 FF'
    HEX @ 0x0066E796 = '8B 0D 50 16 8D 00 8B 11 6A 05 FF 52 04 3C 01 0F 85 73 40 0E 00 E8 E8 47 16 00 E9 F6 3C 0E 00'

    // If the patch is executed from a VDF volume, a file for such patch
    // will not be created with  static memory, however it can be read if
    // such a file was  pre-created and placed next to the original patch.
  #/patch
#/engine


/*
 * A list of built-in functions
 */


// Returns the square root of value of a number
INT or FLOAT Sqrt(INT or FLOAT value)

// Displays a message with a string
// from the listed args arguments
VOID MessageBox(args ...)

// Print a message to the console with the string
// from the listed args arguments
VOID PrintScreen(args ...)

// Allocates memory page with index index
// (any unique, but not less than 1) and size bytes
VOID AllocPage(INT index, INT size)

// frees the memory page at index index
VOID FreePage (INT index)

// Returns the used memory size of the HEX object
INT GetHexSize (HEX value)

// Sets the used memory size of the HEX object
VOID SetHexSize (HEX value, INT size)

// Automatically sets the used memory size
// HEX of the object, aligning it as a string at the \ 0 character
VOID SetHexAutoSize (HEX value)

// Loads the libName library into memory
VOID LoadLibrary (HEX libName)

// Returns the base address of the module moduleName, otherwise -1
INT ModuleBase (HEX moduleName)

// Returns the minimum of the two values value1 and value2
INT or FLOAT Min (INT or FLOAT value1, INT or FLOAT value2)

// Returns the maximum of the two values value1 and value2
INT or FLOAT Max (INT or FLOAT value1, INT or FLOAT value2)

// Returns currentValue, but not
// less than minValue and not more than maxValue
INT or FLOAT Lim (INT or FLOAT minValue, INT or FLOAT currentValue, INT or FLOAT maxValue)

// Displays a message containing the sequence
// from size bytes of object bytePtr. With no size argument
// the string length will be taken automatically according to the size of the bytePtr object.
VOID HexViewBox (HEX bytePtr, INT size = auto)

// Finds and replaces from byte sequence with to
// sequence of bytes starting at startAddress and length
VOID FindAndReplace (HEX from, HEX to, INT startAddress, INT length)

// Create iniParameterRef key in ini file, if before
// it was not created and assigns an initial value to it
VOID OptionDef (INT or FLOAT or BOOL or HEX iniParameterRef, INT or FLOAT or BOOL or HEX value)

// Returns the size of the module moduleName, otherwise -1
INT ModuleSize (HEX moduleName)

// Creates a console window
VOID ShowCmd ()

// Destroys the console window
VOID HideCmd ()

// Returns the address of the symbol symName from
// module moduleName, otherwise -1
INT ImportSymbol (HEX moduleName, HEX symName)

// Fill memory with startAddress
// bytePtr template with length length
VOID MemSet (INT startAddress, HEX bytePtr, INT length)

// Copies memory starting at startAddress
// in placeAddress with length
VOID MemCopy (INT startAddress, INT placeAddress, INT length)

// Returns the window handler windowName class className
INT FindWindowHandle (HEX className, HEX windowName)

// Loads plugins pluginNames, separated by commas
// and returns the number of successful downloads
INT LoadPlugins (HEX pluginNames)

// Returns the text version of Union
HEX GetUnionVersion ()

// Renames file oldName to newName
VOID RenameFile (HEX oldName, HEX newName)

// Copies file oldName to newName with replace condition (rue by default)
VOID CopyFile (HEX oldName, HEX newName, BOOL replace = true)

// Move file oldName to newName
VOID MoveFile (HEX oldName, HEX newName)

// Delete file fileName
VOID DeleteFile (HEX fileName)

// Checks if file fileName exists
BOOL FileExists (HEX fileName)

// Prints all patch functions to the console
VOID ShowFunctionList ()

// Returns the path to the Steam directory
HEX FindSteamDirectory ()

// Returns the ID of the process named procName
INT GetProcessID(HEX procName)

// Creates a new process procName and command line cmdLine
// and returns the ID of the created process, otherwise -1
INT StartProcess(HEX procName, HEX cmdLine)

// Concatenates all args passed to the function
// into a text string and returns it
HEX Concat(agrs ...)

// Returns the current screen resolution in X
INT GetScreenSizeX()

// Returns the current screen resolution in Y
INT GetScreenSizeY()

// Restarts the game
VOID Restart()

// Creates a jump instruction at 'addressFrom' to 'memTo' memory
// Replaces 5 bytes at 'addressFrom'
VOID JMP(INT addressFrom, HEX memTo)

// Creates a call instruction at 'addressFrom' on 'memTo' memory
// Replaces 5 bytes at 'addressFrom'
VOID CALL(INT addressFrom, HEX memTo)

// Returns the language used in Union
// Rus = 1, Eng = 2, Deu = 3, Pol = 4
// Rou = 5, Ita = 6, Cze = 7, Esp = 8
INT GetLanguage()

// Returns the address of the 'reference'
INT GetRefAddress(HEX or INT or FLOAT reference)
```
</details>

# API calls
Calls from patches can be made using the calling convention of `_cdecl` and `_stdcall` at a known or imported address. To call an arbitrary function, it is enough to cast its address `HEX@`. The number and types of parameters are ignored and controlled exclusively by the programmer. An example of calling the MessageBoxA function using the call API:

<details>
  <summary>Syntax</summary>

```
    // API implementation example
    #patch
        INT MB_YESNO        = 0x00000004
        INT MB_ICONQUESTION = 0x00000020
        INT IDYES           = 6
 
        // Importing a function and then calling it. If the function returns
        // value, then it will be returned as an INT value, which
        // can be cast to another type
        HEX @imp_MessageBoxA = ImportSymbol("User32.dll", "MessageBoxA")
        INT result = imp_MessageBoxA(0, "Hello, world!\0", "\0", MB_YESNO | MB_ICONQUESTION)
 
        // Test, if the answer was YES, then it will be
        // an additional message is displayed on the screen.
        IF result == IDYES
            MessageBox("Selected choice YES")
        ELSE
    #/patch
```
</details>

Example of the real game patch
<details>
  <summary>Syntax</summary>

```
    #patch [Lost sound fix in DirectSound3D provider]
        INT impSetSampleCone = ImportSymbol("Mss32.dll", "_AIL_set_3D_sample_cone@16")
        IF impSetSampleCone
            FLOAT inner = 360.0
            FLOAT outer = 0.0
            #assembler [impSetSampleCone]
                mov     dword ptr [esp+8h], $inner
                mov     dword ptr [esp+0Ch], $outer
                orgcode
            #/assembler
        END
    #/patch
```
</details>

# Inline assembler
The assembler block generates a piece of bytecode in memory with read, write, and execute access. To be able to access memory, the program creates a variable of the `HEX@` type by the name of the block, which refers to this memory. The length of the bytecode can be determined using the `GetHexSize` function. An insertion can be placed both in the global area of the document (inside the `#engine` block), or inside a specific patch. In this case, if the insertion is enclosed within the `IF` statement, the bytecode generation will occur according to the expression of the conditional block.

There are two types of Assembler insertions:
1. `Dynamic` insertion - an assembler block can be built and called directly. This type is used by default.
2. `Static` insertion - the assembler block is assembled for a specific memory area. The only difference from the previous one is that all offsets are calculated relative to an explicitly specified base address. The generated bytecode must be copied to the required memory area (see the `MemCopy` function).

Assembler insertions can have two parameters, which are enclosed in square brackets:
1. Name is required. It is indicated by the word name (approx. Name:MyAsmProc). If the word name is absent, the block name will be the first word enclosed in square brackets.
2. The base address is a formal parameter. It is indicated to create a `static` insert, defined by the word base (example: Base:0x004B44A2). If the parameter is absent, the base address will be calculated automatically [recommended] (that is, such an insert will be `dynamic`).

Assembler insertion can be called both directly from the patch and from the engine:
1. You can call the generated bytecode directly by calling the API through the created `HEX@` variable. See point **API calls**.
2.1. With `dynamic` insertion, the bytecode must be accessed from the engine through the `jmp` or `call` commands (depending on the task). To do this, you can use the same-named patch functions (see `jmp` and `call` functions), which will automatically calculate the offset to the selected insert. This method will require replacing 5 bytes in the engine to implement the transition.
2.2. With `static` insertion, the bytecode must be placed in the memory area for which it is intended. This can be done using the `MemCopy` function, passing memory as an argument through the created `HEX@` variable.

Variables from patches can be passed to the assembler insertion. To do this, you must specify the `$` operator before the variable name. If the type of the operand is `rm` or `mem`, the address of the variable will be taken. Otherwise, its value will be taken. An exception is the `HEX` type, from which only the address can be taken. If a variable participates in the patch as a data store (`rm` or `mem`), then it will not be unloaded from memory so that the bytecode can use it throughout the lifetime of the process.

An example of passing a value from variableA to variableB
<details>
  <summary>Syntax</summary>

```
    #patch
      INT variableA = 10
      INT variableB
      #assembler [AsmCopyVariable]
        mov eax, $variableA
        mov [$variableB], eax
        ret
      #/assembler
      AsmCopyVariable() // API calling
      MessageBox(variableB)
    #/patch
```
</details>

An example of multiple output of MessageBoxA from winAPI. Loop showing MessageBox until the user presses the YES button:
<details>
  <summary>Syntax</summary>

```
    // Using patches and assembler inserts, we implement a block,
    // which will print messages to the screen until
    // the user agrees to the repeat it.
    #patch
        // Importing the address of the function
        INT proc = ImportSymbol("User32.dll", "MessageBoxA")
 
        // Define window parameters, in particular
        // YES/NO buttons to answer
        INT MB_YESNO        = 0x00000004
        INT MB_ICONQUESTION = 0x00000020
        INT IDYES           = 6
        INT flags           = MB_YESNO |  MB_ICONQUESTION
        HEX captionText     = ""
        HEX messageText     = "Show message again?\0"
 
         // Define the assembly in which it is implemented
         // the loop call of MessageBoxA until
         // user clicks IDYES
        #assembler [name:ShowMessage]
        tryAgain:
            push    $flags          ; flags
            push    $captionText    ; caption
            push    $messageText    ; text
            push    0               ; hwnd
            call    $proc
            cmp     eax, $IDYES
            jz      tryAgain
            ret
        #/assembler

        ShowMessage()
    #/patch
```
</details>

Example of the real game patch
<details>
  <summary>Syntax</summary>

```
    #patch [Disable inventory key in dialogs]
        #assembler [DisableInvKey]
            push    ecx
            call    0x0072ABD0      ; GetInformationManager
            mov     eax, [eax+2Ch]  ; IsDone
            test    eax, eax
            pop     ecx
            jz      return
            call    0x006BB0A0
        return:
            jmp     0x0065F0D5
        #/assembler
        JMP(0x0065F0D0, DisableInvKey)
    #/patch
```
</details>

# Advanced inline assembler
These are slightly improved assembler insertions, which significantly reduce the number of operations for the programmer.
Such insertions do not need to be called manually, since they immediately create a transition to their memory area.
They also automatically create a jump back to the original function.
Well, in conclusion - insertions remember the instructions replaced by themselves and allow, if necessary, to call them with the `orgcode` command. In this case, the original instructions will be additionally cleaned up with the `nop` instruction so that the debugger can correctly disassemble the changed memory range.

1. An advanced instruction is considered if the name of such an insertion is an address and does not contain any parameters. A transition to this insertion will be created automatically. Implementation example:
```
#assembler [0x0068CF02]
```

2. The insertion creates a return transition automatically, but if you need to specify the return address manually, the address can be specified in the parameters of the closing tag:
```
#/assembler [0x0068CF08]
```

3. The `orgcode` command substitutes the insertion instructions that were replaced when the insertion transition was created. In this case, if the replaced instruction is another transition (including a call), then all offsets will be automatically recalculated. You can refer to orgcode anywhere in the bytecode (as far as the logic requires it):
<details>
  <summary>Syntax</summary>

```
    #patch [Close alpha-lines on multipage documents]
        #assembler [0x0068CF06]
            mov     ebx, [edi+48h]
            imul    ebx, -2
            add     eax, ebx
            orgcode
        #/assembler
    #/patch
```
</details>

When referring to `orgcode`, you can skip some of the original instructions if they are not needed. The `+` operator is used for this.
As an example, we have the following code, in which we only need to replace the imul instruction:
```
0068CF02    imul    eax, [edi+40h]        4 bytes
0068CF06    add     ecx, eax              2 bytes
0068CF08    mov     [esp+24h+var_8], ecx  4 bytes
0068CF0C    lea     esp, [esp+0]          4 bytes
```
When creating an insert, a 5-byte jump will be placed in this code. It will completely overwrite the imul instruction, but also add, since at least 5 bytes must be replaced. Thus, in orgcode there will be two instructions, the sum of the sizes of which gives 6 bytes. The modified code will look like this:
```
0068CF02    jmp     [asm]                 5 bytes
0068CF07    nop                           1 byte
0068CF08    mov     [esp+24h+var_8], ecx  4 bytes
0068CF0C    lea     esp, [esp+0]          4 bytes
```

Since by condition we replace only imul, then when referring to orgcode, you need to skip this instruction.
To do this, we use the `+` operator, indicating how many instructions to shift the substitution:
<details>
  <summary>Syntax</summary>

```
    #patch [Close alpha-lines on multipage documents]
        #assembler [0x0068CF02]
            imul    eax, [$multiplier]
            mov     ebx, [edi+48h]
            imul    ebx, -2
            add     eax, ebx
            orgcode +1
        #/assembler
    #/patch
```
</details>

Example of the real game patch
<details>
  <summary>Syntax</summary>

```
    #patch [Dont reset active npcs at midnight]
        #assembler [0x0069E543]
            orgcode
            mov     eax, [ebx+00A8h]
            test    eax, eax
            jnz     69E75Eh
        #/assembler
    #/patch
```
</details>

***
### See also
← [How patches works](https://github.com/Gratt-5r2-test/test/wiki/How-patches-works) | [Engine patches description](https://github.com/Gratt-5r2-test/test/wiki/Engine-patches-description) →