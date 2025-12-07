# 📦 Cập Nhật: Lưu Ảnh vào Database (Base64)

## 🎯 Vấn Đề
Khi deploy lên web hosting/cloud, không thể lưu file ảnh vào thư mục `public/uploads` vì:
- Thư mục có thể bị xóa khi redeploy
- Không có quyền ghi file
- Hệ thống file tạm thời (ephemeral filesystem)

## ✅ Giải Pháp
Lưu ảnh dạng **Base64** trực tiếp vào MongoDB.

## 📝 Thay Đổi

### 1. Model (`model/parkingLog.js`)
**Thêm fields mới:**
```javascript
{
  imageData: String,      // Base64 encoded image
  imageMeta: {
    mimeType: String,     // image/jpeg, image/png
    size: Number,         // File size in bytes
    filename: String      // Original filename
  }
}
```

**Trước:**
```javascript
{
  licensePlate: String,
  cardId: String,
  image: String,  // URL path: "/uploads/123.jpg"
  entryTime: Date
}
```

**Sau:**
```javascript
{
  licensePlate: String,
  cardId: String,
  imageData: String,  // "data:image/jpeg;base64,/9j/4AAQSkZJRg..."
  imageMeta: {
    mimeType: "image/jpeg",
    size: 45678,
    filename: "vehicle.jpg"
  },
  entryTime: Date
}
```

### 2. Python Service (`lp-service/api_server.py`)

**Updated `/api/recognize` endpoint:**
```python
@app.route('/api/recognize', methods=['POST'])
def recognize():
    # Receive uploaded file
    file = request.files.get('file')
    
    # Save to temp location
    temp_path = os.path.join('uploads', filename)
    file.save(temp_path)
    
    # Recognize license plate
    result = lp_service.recognize_plate(temp_path)
    
    # ✅ NEW: Read file as base64
    with open(temp_path, 'rb') as f:
        file_bytes = f.read()
        image_base64 = base64.b64encode(file_bytes).decode('utf-8')
        mime_type = 'image/jpeg'
        file_size = len(file_bytes)
    
    # Clean up temp file
    os.remove(temp_path)
    
    # ✅ NEW: Return imageData in response
    return jsonify({
        'success': True,
        'data': {
            'licensePlate': result['plate'],
            'confidence': result['confidence'],
            'imageData': f'data:{mime_type};base64,{image_base64}',
            'imageMeta': {
                'mimeType': mime_type,
                'size': file_size,
                'filename': filename
            }
        }
    })
```

### 3. Backend Controller (`controller/parkingLogs.js`)

**Multer Storage:**
```javascript
// Trước: Lưu vào disk
const storage = multer.diskStorage({
  destination: 'public/uploads/',
  filename: (req, file, cb) => { ... }
})

// Sau: Lưu vào memory (RAM)
const storage = multer.memoryStorage()
```

**POST /api/parking/logs/recognize:**
```javascript
// ✅ UPDATED: Nhận imageData từ Python service
const recognitionResult = await LicensePlateClient.recognizeFromFile(tempPath)

// Clean up temp file
fs.unlinkSync(tempPath)

// ✅ Return imageData from Python service
response.json({
  success: true,
  data: {
    licensePlate: recognitionResult.licensePlate,
    confidence: recognitionResult.confidence,
    imageData: recognitionResult.imageData,      // From Python
    imageMeta: recognitionResult.imageMeta        // From Python
  }
})
```

**POST /api/parking/logs:**
```javascript
// Accept multipart upload
parkingLogsRouter.post('/', upload.single('image'), async (req, res) => {
  let imageData = req.body.imageData || null
  let imageMeta = null

  // Convert uploaded file to base64
  if (req.file) {
    imageData = `data:${req.file.mimetype};base64,${req.file.buffer.toString('base64')}`
    imageMeta = {
      mimeType: req.file.mimetype,
      size: req.file.size,
      filename: req.file.originalname
    }
  }

  const log = new ParkingLog({
    licensePlate,
    cardId,
    imageData,
    imageMeta
  })
  
  await log.save()
})
```

