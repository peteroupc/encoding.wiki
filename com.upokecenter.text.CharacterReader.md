# com.upokecenter.text.CharacterReader

    public final class CharacterReader extends Object implements ICharacterInput

A general-purpose character input for reading Unicode text from byte streams
 and text strings. It supports UTF-8 by default, but can be configured
 to support UTF-16 and UTF-32 as well.

## Methods

* `CharacterReader(InputStream stream)`<br>
 Not documented yet.
* `CharacterReader(InputStream stream,
               int mode)`<br>
 Not documented yet.
* `CharacterReader(InputStream stream,
               int mode,
               boolean errorThrow)`<br>
 Not documented yet.
* `CharacterReader(InputStream stream,
               int mode,
               boolean errorThrow,
               boolean dontSkipUtf8Bom)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(String str)`<br>
 Not documented yet.
* `CharacterReader(String str,
               boolean skipByteOrderMark)`<br>
 Not documented yet.
* `CharacterReader(String str,
               boolean skipByteOrderMark,
               boolean errorThrow)`<br>
 Not documented yet.
* `int Read(int[] chars,
    int index,
    int length)`<br>
 Not documented yet.
* `int ReadChar()`<br>
 Reads the next character from a Unicode stream or a string.

## Constructors

* `CharacterReader(InputStream stream)`<br>
 Not documented yet.
* `CharacterReader(InputStream stream,
               int mode)`<br>
 Not documented yet.
* `CharacterReader(InputStream stream,
               int mode,
               boolean errorThrow)`<br>
 Not documented yet.
* `CharacterReader(InputStream stream,
               int mode,
               boolean errorThrow,
               boolean dontSkipUtf8Bom)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(String str)`<br>
 Not documented yet.
* `CharacterReader(String str,
               boolean skipByteOrderMark)`<br>
 Not documented yet.
* `CharacterReader(String str,
               boolean skipByteOrderMark,
               boolean errorThrow)`<br>
 Not documented yet.

## Method Details

### CharacterReader
    public CharacterReader(String str)
Not documented yet.
### CharacterReader
    public CharacterReader(String str, boolean skipByteOrderMark)
Not documented yet.
### CharacterReader
    public CharacterReader(String str, boolean skipByteOrderMark, boolean errorThrow)
Not documented yet.
### CharacterReader
    public CharacterReader(InputStream stream)
Not documented yet.
### CharacterReader
    public CharacterReader(InputStream stream, int mode, boolean errorThrow)
Not documented yet.
### CharacterReader
    public CharacterReader(InputStream stream, int mode)
Not documented yet.
### CharacterReader
    public CharacterReader(InputStream stream, int mode, boolean errorThrow, boolean dontSkipUtf8Bom)
Initializes a new instance of the CharacterReader class.

**Parameters:**

* <code>stream</code> - Not documented yet.

* <code>mode</code> - Not documented yet.

* <code>errorThrow</code> - Not documented yet. (3).

* <code>dontSkipUtf8Bom</code> - Not documented yet. (4).

**Throws:**

* <code>NullPointerException</code> - The parameter <code>stream</code> is null.

### Read
    public int Read(int[] chars, int index, int length)
Not documented yet.

**Specified by:**

* <code>Read</code>&nbsp;in interface&nbsp;<code>ICharacterInput</code>

**Parameters:**

* <code>chars</code> - Output buffer.

* <code>index</code> - A zero-based index showing where the desired portion of <code>chars</code> begins.

* <code>length</code> - The number of elements in the desired portion of <code>chars</code>
 (but not more than <code>chars</code> 's length).

**Returns:**

* The number of Unicode code points read, or 0 if the end of the
 source is reached.

### ReadChar
    public int ReadChar()
Reads the next character from a Unicode stream or a string.

**Specified by:**

* <code>ReadChar</code>&nbsp;in interface&nbsp;<code>ICharacterInput</code>

**Returns:**

* The next character, or -1 if the end of the string or stream was
 reached.
