# ysinhweb_v2: firmware đo nhịp tim / SpO₂ bản cải tiến

File gốc `ysinhweb\ysinhweb.ino` vẫn giữ nguyên. Bản này chỉ thay phần đo. Giao diện web, OLED, lịch sử lưu và Wi-Fi (`YSINH-ESP32` / `Ysinh2026` / http://192.168.4.1) giữ như cũ.

## Những gì đã thay đổi so với bản cũ

| | Bản cũ | Bản v2 |
|---|---|---|
| Đọc cảm biến | Qua bộ đệm 4 mẫu của thư viện. Chậm một chút là xóa cả khung đo ("MAT MAU"). | Đọc thẳng FIFO 32 mẫu của MAX30102. Chậm tới 300 ms vẫn không mất mẫu. |
| Tốc độ mẫu | 25 mẫu/s | 100 mẫu/s |
| Lọc | Không lọc. Thuật toán tính trên tín hiệu thô. | Lọc thông dải 0.5–4 Hz (Butterworth bậc 2) cho cả kênh RED và IR |
| Nhịp tim | Thuật toán Maxim, cửa sổ 4 s | Dò đỉnh từng nhịp với ngưỡng thích nghi. Loại đỉnh phụ, nhịp sót và cử động. BPM = trung vị 8 khoảng RR. |
| SpO₂ | Thuật toán Maxim | R = (AC/DC đỏ) / (AC/DC hồng ngoại) của từng nhịp, lấy trung vị 8 nhịp. Công thức hiệu chuẩn của Maxim: SpO₂ = −45.06R² + 30.354R + 94.845 |
| Dòng LED | Cố định 12 mA | Tự chỉnh 1.6–51 mA để mức DC nằm trong khoảng 50k–210k |
| Chống nhảy số | Trung vị 3 lần | Chỉ đổi số khi lệch ≥ 2, hoặc lệch 1 liên tiếp 3 lần |
| Chất lượng tín hiệu | Không có | Điểm 0–100, tính từ độ đều nhịp, chỉ số tưới máu (PI) và độ ổn định của R. Dưới 30 thì không hiện số. Từ 55 trở lên mới coi là "Đang đo". |
| Web API | `/api/live` | Thêm trường `quality` và `pi` (giao diện cũ bỏ qua 2 trường này, vẫn chạy bình thường) |

Thuật toán đã được mô phỏng trên máy tính bằng tín hiệu PPG giả, có nhiễu, có trôi nền do thở và có một đoạn cử động.
- Nhịp tim đặt 72 và 100: đo ra 70–73 và 98–103.
- SpO₂ đặt khoảng 97% và khoảng 90%: đo ra 97 và 89–90.
- LED tự chỉnh đúng với ngón tay dày (DC thấp) và ngón tay mỏng (bị bão hòa).

**Chưa thử trên phần cứng thật.**

## Cách nạp
1. Mở `ysinhweb_v2.ino` bằng Arduino IDE. Chọn board **DOIT ESP32 DEVKIT V1**.
2. Thư viện cần có: Adafruit SSD1306, Adafruit GFX, SparkFun MAX3010x. Cả ba đã có sẵn trên máy.
3. Nạp code. Mở Serial Monitor ở **115200** baud.

## Cách thử và gửi lại kết quả
1. Đặt ngón tay nhẹ lên cảm biến, che ánh sáng, ngồi yên 30 giây.
2. Serial in ra một dòng cho mỗi nhịp:
   ```
   Nhip | RR= 830 ms -> BPM= 72 SpO2= 97 | R=0.602 PI=0.85% Q= 98 | DC IR=121000 RED= 95000
   ```
   và dòng `AGC: ...` mỗi khi LED tự chỉnh.
3. Copy khoảng 30–40 dòng Serial gửi lại để chỉnh ngưỡng cho khớp với cảm biến thật.
4. Muốn xem dạng sóng: đổi `#define SERIAL_PLOT 0` thành `1`, nạp lại, rồi mở **Tools → Serial Plotter**.

## Bản sửa 2026-12-16 (LED nhấp nháy, sóng chạy loạn, không ra số)
- **LED tự chỉnh nhẹ hơn.** Chỉ chỉnh nhanh trong 3 giây đầu, sau đó khóa lại. Sau khi khóa, LED chỉ đổi khi bị bão hòa hoặc DC tụt dưới 25k, tối đa 1 lần mỗi 3 giây, mỗi lần không quá ×2 hoặc ÷2.
- **Chống dội khi đặt và nhấc ngón:** ngón phải nằm yên 0.3 s mới bắt đầu đo, và tín hiệu phải mất liên tục 0.2 s mới coi là đã nhấc ngón. Không còn vòng lặp đặt/nhấc liên tục làm LED về 12 mA rồi chỉnh lại.
- Serial in thêm **1 dòng `[1s]` mỗi giây**: số mẫu/giây, có ngón hay không, IR/RED thô, DC, mức LED, BPM, SpO₂, Q và trạng thái.
- `#define AGC_ENABLE 0` để tắt hẳn LED tự chỉnh. Khi đó LED cố định 12 mA như bản cũ.

## Bản sửa 2 (biểu đồ chạy quá nhanh, không ra số)
- Một số module MAX30102 (bản clone) không áp dụng đúng chế độ trung bình 4 mẫu, nên thực tế cho ra khoảng 400 mẫu/s thay vì 100. Khi đó biểu đồ chạy nhanh gấp 4 lần, và code tính khoảng cách giữa hai nhịp dài gấp 4, ra nhịp tim dưới 30 BPM nên bị loại hết.
- Lúc khởi động, code đếm số mẫu thật trong 1 giây và hiện lên OLED (`Cam bien: ... mau/s`). Sau đó tự gộp N mẫu thành 1 để luôn xử lý ở 100 Hz. Khi đang chạy, nếu tốc độ lệch quá 25% trong 3 giây liên tiếp thì tự cập nhật lại.
- OLED hiện thêm `Q..`, là điểm chất lượng tín hiệu. Từ 55 trở lên mới coi là "Đang đo".

## Bản sửa 3 (OLED báo 2970 mẫu/s)
- Nguyên nhân: module clone luôn báo cờ tràn FIFO (OVF ≠ 0). Code cũ coi đó là "FIFO đầy 32 mẫu" nên đọc lại dữ liệu cũ 32 mẫu mỗi vòng lặp. Kết quả là con số 2970 mẫu/s giả, và tín hiệu bị lặp nên không đo được.
- Đã sửa: chỉ coi là tràn khi FIFO thật sự gần đầy (từ 30 mẫu trở lên). Không bao giờ đọc "32 mẫu" khi hai con trỏ đọc/ghi bằng nhau.
- Đổi cấu hình cảm biến về 100 mẫu/s, không trung bình trong chip. Đây là tốc độ mà bản code cũ đã chạy được trên module này.
- Serial in giá trị 3 thanh ghi cấu hình để kiểm tra (mong đợi `0x10/0x03/0x27`).

## Bản web v3
- Giao diện mới, bố cục 16:9 cho laptop. Mã nguồn ở `..\web\dashboard.html` (đã nhúng vào .ino). Muốn xem thử không cần mạch: mở file đó bằng trình duyệt, trang tự chạy chế độ DEMO.
- Sửa tên nhóm hoặc thêm giảng viên hướng dẫn: tìm khối `TEAM` ở đầu `dashboard.html`, điền `gvhd: '...'`, rồi nhờ nhúng lại vào .ino.
- API mới mô tả trong `..\web\API.md`: lưu tên/tuổi, đo phiên 30 s, xóa từng dòng hoặc xóa hết, `/api/device`, CSV có tiếng Việt.
- Lịch sử lưu dưới khóa mới `readings3`. Lịch sử của bản cũ sẽ không còn hiện.
- OLED: đã bỏ màn hình hiện tốc độ mẫu lúc khởi động và bỏ chỉ số Q.

## Các thông số có thể chỉnh (đầu file)
- `FINGER_ON` / `FINGER_OFF`: ngưỡng nhận ngón tay.
- `DC_LOW` / `DC_HIGH` / `LED_START`: dải hoạt động của LED tự chỉnh.
- `HIGHPASS_HZ` / `LOWPASS_HZ`: dải lọc.
- `SHOW_QUALITY` / `READY_QUALITY`: ngưỡng chất lượng để hiện số và để báo "Đang đo".

## Lưu ý
SpO₂ dùng đường cong hiệu chuẩn chung của Maxim. Muốn chính xác tuyệt đối thì cần so với máy SpO₂ y tế rồi hiệu chỉnh lại. Số đo chỉ dùng cho đồ án, không dùng để chẩn đoán.