### 4. Frontend Component (`EntryLane.jsx`)

**State:**
```javascript
const [formData, setFormData] = useState({
  licensePlate: '',
  cardId: '',
  imageData: null,  // Base64 data URL
  imageFile: null   // File object for upload
})
```

**Upload Handler:**
```javascript
const handleImageUpload = async (e) => {
  const file = e.target.files[0]
  const result = await parkingLogService.recognizeFromImage(file)
  
  setFormData({
    ...formData,
    licensePlate: result.data.licensePlate,
    imageData: result.data.imageData,  // "data:image/jpeg;base64,..."
    imageFile: file
  })
}
```

**Submit:**
```javascript
const handleSubmit = async (e) => {
  const submitData = new FormData()
  submitData.append('licensePlate', formData.licensePlate)
  submitData.append('cardId', formData.cardId)
  
  if (formData.imageFile) {
    submitData.append('image', formData.imageFile)  // Send file, backend converts to base64
  }
  
  await parkingLogService.createLog(submitData)
}
```

**Display Image:**
```javascript
{/* Preview trong form */}
{formData.imageData && (
  <img src={formData.imageData} alt="Preview" />
)}

{/* ✅ UPDATED: Display imageData trong danh sách */}
{selectedEntry.imageData && (
  <img src={selectedEntry.imageData} alt="Vehicle" />
)}
```

### 5. Frontend Service (`parkingLogService.js`)

```javascript
createLog: async (logData) => {
  // Auto-detect FormData
  const headers = logData instanceof FormData 
    ? { 'Content-Type': 'multipart/form-data' }
    : { 'Content-Type': 'application/json' }

  const response = await axios.post(`${API_URL}/parking/logs`, logData, { headers })
  return response.data
}
```

## 🔄 Luồng Dữ Liệu

### Entry Flow (UPDATED):
```
1. User uploads image
   ↓
2. Frontend: recognizeFromImage(file)
   ↓
3. Backend: /api/parking/logs/recognize
   - Save temp file from req.file.buffer
   ↓
4. Python Service: /api/recognize
   - Recognize license plate
   - ✅ Read file as base64
   - ✅ Return: { licensePlate, imageData, imageMeta }
   ↓
5. Backend: 
   - Delete temp file
   - ✅ Return Python's imageData to frontend
   ↓
6. Frontend: Auto-fill form
   - licensePlate: "59A1-2345"
   - imageData: "data:image/jpeg;base64,..."  (from Python)
   - imageFile: File object
   ↓
7. User submits form
   ↓
8. Frontend: createLog(FormData)
   - FormData.append('image', file)
   ↓
9. Backend: /api/parking/logs
   - Convert file.buffer → base64
   - Save to MongoDB: { imageData, imageMeta }
   ↓
10. Frontend: Display
    - ✅ <img src={entry.imageData} />
```

## 💾 Database Storage

**Before (File Path):**
```json
{
  "_id": "...",
  "licensePlate": "59A1-2345",
  "cardId": "CARD001",
  "image": "/uploads/1733664000-123456.jpg",  // ❌ Broken on deployment
  "entryTime": "2025-12-08T10:30:00Z"
}
```

**After (Base64):**
```json
{
  "_id": "...",
  "licensePlate": "59A1-2345",
  "cardId": "CARD001",
  "imageData": "data:image/jpeg;base64,/9j/4AAQSkZJRg...",  // ✅ Works everywhere
  "imageMeta": {
    "mimeType": "image/jpeg",
    "size": 45678,
    "filename": "vehicle.jpg"
  },
  "entryTime": "2025-12-08T10:30:00Z"
}
```

## 📊 Kích Thước

**Giới hạn MongoDB:** 16MB/document
**Khuyến nghị ảnh:** < 5MB

**Tính toán:**
- Image size: 500KB
- Base64 encoded: ~667KB (tăng 33%)
- Metadata: < 1KB
- **Total:** < 700KB ✅

