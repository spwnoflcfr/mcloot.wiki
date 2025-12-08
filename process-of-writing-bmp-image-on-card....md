Here's how to **directly write a BMP image** onto an NTAG215 (not just a URL):

## **Important Reality Check First:**
- **NTAG215 capacity:** 504 bytes total, ~448 bytes usable
- **BMP header size:** 54 bytes (minimum)
- **Available for pixels:** ~394 bytes
- **Max image:** ~12×12 pixels in 24-bit color, or 50×50 pixels in black/white

## **Method 1: Write Raw BMP Data (Advanced)**

### **Step 1: Create Minimal BMP**
```bash
# Create 10×10 pixel black/white BMP (154 bytes total)
convert -size 10x10 xc:white -fill black -draw "point 5,5" -type Bilevel BMP3:tiny.bmp

# Or create via Python:
python3 -c "
from PIL import Image
img = Image.new('1', (12, 12), 1)  # 1-bit, 12x12 white
img.putpixel((6, 6), 0)  # One black pixel
img.save('tiny.bmp', format='BMP')
"
```

### **Step 2: Convert BMP to Hex**
```bash
# Linux/Mac:
xxd -p tiny.bmp | tr -d '\n' > tiny.hex

# Windows (PowerShell):
format-hex tiny.bmp -Encoding Hex | Out-File tiny.hex

# Check size: each byte = 2 hex chars
# 154 byte file → 308 hex characters
```

### **Step 3: Write to NTAG215**

**Using MIFARE Classic Tool (Android only):**
1. Install from F-Droid or GitHub
2. Open app → **Tag Info**
3. Tap your NTAG215
4. Go to **Editor** tab
5. Select page 04 (first user-memory page)
6. Paste hex data
7. **Format:** `03 12 D1 01 0A 54 01` + your hex (NDEF wrapper needed)

**Manual NDEF Wrapper Structure:**
```
[00-02] NDEF Header: 03 12 D1
[03] Type Length: 01 (1 byte for type)
[04] Payload Length: 0A (10 bytes in this example)
[05] Type: 54 ('T' for text, or custom type)
[06-xx] Your BMP data
[xx+1] FE terminator
```

### **Step 4: Create Custom Reader App**
Since standard NFC apps won't recognize raw BMP data, you need:

**Android Example (NFC Tools Custom Format):**
1. In NFC Tools, create **Custom Record**
2. Type: `image/bmp` (MIME type)
3. Content: Your hex BMP data
4. Write to tag

## **Method 2: ASCII Art (Easiest)**

### **Step 1: Create ASCII Image**
```python
# Convert any image to ASCII (fits in 400 bytes)
python3 -c "
from PIL import Image
ASCII_CHARS = '@%#*+=-:. '
img = Image.open('input.jpg').convert('L').resize((20, 10))
pixels = img.getdata()
ascii_art = ''.join(ASCII_CHARS[pixel//32] for pixel in pixels)
print(ascii_art)  # ~200 characters
" > ascii.txt
```

### **Step 2: Write as Text Record**
```
NFC Tools → Write → Add Record → Text
Paste your ASCII art
Write to tag
```

**Result:** When scanned, phone displays the ASCII image as text.

## **Method 3: Base64 BMP (Recommended)**

### **Step 1: Create Tiny BMP**
```bash
# 8x8 pixel BMP (118 bytes)
convert -size 8x8 gradient:black-white BMP3:small.bmp
```

### **Step 2: Convert to Base64**
```bash
# Linux/Mac:
base64 -w0 small.bmp > small.b64

# Windows PowerShell:
[Convert]::ToBase64String([IO.File]::ReadAllBytes("small.bmp")) | Out-File small.b64
```

### **Step 3: Write as Text Record**
1. NFC Tools → **Write** → **Add Record**
2. Select **Text**
3. Paste Base64 string (it'll look like: `Qk02AAAAAAAAAD4AAAAoAAA...`)
4. Write to tag

### **Step 4: Decode with Custom App**
To display it, create a simple app that:
1. Reads NFC text record
2. Decodes Base64 back to BMP
3. Displays image

## **Complete Working Example:**

### **1. Create 10×10 BMP:**
```python
from PIL import Image
img = Image.new('1', (10, 10), 1)  # White background
for i in range(10): img.putpixel((i, i), 0)  # Diagonal line
img.save('diagonal.bmp')
# File size: 154 bytes ✓
```

### **2. Write using NFC Tools Pro:**
1. Open NFC Tools Pro
2. **Write** → **Add a record**
3. Choose **Custom Record**
4. Type: `application/bmp`
5. Content: Open `diagonal.bmp` in hex editor, copy all bytes as hex
6. Write to NTAG215

### **3. Alternative: Smart Poster with Embedded Image**
Some NFC apps support Smart Poster records with icons:
```
Record 1: URL (optional)
Record 2: Title
Record 3: Icon (tiny BMP)
```
But support is inconsistent across devices.

## **The Hard Truth:**
Most phones **won't display** raw BMP data from NFC automatically. You'll need:

**Either:**
1. **Custom Android app** to read and display
2. **Tasker automation** to decode and show
3. **Accept ASCII art** (universally readable)

**Or:**
1. Store **URL** (works everywhere)
2. Use **QR code** instead (stores more data)

**Do you have programming experience to create a custom reader app, or would you prefer a no-coding solution?** The approach depends heavily on your technical comfort level.