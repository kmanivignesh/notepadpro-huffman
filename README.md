# NotepadPro — Java Swing Text Editor with Huffman Compressor

A feature-rich Notepad desktop application built with Java Swing, featuring text-to-speech, Huffman file compression, and a full suite of text editing tools.

## Features

- **File Operations** — New, Open, Save, Save As
- **Undo / Redo** — Stack-based undo and redo support
- **Find & Replace** — Search and replace text within the document
- **Delete** — Remove a specified number of characters from the end of text
- **Light / Dark Mode** — Toggle between light and dark themes
- **Font Customization** — Change font color and style (Plain, Bold, Italic, Bold Italic)
- **Text-to-Speech** — Reads the current text aloud using FreeTTS
- **Huffman Compression** — Compress any file using Huffman encoding (outputs a `.huffman` file)

## Project Structure

```
GUI/
├── NotepadApplication.java   # Main application entry point and GUI
├── HuffmanCompressor.java    # Huffman encoding logic and bit-level I/O
├── lib/                      # FreeTTS speech library JARs
│   ├── freetts.jar
│   ├── freetts-jsapi10.jar
│   ├── jsapi.jar
│   └── ...                   # Other FreeTTS voice/lexicon JARs
└── waste/                    # Early prototypes (not part of the main app)
```

## Prerequisites

- Java JDK 8 or higher
- FreeTTS library (included in `lib/`)

## How to Compile and Run

### From the command line

```bash
# Compile (include all JARs in the classpath)
javac -cp ".;lib/*" NotepadApplication.java HuffmanCompressor.java

# Run
java -cp ".;lib/*" NotepadApplication
```

> On macOS/Linux, replace `;` with `:` in the classpath separator.

### From VS Code

Make sure the `lib/` folder JARs are referenced in your `java.project.referencedLibraries` setting in `.vscode/settings.json`:

```json
{
  "java.project.referencedLibraries": [
    "lib/**/*.jar"
  ]
}
```

Then run `NotepadApplication.java` directly.

## Text-to-Speech Setup

The app uses [FreeTTS](https://freetts.sourceforge.net/) for speech synthesis. The required JARs are bundled in the `lib/` folder. No additional installation is needed.

## Huffman Compression

The **Compressor → Compress** menu option lets you pick any file and compresses it into a `.huffman` binary file using Huffman encoding. The compression table is written into the output file header so the format is self-contained.

> Note: A decompressor is not yet implemented.

## License

This project is open source and available under the [MIT License](LICENSE).
