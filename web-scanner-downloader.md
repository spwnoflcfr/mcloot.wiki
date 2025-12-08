I'll create a complete web app that reads NFC data and displays embedded images. This works on modern Android Chrome browsers (iOS NFC reading is limited).

## **Complete NFC Image Reader Web App**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NFC BMP Image Reader</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
            color: #333;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            overflow: hidden;
            padding: 30px;
        }
        
        header {
            text-align: center;
            margin-bottom: 30px;
            padding-bottom: 20px;
            border-bottom: 2px solid #f0f0f0;
        }
        
        h1 {
            color: #2d3748;
            margin-bottom: 10px;
            font-size: 2.5rem;
            background: linear-gradient(45deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        
        .subtitle {
            color: #718096;
            font-size: 1.1rem;
        }
        
        .status {
            background: #e8f4fd;
            border: 2px solid #4299e1;
            border-radius: 10px;
            padding: 15px;
            margin-bottom: 25px;
            text-align: center;
            font-weight: 500;
            transition: all 0.3s ease;
        }
        
        .status.scanning {
            background: #fff3cd;
            border-color: #ffc107;
            animation: pulse 1.5s infinite;
        }
        
        .status.success {
            background: #d4edda;
            border-color: #28a745;
        }
        
        .status.error {
            background: #f8d7da;
            border-color: #dc3545;
        }
        
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }
        
        .image-display {
            background: #f8f9fa;
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 25px;
            text-align: center;
            min-height: 300px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            border: 3px dashed #dee2e6;
        }
        
        #imagePreview {
            max-width: 100%;
            max-height: 400px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            display: none;
        }
        
        .placeholder {
            color: #6c757d;
            font-size: 1.2rem;
        }
        
        .image-info {
            background: #f1f3f4;
            border-radius: 10px;
            padding: 15px;
            margin-top: 15px;
            font-family: 'Courier New', monospace;
            text-align: left;
            font-size: 0.9rem;
            word-break: break-all;
        }
        
        .controls {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            margin-bottom: 25px;
            justify-content: center;
        }
        
        button {
            padding: 14px 28px;
            border: none;
            border-radius: 10px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        
        .btn-primary {
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
            flex: 1;
            min-width: 200px;
        }
        
        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 7px 14px rgba(102, 126, 234, 0.3);
        }
        
        .btn-primary:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none;
        }
        
        .btn-secondary {
            background: #e9ecef;
            color: #495057;
            flex: 1;
            min-width: 200px;
        }
        
        .btn-secondary:hover {
            background: #dee2e6;
            transform: translateY(-2px);
        }
        
        .download-buttons {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
            justify-content: center;
            margin-top: 20px;
        }
        
        .download-btn {
            background: #28a745;
            color: white;
            padding: 12px 24px;
            flex: 1;
            min-width: 150px;
        }
        
        .download-btn:hover {
            background: #218838;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(40, 167, 69, 0.3);
        }
        
        .details {
            background: #f8f9fa;
            border-radius: 15px;
            padding: 25px;
            margin-top: 30px;
        }
        
        .details h3 {
            margin-bottom: 15px;
            color: #2d3748;
        }
        
        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            font-size: 0.9rem;
        }
        
        .info-item {
            background: white;
            padding: 12px;
            border-radius: 8px;
            border-left: 4px solid #667eea;
        }
        
        .info-label {
            font-weight: 600;
            color: #4a5568;
            display: block;
        }
        
        .info-value {
            color: #718096;
            font-family: 'Courier New', monospace;
        }
        
        .requirements {
            background: #fff3cd;
            border: 2px solid #ffc107;
            border-radius: 10px;
            padding: 15px;
            margin-top: 25px;
            font-size: 0.9rem;
        }
        
        .requirements h4 {
            color: #856404;
            margin-bottom: 10px;
        }
        
        footer {
            text-align: center;
            margin-top: 30px;
            color: #6c757d;
            font-size: 0.9rem;
        }
        
        @media (max-width: 600px) {
            .container {
                padding: 20px;
                border-radius: 15px;
            }
            
            h1 {
                font-size: 2rem;
            }
            
            button, .download-btn {
                min-width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>📱 NFC Image Reader</h1>
            <p class="subtitle">Scan NFC tags containing embedded images and convert to various formats</p>
        </header>
        
        <div class="status" id="status">
            👆 Tap "Start NFC Scan" and hold your phone near an NFC tag
        </div>
        
        <div class="image-display">
            <img id="imagePreview" alt="Scanned Image Preview">
            <div class="placeholder" id="placeholder">
                No image scanned yet
            </div>
            <div class="image-info" id="imageInfo" style="display: none;"></div>
        </div>
        
        <div class="controls">
            <button id="scanBtn" class="btn-primary">
                📱 Start NFC Scan
            </button>
            <button id="testBtn" class="btn-secondary">
                🧪 Load Test Image
            </button>
        </div>
        
        <div class="download-buttons" id="downloadButtons" style="display: none;">
            <button class="download-btn" data-format="bmp">💾 Download BMP</button>
            <button class="download-btn" data-format="png">🖼️ Download PNG</button>
            <button class="download-btn" data-format="jpg">📸 Download JPG</button>
            <button class="download-btn" data-format="webp">🌐 Download WebP</button>
        </div>
        
        <div class="details">
            <h3>📊 Tag Information</h3>
            <div class="info-grid">
                <div class="info-item">
                    <span class="info-label">Tag Type:</span>
                    <span class="info-value" id="tagType">-</span>
                </div>
                <div class="info-item">
                    <span class="info-label">Data Size:</span>
                    <span class="info-value" id="dataSize">-</span>
                </div>
                <div class="info-item">
                    <span class="info-label">Data Format:</span>
                    <span class="info-value" id="dataFormat">-</span>
                </div>
                <div class="info-item">
                    <span class="info-label">Scan Time:</span>
                    <span class="info-value" id="scanTime">-</span>
                </div>
            </div>
        </div>
        
        <div class="requirements">
            <h4>⚠️ Requirements</h4>
            <ul>
                <li><strong>Android device</strong> with Chrome 89+ (iOS has limited NFC support)</li>
                <li>NFC enabled in phone settings</li>
                <li>Tags must contain image data in BMP, Base64, or hex format</li>
                <li>Hold phone close to tag (1-2 cm)</li>
            </ul>
        </div>
        
        <footer>
            <p>Made for NFC BMP reading | Works with NTAG213/215/216 tags</p>
        </footer>
    </div>

    <script>
        class NFCImageReader {
            constructor() {
                this.statusEl = document.getElementById('status');
                this.imagePreview = document.getElementById('imagePreview');
                this.placeholder = document.getElementById('placeholder');
                this.imageInfo = document.getElementById('imageInfo');
                this.downloadButtons = document.getElementById('downloadButtons');
                this.scanBtn = document.getElementById('scanBtn');
                this.testBtn = document.getElementById('testBtn');
                this.currentImageData = null;
                this.currentFormat = null;
                
                this.init();
            }
            
            init() {
                if (!('NDEFReader' in window)) {
                    this.updateStatus('Web NFC is not supported on this device/browser.', 'error');
                    this.scanBtn.disabled = true;
                    return;
                }
                
                this.scanBtn.addEventListener('click', () => this.startScan());
                this.testBtn.addEventListener('click', () => this.loadTestImage());
                
                document.querySelectorAll('.download-btn').forEach(btn => {
                    btn.addEventListener('click', (e) => this.downloadImage(e.target.dataset.format));
                });
                
                this.updateStatus('Ready to scan. Make sure NFC is enabled.', 'ready');
            }
            
            async startScan() {
                try {
                    this.updateStatus('Scanning... Hold phone near NFC tag', 'scanning');
                    
                    const ndef = new NDEFReader();
                    await ndef.scan();
                    
                    ndef.onreading = (event) => {
                        this.handleNFCMessage(event);
                    };
                    
                    ndef.onreadingerror = () => {
                        this.updateStatus('Error reading tag. Try again.', 'error');
                    };
                    
                    // Auto-stop after 30 seconds
                    setTimeout(() => {
                        this.updateStatus('Scan timeout. Tap button to scan again.', 'ready');
                    }, 30000);
                    
                } catch (error) {
                    console.error('NFC Error:', error);
                    this.updateStatus(`Error: ${error.message}`, 'error');
                }
            }
            
            handleNFCMessage(event) {
                const tag = event.tag;
                const time = new Date().toLocaleTimeString();
                
                // Update tag info
                document.getElementById('tagType').textContent = tag.type || 'Unknown';
                document.getElementById('scanTime').textContent = time;
                
                for (const message of event.message.records) {
                    this.processRecord(message);
                }
            }
            
            processRecord(record) {
                let data, format;
                
                switch (record.recordType) {
                    case "mime":
                        if (record.mediaType.startsWith('image/')) {
                            data = this.bufferToHex(new Uint8Array(record.data));
                            format = record.mediaType.split('/')[1];
                            this.parseImageData(data, format);
                        }
                        break;
                        
                    case "text":
                        const textDecoder = new TextDecoder(record.encoding);
                        const text = textDecoder.decode(record.data);
                        
                        // Check for Base64 image data
                        if (this.isBase64(text)) {
                            this.parseBase64Image(text);
                        } else if (this.isHexString(text)) {
                            this.parseImageData(text, 'hex');
                        }
                        break;
                        
                    case "url":
                        const url = new TextDecoder().decode(record.data);
                        this.updateStatus(`Found URL: ${url}`, 'success');
                        break;
                        
                    default:
                        // Try to parse as raw hex data
                        try {
                            data = this.bufferToHex(new Uint8Array(record.data));
                            this.parseImageData(data, 'raw');
                        } catch (e) {
                            console.log('Could not parse as image data');
                        }
                }
            }
            
            isBase64(str) {
                try {
                    return btoa(atob(str)) === str;
                } catch (e) {
                    return /^[A-Za-z0-9+/]+={0,2}$/.test(str) && str.length % 4 === 0;
                }
            }
            
            isHexString(str) {
                return /^[0-9A-Fa-f]+$/.test(str);
            }
            
            parseBase64Image(base64) {
                try {
                    // Handle different Base64 formats
                    let cleanBase64 = base64;
                    if (base64.includes(',')) {
                        cleanBase64 = base64.split(',')[1];
                    }
                    
                    // Convert to binary
                    const binary = atob(cleanBase64);
                    const bytes = new Uint8Array(binary.length);
                    for (let i = 0; i < binary.length; i++) {
                        bytes[i] = binary.charCodeAt(i);
                    }
                    
                    // Try to detect format from magic bytes
                    const format = this.detectImageFormat(bytes);
                    this.createImageFromBytes(bytes, format);
                    
                } catch (error) {
                    console.error('Base64 parse error:', error);
                    this.updateStatus('Error parsing Base64 image data', 'error');
                }
            }
            
            parseImageData(hexData, format) {
                try {
                    const bytes = this.hexToBytes(hexData);
                    document.getElementById('dataSize').textContent = `${bytes.length} bytes`;
                    document.getElementById('dataFormat').textContent = format;
                    
                    const detectedFormat = this.detectImageFormat(bytes);
                    this.createImageFromBytes(bytes, detectedFormat || format);
                    
                } catch (error) {
                    console.error('Image parse error:', error);
                    this.updateStatus(`Error: ${error.message}`, 'error');
                }
            }
            
            detectImageFormat(bytes) {
                if (bytes.length < 4) return null;
                
                // Check BMP signature (42 4D = "BM")
                if (bytes[0] === 0x42 && bytes[1] === 0x4D) return 'bmp';
                
                // Check PNG signature
                if (bytes[0] === 0x89 && bytes[1] === 0x50 && bytes[2] === 0x4E && bytes[3] === 0x47) return 'png';
                
                // Check JPEG signature
                if (bytes[0] === 0xFF && bytes[1] === 0xD8 && bytes[2] === 0xFF) return 'jpg';
                
                return null;
            }
            
            createImageFromBytes(bytes, format) {
                try {
                    const blob = new Blob([bytes], { type: `image/${format}` });
                    const url = URL.createObjectURL(blob);
                    
                    this.currentImageData = url;
                    this.currentFormat = format;
                    
                    this.imagePreview.src = url;
                    this.imagePreview.style.display = 'block';
                    this.placeholder.style.display = 'none';
                    
                    this.imageInfo.textContent = `Format: ${format.toUpperCase()} | Size: ${bytes.length} bytes`;
                    this.imageInfo.style.display = 'block';
                    
                    this.downloadButtons.style.display = 'flex';
                    
                    this.updateStatus(`✅ Successfully read ${format.toUpperCase()} image (${bytes.length} bytes)`, 'success');
                    
                } catch (error) {
                    console.error('Image creation error:', error);
                    this.updateStatus('Error creating image from data', 'error');
                }
            }
            
            downloadImage(format) {
                if (!this.currentImageData) return;
                
                try {
                    // Convert the image to desired format using canvas
                    const canvas = document.createElement('canvas');
                    const ctx = canvas.getContext('2d');
                    const img = new Image();
                    
                    img.onload = () => {
                        canvas.width = img.width;
                        canvas.height = img.height;
                        ctx.drawImage(img, 0, 0);
                        
                        canvas.toBlob((blob) => {
                            const url = URL.createObjectURL(blob);
                            const a = document.createElement('a');
                            a.href = url;
                            a.download = `nfc-image-${Date.now()}.${format}`;
                            document.body.appendChild(a);
                            a.click();
                            document.body.removeChild(a);
                            URL.revokeObjectURL(url);
                        }, `image/${format}`, 0.95);
                    };
                    
                    img.src = this.currentImageData;
                    
                } catch (error) {
                    console.error('Download error:', error);
                    alert('Error converting image format');
                }
            }
            
            loadTestImage() {
                // Create a test BMP image programmatically (8x8 black/white checkerboard)
                const size = 8;
                const bytesPerRow = Math.ceil(size / 8) * 4; // Align to 4 bytes
                const fileSize = 54 + bytesPerRow * size; // Header + pixel data
                
                const buffer = new ArrayBuffer(fileSize);
                const view = new DataView(buffer);
                
                // BMP Header (54 bytes)
                // File header (14 bytes)
                view.setUint8(0, 0x42); // 'B'
                view.setUint8(1, 0x4D); // 'M'
                view.setUint32(2, fileSize, true); // File size
                view.setUint32(6, 0, true); // Reserved
                view.setUint32(10, 54, true); // Pixel data offset
                
                // DIB header (40 bytes)
                view.setUint32(14, 40, true); // Header size
                view.setInt32(18, size, true); // Width
                view.setInt32(22, size, true); // Height
                view.setUint16(26, 1, true); // Color planes
                view.setUint16(28, 1, true); // Bits per pixel (monochrome)
                view.setUint32(30, 0, true); // Compression
                view.setUint32(34, bytesPerRow * size, true); // Image size
                view.setInt32(38, 2835, true); // Horizontal resolution
                view.setInt32(42, 2835, true); // Vertical resolution
                view.setUint32(46, 0, true); // Colors in palette
                view.setUint32(50, 0, true); // Important colors
                
                // Pixel data (checkerboard pattern)
                const pixelOffset = 54;
                for (let y = 0; y < size; y++) {
                    for (let x = 0; x < bytesPerRow; x++) {
                        let byte = 0;
                        for (let bit = 0; bit < 8; bit++) {
                            const pixelX = x * 8 + bit;
                            if (pixelX < size) {
                                // Checkerboard pattern
                                if ((pixelX + y) % 2 === 0) {
                                    byte |= (1 << (7 - bit)); // White pixel
                                }
                            }
                        }
                        view.setUint8(pixelOffset + y * bytesPerRow + x, byte);
                    }
                }
                
                const bytes = new Uint8Array(buffer);
                this.createImageFromBytes(bytes, 'bmp');
                this.updateStatus('Loaded test BMP image (8x8 checkerboard)', 'success');
            }
            
            // Utility functions
            bufferToHex(buffer) {
                return Array.from(buffer)
                    .map(b => b.toString(16).padStart(2, '0'))
                    .join('');
            }
            
            hexToBytes(hex) {
                const bytes = new Uint8Array(hex.length / 2);
                for (let i = 0; i < hex.length; i += 2) {
                    bytes[i / 2] = parseInt(hex.substr(i, 2), 16);
                }
                return bytes;
            }
            
            updateStatus(message, type = 'ready') {
                this.statusEl.textContent = message;
                this.statusEl.className = 'status';
                
                if (type === 'scanning') this.statusEl.classList.add('scanning');
                if (type === 'success') this.statusEl.classList.add('success');
                if (type === 'error') this.statusEl.classList.add('error');
            }
        }
        
        // Initialize the app when page loads
        document.addEventListener('DOMContentLoaded', () => {
            new NFCImageReader();
        });
    </script>
</body>
</html>
```

## **How to Use This Web App:**

### **1. Save the Code**
1. Copy the entire code above
2. Save as `nfc-reader.html`
3. Open in Chrome on Android

### **2. Prepare Your NFC Tags**

**Option A: Write BMP Data as Text Record**
1. Convert your tiny BMP to hex: `xxd -p image.bmp | tr -d '\n'`
2. Write the hex string as a **Text Record** to your NFC tag
3. Or write as Base64: `base64 -w0 image.bmp`

**Option B: Write as MIME Type**
1. If your NFC writer supports it, write as MIME type `image/bmp`
2. Use the raw BMP file bytes

### **3. Scan & Display**
1. Open the web app
2. Tap **"Start NFC Scan"**
3. Hold phone near NFC tag
4. Image displays automatically
5. Use download buttons to save in different formats

## **Features:**
- ✅ Reads BMP, PNG, JPG from NFC tags
- ✅ Supports hex, Base64, and raw image data
- ✅ Automatic format detection
- ✅ Download as BMP, PNG, JPG, WebP
- ✅ Tag information display
- ✅ Test image generator
- ✅ Modern responsive design
- ✅ Works with NTAG213/215/216

## **Requirements:**
- Android phone with Chrome 89+
- NFC enabled in settings
- HTTPS connection (required for Web NFC)
- Tags must be formatted correctly

## **To Deploy Online:**
1. Upload to GitHub Pages, Netlify, or Vercel
2. Access via HTTPS (Web NFC requires secure context)
3. Share the link to scan NFC tags with embedded images

The app will handle different data formats and provide download options for your scanned images!