# com.upokecenter.text.CharacterReader

    public final class CharacterReader extends Object implements ICharacterInput

A general-purpose character input for reading text from byte streams and
 text strings. When reading byte streams, this class supports the
 UTF-8 character encoding by default, but can be configured to support
 UTF-16 and UTF-32 as well.

## Methods

* `CharacterReader(InputStream stream)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(InputStream stream,
               int mode)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(InputStream stream,
               int mode,
               boolean errorThrow)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(InputStream stream,
               int mode,
               boolean errorThrow,
               boolean dontSkipUtf8Bom)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(String str)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(String str,
               boolean skipByteOrderMark)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(String str,
               boolean skipByteOrderMark,
               boolean errorThrow)`<br>
 Initializes a new instance of the CharacterReader class.
* `int Read(int[] chars,
    int index,
    int length)`<br>
 Reads a series of characters from a Unicode stream or a string.
* `int ReadChar()`<br>
 Reads the next character from a Unicode stream or a string.

## Constructors

* `CharacterReader(InputStream stream)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(InputStream stream,
               int mode)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(InputStream stream,
               int mode,
               boolean errorThrow)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(InputStream stream,
               int mode,
               boolean errorThrow,
               boolean dontSkipUtf8Bom)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(String str)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(String str,
               boolean skipByteOrderMark)`<br>
 Initializes a new instance of the CharacterReader class.
* `CharacterReader(String str,
               boolean skipByteOrderMark,
               boolean errorThrow)`<br>
 Initializes a new instance of the CharacterReader class.

## Method Details

### CharacterReader
    public CharacterReader(String str)
Initializes a new instance of the CharacterReader class.

**Parameters:**

* <code>str</code> - A string object.

### CharacterReader
    public CharacterReader(String str, boolean skipByteOrderMark)
Initializes a new instance of the CharacterReader class.

**Parameters:**

* <code>str</code> - A string object.

* <code>skipByteOrderMark</code> - A Boolean object.

### CharacterReader
    public CharacterReader(String str, boolean skipByteOrderMark, boolean errorThrow)
Initializes a new instance of the CharacterReader class.

**Parameters:**

* <code>str</code> - A string object.

* <code>skipByteOrderMark</code> - A Boolean object.

* <code>errorThrow</code> - Another Boolean object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

### CharacterReader
    public CharacterReader(InputStream stream)
Initializes a new instance of the CharacterReader class.

**Parameters:**

* <code>stream</code> - A readable data stream.

### CharacterReader
    public CharacterReader(InputStream stream, int mode, boolean errorThrow)
Initializes a new instance of the CharacterReader class.

**Parameters:**

* <code>stream</code> - A readable data stream.

* <code>mode</code> - A 32-bit signed integer.

* <code>errorThrow</code> - A Boolean object.

### CharacterReader
    public CharacterReader(InputStream stream, int mode)
Initializes a new instance of the CharacterReader class.

**Parameters:**

* <code>stream</code> - A readable data stream.

* <code>mode</code> - A 32-bit signed integer.

### CharacterReader
    public CharacterReader(InputStream stream, int mode, boolean errorThrow, boolean dontSkipUtf8Bom)
Initializes a new instance of the CharacterReader class.

**Parameters:**

* <code>stream</code> - Not documented yet.

* <code>mode</code> - Not documented yet.

* <code>errorThrow</code> - If true, will throw an exception if invalid byte sequences
 (in the detected encoding) are found in the byte stream.

* <code>dontSkipUtf8Bom</code> - If the stream is detected as UTF-8 and this parameter
 is <code>true</code>, won't skip the BOM character if it occurs at the
 start of the stream.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>stream</code> is null.

### Read
    public int Read(int[] chars, int index, int length)
Reads a series of characters from a Unicode stream or a string.

**Specified by:**

* <code>Read</code>&nbsp;in interface&nbsp;<code>ICharacterInput</code>

**Parameters:**

* <code>chars</code> - Not documented yet.

* <code>index</code> - A zero-based index showing where the desired portion of <code>chars</code> begins.

* <code>length</code> - The number of elements in the desired portion of <code>chars</code>
 (but not more than <code>chars</code> 's length).

**Returns:**

* A 32-bit signed integer.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>chars</code> is null.

* <code>IllegalArgumentException</code> - Either <code>index</code> or <code>length</code> is less
 than 0 or greater than <code>chars</code> 's length, or <code>chars</code> 's
 length minus <code>index</code> is less than <code>length</code>.

### ReadChar
    public int ReadChar()
Reads the next character from a Unicode stream or a string.

**Specified by:**

* <code>ReadChar</code>&nbsp;in interface&nbsp;<code>ICharacterInput</code>

**Returns:**

* The next character, or -1 if the end of the string or stream was
 reached.
