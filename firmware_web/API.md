# Hợp đồng API giữa web và ESP32 (bản v3)

Mọi phản hồi JSON đều có header `Cache-Control: no-store` và charset UTF-8. Mọi POST dùng `application/x-www-form-urlencoded`. Khi lỗi, server trả `{"error":"<thông báo tiếng Việt>"}` kèm mã HTTP 4xx/5xx.

## GET /api/live  (web gọi mỗi 250 ms)
```json
{"id":123,"bpm":72,"spo2":97,"quality":88,"pi":0.85,"state":"ready","ppg":[-12,30,...]}
```
- `bpm`, `spo2`: số nguyên, hoặc `null` khi chưa có.
- `quality`: điểm chất lượng 0–100. `pi`: chỉ số tưới máu, đơn vị %.
- `state`: một trong `waiting | collecting | adjust | ready | lost | fault`.
  - `waiting`: chờ đặt ngón tay.
  - `collecting`: đang thu mẫu.
  - `adjust`: tín hiệu chưa ổn, giữ yên tay.
  - `ready`: đang đo, số đo tin cậy.
  - `lost`: mất mẫu, đang thu lại.
  - `fault`: lỗi cảm biến.
- `ppg`: tối đa 126 điểm, 25 điểm/giây, tức khoảng 5 giây gần nhất (điểm cuối là mới nhất). Giá trị đã lọc, quanh 0. Dương nghĩa là máu dồn vào. Web tự co giãn biên độ.
- `id`: tăng mỗi khi bpm/spo2 hiển thị thay đổi.

## GET /api/history
Danh sách tối đa 100 lần đo, **mới nhất đứng đầu**:
```json
[{"time":1789000000,"bpm":72,"spo2":97,"name":"Nguyen Van A","age":21,"mode":"session"}]
```
- `time`: Unix giây (UTC).
- `name`: chuỗi UTF-8 tối đa 24 byte. Có thể là `""`.
- `age`: 0 nghĩa là không nhập.
- `mode`: `"manual"` (lưu tay) hoặc `"session"` (đo phiên 30 s).

## POST /api/history  (lưu một lần đo)
Tham số:
- `time` (Unix giây, 10 chữ số, lấy từ đồng hồ máy khách), `name`, `age`.
- **Lưu tay:** gửi `id` (id của /api/live vừa thấy). Server lấy bpm/spo2 hiện tại. Nếu `id` đã đổi, trả 409.
- **Lưu phiên 30 s:** gửi `mode=session`, `bpm`, `spo2` (giá trị trung bình do web tính). Server kiểm tra 30 ≤ bpm ≤ 220 và 70 ≤ spo2 ≤ 100.

Phản hồi: `201 {"saved":true}`.

## POST /api/history/delete  (xóa 1 dòng)
Tham số `time`: xóa bản ghi có đúng thời điểm đó. Trả `200 {"deleted":true}`, hoặc `404` nếu không tìm thấy.

## POST /api/history/clear  (xóa toàn bộ)
Trả `200 {"cleared":true}`.

## GET /api/device  (web gọi mỗi 5 s)
```json
{"mode":"ap","ssid":"YSINH-ESP32","ip":"192.168.4.1","clients":1,"rssi":null,
 "uptime":1234,"rate":99,"ledIr":60,"ledRed":60,"saved":12,"capacity":100,"heap":180000}
```
- `rate`: số mẫu/giây đo thực tế.
- `rssi`: `null` khi ở chế độ phát Wi-Fi (AP).

## GET /history.csv
Các cột: `Thoi_gian_Viet_Nam_UTC+07,Ho_ten,Tuoi,BPM,SpO2_percent,Che_do`. Tên chứa dấu phẩy hoặc ngoặc kép thì được đặt trong ngoặc kép theo chuẩn CSV. File có BOM UTF-8 để Excel đọc đúng tiếng Việt.

## GET /utc.jpg
Banner trường, 1024×196 (JPEG). Phần logo tròn nằm ở khoảng 0–200 px bên trái, phần còn lại là chữ tên trường.
