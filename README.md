# Huffman File Compressor and Decompressor

A web-based application that implements Huffman coding to compress and decompress text files. This tool provides an efficient way to reduce the size of text files while ensuring lossless compression.

## Features

- Text compression using Huffman coding algorithm
- File decompression with original content recovery
- Support for both direct text input and file upload
- Browser-based interface with no server requirements
- Downloads compressed/decompressed files automatically
- Maintains data integrity with lossless compression

## How to Use

1. **Opening the Application**
   - Open `index.html` in a web browser
   - Choose between "Encode" (compress) or "Decode" (decompress) options

2. **Compression (Encoding)**
   - Click the "Encode" button
   - Either:
     - Enter text directly in the text input field, or
     - Upload a text file using the file input
   - Click "Submit" to compress
   - The compressed file will download automatically as `compressed.txt`

3. **Decompression (Decoding)**
   - Click the "Decode" button
   - Either:
     - Paste the compressed text (including Huffman codes), or
     - Upload a compressed file
   - Click "Submit" to decompress
   - The decompressed file will download automatically as `decompressed.txt`

## Technical Details

The application implements the Huffman coding algorithm through several key steps:

### Compression Process
1. Builds a frequency map of characters in the input text
2. Creates a Huffman tree based on character frequencies
3. Generates Huffman codes for each character
4. Encodes the text using the generated codes
5. Includes the Huffman codes in the output for later decompression

### Decompression Process
1. Parses the compressed file to separate encoded text and Huffman codes
2. Reconstructs the Huffman tree from the codes
3. Decodes the binary data back to the original text

## Files Structure

- `index.html` - Main entry point and navigation
- `encode.html` - Compression interface
- `decode.html` - Decompression interface
- `encoder.js` - Compression logic implementation
- `decoder.js` - Decompression logic implementation
- `style.css` - Main stylesheet
- `style2.css` - Additional styling

## Requirements

- A modern web browser with JavaScript enabled
- No additional dependencies or installation required

## Implementation Notes

The project uses pure JavaScript and implements the following classes and functions:

- `Node` class for building the Huffman tree
- `buildFrequencyMap()` for character frequency analysis
- `buildHuffmanTree()` for creating the compression tree
- `buildHuffmanCodes()` for generating character codes
- `encodeText()` and `decodeText()` for text processing

## Browser Compatibility

Works in all modern browsers that support:
- ECMAScript 6 (ES2015)
- File API
- Blob API
- URL.createObjectURL()