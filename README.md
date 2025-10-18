# 🌹 Hệ thống Thiệp Chúc 20/10 Cá nhân hóa

## 📋 Mô tả
Hệ thống thiệp chúc 20/10 may rủi thông qua QR code. Mỗi QR code ứng với 1 anh trai sẽ tặng quà, chị nào quét trúng QR nào sẽ nhận quà từ anh trai đó. Không cần biết trước ai sẽ quét - tạo sự bất ngờ và thú vị!

## 🚀 Cách sử dụng

### 📊 Google Sheet hiện tại
**URL**: https://docs.google.com/spreadsheets/d/1ANWpSvxrQ0VJu47Y2ElrhNJCC0CfHLBJwZ5DZq56aqI/edit
**Sheet ID**: `1ANWpSvxrQ0VJu47Y2ElrhNJCC0CfHLBJwZ5DZq56aqI`

### Bước 1: Tạo Google Sheet
1. Tạo một Google Sheet mới
2. Tạo các cột sau trong Sheet1:
   - `id` - ID duy nhất cho từng QR code (ví dụ: "qr01", "qr02", "qr03")
   - `name` - Tên anh trai tặng quà (ví dụ: "Anh Duy", "Anh Minh")
   - `message` - Lời chúc từ anh trai đó
   - `zalo` - Số Zalo của anh trai để liên hệ nhận quà

**Ví dụ Google Sheet:**
```
id      | name        | message                                      | zalo
qr01    | Anh Duy     | Chúc chị 20/10 vui vẻ! Nhắn anh nhận quà nhé | 0886186813
qr02    | Anh Minh    | Chúc chị luôn xinh đẹp và thành công!        | 0912345678
qr03    | Anh Hoàng   | Chúc chị ngày 20/10 thật hạnh phúc!          | 0987654321
default | Anh trai EK | Chúc mừng 20/10!                             | 0886186813
```

### Bước 2: Công khai Google Sheet
1. Vào Google Sheet → Share → Change to anyone with the link
2. Sao chép ID của Sheet từ URL (phần giữa `/spreadsheets/d/` và `/edit`)

### Bước 3: Cấu hình code ✅
1. ✅ Google Sheet đã được cấu hình: `1ANWpSvxrQ0VJu47Y2ElrhNJCC0CfHLBJwZ5DZq56aqI`
2. ✅ File `test.html` đã được cập nhật với Sheet ID
3. Upload file lên web hosting (GitHub Pages, Netlify, Vercel, etc.)

### Bước 4: Tạo QR code may rủi
Tạo QR code cho các URL sau:
- **QR 01**: `https://yourdomain.com/test.html?id=qr01` → Quà từ Anh Duy
- **QR 02**: `https://yourdomain.com/test.html?id=qr02` → Quà từ Anh Minh
- **QR 03**: `https://yourdomain.com/test.html?id=qr03` → Quà từ Anh Hoàng

## 🔗 Các URL mẫu
- QR code 01: `https://yourdomain.com/test.html?id=qr01` (Anh Duy)
- QR code 02: `https://yourdomain.com/test.html?id=qr02` (Anh Minh)  
- QR code 03: `https://yourdomain.com/test.html?id=qr03` (Anh Hoàng)
- Mặc định: `https://yourdomain.com/test.html` (Fallback)

## 🛠️ Tùy chỉnh
- **Màu sắc**: Chỉnh sửa CSS trong thẻ `<style>`
- **Lời chúc**: Cập nhật trong Google Sheet
- **Zalo**: Thay đổi số Zalo trong Sheet
- **Hình nền**: Thêm background-image vào CSS

## 📱 Tạo QR Code
Sử dụng các công cụ tạo QR miễn phí:
- QR Code Generator
- QRCode Monkey  
- Google Charts API

## � Cách chơi
1. **Tạo nhiều QR codes**: Mỗi QR ứng với 1 anh trai tặng quà
2. **Phát QR ngẫu nhiên**: Chị em không biết QR nào của anh nào
3. **Quét để khám phá**: Chị nào quét trúng sẽ thấy thông tin anh trai tặng quà
4. **Liên hệ nhận quà**: Nhấn nút Zalo để nhắn anh trai nhận quà

## �🎯 Lưu ý
- Google Sheet phải được set công khai (public)
- ID trong Sheet phải trùng với parameter `?id=` trong URL
- Nếu không tìm thấy ID, hệ thống sẽ hiển thị nội dung "default"
- Hỗ trợ fallback khi Google Sheet không khả dụng
- Không hiển thị tên người nhận vì không biết ai sẽ quét

## 📞 Liên hệ
Zalo: 0886186813