## ⚡ Performance

**Pros:**
- ✅ Không cần file storage
- ✅ Backup cùng database
- ✅ Deploy dễ dàng (Vercel, Railway, Render)
- ✅ Không lo file bị mất

**Cons:**
- ❌ Database size lớn hơn
- ❌ Chậm hơn khi query nhiều documents
- ❌ Bandwidth cao hơn khi fetch data

**Giải pháp:**
```javascript
// Không fetch imageData khi list
parkingLogsRouter.get('/', async (req, res) => {
  const logs = await ParkingLog.find({}, { imageData: 0 })  // Exclude imageData
})

// Chỉ fetch imageData khi xem chi tiết
parkingLogsRouter.get('/:id', async (req, res) => {
  const log = await ParkingLog.findById(req.params.id)  // Include imageData
})
```

## 🚀 Deployment

**Vercel/Netlify:**
- ✅ Không cần thư mục `public/uploads`
- ✅ Không cần cấu hình file storage
- ✅ Chỉ cần MongoDB connection string

**Railway/Render:**
- ✅ Works out of the box
- ✅ Không lo ephemeral filesystem

**Environment Variables:**
```env
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/parking
LP_SERVICE_URL=http://localhost:5001  # Or deployed Python service URL
```

## 🧪 Testing

```bash
# Test recognition
curl -X POST http://localhost:3001/api/parking/logs/recognize \
  -F "image=@test.jpg"

# Response
{
  "success": true,
  "data": {
    "licensePlate": "59A1-2345",
    "imageData": "data:image/jpeg;base64,/9j/...",
    "imageMeta": {
      "mimeType": "image/jpeg",
      "size": 45678,
      "filename": "test.jpg"
    }
  }
}

# Create entry
curl -X POST http://localhost:3001/api/parking/logs \
  -F "licensePlate=59A1-2345" \
  -F "cardId=CARD001" \
  -F "image=@test.jpg"

# Check MongoDB
mongo parking
db.parkinglogs.findOne()
# Should show imageData field with base64 string
```

## 📝 Migration (Existing Data)

Nếu đã có data với `image` field (file paths):

```javascript
// Migration script
const ParkingLog = require('./model/parkingLog')
const fs = require('fs')

async function migrateImages() {
  const logs = await ParkingLog.find({ image: { $exists: true, $ne: null } })
  
  for (const log of logs) {
    const imagePath = `public${log.image}`
    
    if (fs.existsSync(imagePath)) {
      const imageBuffer = fs.readFileSync(imagePath)
      const base64 = imageBuffer.toString('base64')
      const mimeType = 'image/jpeg'  // or detect from file
      
      log.imageData = `data:${mimeType};base64,${base64}`
      log.imageMeta = {
        mimeType,
        size: imageBuffer.length,
        filename: path.basename(imagePath)
      }
      
      await log.save()
      console.log(`Migrated: ${log.licensePlate}`)
    }
  }
}

migrateImages()
```

## ✅ Checklist

- [x] Model updated with `imageData` and `imageMeta` fields
- [x] ✅ **Python service returns base64 imageData**
- [x] ✅ **Backend receives imageData from Python**
- [x] Backend multer changed to `memoryStorage()`
- [x] `/recognize` endpoint returns base64 from Python
- [x] `/logs` POST accepts multipart upload
- [x] Frontend state stores both `imageData` and `imageFile`
- [x] ✅ **Frontend displays entry.imageData instead of entry.image**
- [x] Service handles FormData upload
- [x] Temp files cleaned up after Python recognition
- [x] Documentation updated

## 🎉 Kết Quả

Giờ đây hệ thống:
- ✅ Hoạt động trên mọi platform (Vercel, Railway, Render, etc.)
- ✅ Không cần thư mục uploads
- ✅ Ảnh lưu trực tiếp trong MongoDB
- ✅ Preview ảnh trong form
- ✅ Hiển thị ảnh trong danh sách
- ✅ Sẵn sàng deploy production!

---

**Last Updated:** December 8, 2025
