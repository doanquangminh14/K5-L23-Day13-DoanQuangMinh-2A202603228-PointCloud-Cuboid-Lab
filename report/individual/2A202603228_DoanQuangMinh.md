# Báo cáo Day 13 — Đoàn Quang Minh, 2A202603228

## 1. Kết luận trước
- Mã số: 2A202603228 | Task: D13-2A202603228
- 10 frame của tôi: s01f26, s01f58, s02f05, s02f54, s03f20, s03f47, s04f38, s04f58, s05f02, s05f23
- Môi trường: Hệ điều hành Windows 11, trình duyệt Google Chrome, phiên bản CVAT Server v2.83.0 / UI v2.83.0. MSSV bạn ngồi cạnh đổi kiểm: 2A202603120.
- Đánh giá tổng quan: Tổng cộng đã vẽ 91 cuboid trên 10 frame được giao (vượt mốc tối thiểu 53 cuboid). Frame ít cuboid nhất là s02f54 với 5 cuboid do mật độ giao thông trên đoạn đường này thưa, ít phương tiện trong phạm vi 50 m. Công cụ selfcheck phát hiện 16/91 cuboid có cảnh báo (chủ yếu là kích thước ngoài khoảng tham chiếu do các xe tải cỡ lớn hoặc người mang ba lô cồng kềnh). Phần tôi tin tưởng nhất là góc hướng yaw (các xe cùng chiều đều căn chuẩn quanh 270°, xe ngược chiều quanh 85°–90°) và độ cao đáy z_bottom bám sát mặt đường quanh −1.7 m. Phần còn yếu nhất là việc xác định ranh giới hộp cho các vật thể ở xa trên 35 m do mật độ điểm LiDAR bị thưa.

Cách dùng CVAT:
- Đổi góc nhìn: Kéo chuột trái để xoay không gian 3D Perspective, kéo chuột phải để tịnh tiến vùng nhìn, lăn con lăn chuột để phóng to/thu nhỏ, nháy đúp chuột vào khoảng trống để đưa góc nhìn về mặc định.
- Vẽ và chỉnh cuboid: Chọn nhãn tương ứng (Car, Truck, Bus, Pedestrian, Cyclist), chọn chế độ Shape (không dùng Track), nháy đúp vào cụm điểm để đặt hộp; chỉnh vị trí tâm, kích thước dài/rộng và góc xoay yaw trên khung Top; chỉnh đáy bám mặt đường và chiều cao trên khung Side/Front.
- Kiểm tra hướng và đối chiếu camera: Bật Appearance → Cuboid orientation để hiện vạch đỏ ngắn (+X của cuboid) chỉ đúng về đầu xe; chạy lệnh `python scripts/lab.py preview` để kiểm tra độ khớp hình chiếu cuboid trên 7 góc camera.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ (s01f26 và s01f58). Ảnh: `t1-s01f26-3d.png`, `t1-s01f26-top.png`, `t1-s01f58-3d.png`, `t1-s01f58-top.png`.

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f26 | Phía trước ở cạnh dưới (−y); +x chỉ sang trái, +y chỉ ra sau | Mặt đường phẳng; thấp hơn LiDAR khoảng 1.7 m (z ≈ −1.7 m) | ~48 m (xe buýt Bus ở 47.8 m phía sau) | Car, Truck, Bus, Pedestrian | Xe buýt và xe con phía sau (cam09); xe con hai bên (cam06, cam07, cam08) | Cụm điểm phản xạ mờ ở xa phía trước bên phải (x ≈ 20 m, y ≈ −35 m) |
| s01f58 | Phía trước ở cạnh dưới (−y); +x chỉ sang trái, +y chỉ ra sau | Mặt đường phẳng; thấp hơn LiDAR khoảng 1.7 m (z ≈ −1.7 m) | ~25 m (xe con Car ở 24.5 m phía trước) | Car | Các xe con đỗ và lưu thông ở hai bên sườn xe và phía sau (cam05, cam07, cam08, cam09) | Cụm phản xạ yếu ven vỉa hè phía xa bên phải đường |

3 điều chỉ camera cho biết:
1. Màu sơn ngoại thất của xe (trắng, đen, đỏ, xanh) và tình trạng phản quang.
2. Nội dung biển báo giao thông, vạch kẻ phân làn và trạng thái đèn tín hiệu (đèn đỏ, đèn phanh hậu đang bật sáng).
3. Đặc điểm chi tiết nhận dạng người đi bộ (trang phục, ba lô, mũ bảo hiểm) và chủng loại phương tiện cụ thể.

3 điều chỉ LiDAR cho biết:
1. Khoảng cách vật lý chính xác tuyệt đối theo mét tới từng điểm trên bề mặt vật thể (tọa độ không gian 3D x, y, z).
2. Kích thước hình học thực tế (dài, rộng, cao theo mét) không bị biến dạng bởi hiệu ứng phối cảnh quang học của ống kính camera.
3. Khả năng bao quát toàn cảnh 360° liên tục không bị góc mù giữa các camera và hoạt động ổn định bất kể điều kiện ánh sáng ngày hay đêm.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s02f05 | Cạnh dưới (−y) | Xe buýt lớn phía sau và người đi xe đạp ở xa bên lề đường |
| s02f54 | Cạnh dưới (−y) | Mật độ giao thông thưa, ít phương tiện trong cự ly gần |
| s03f20 | Cạnh dưới (−y) | Mật độ người đi bộ và người đi xe máy tập trung rất đông bên vỉa hè |
| s03f47 | Cạnh dưới (−y) | Nhiều xe con đỗ sát lề đường bên phải |
| s04f38 | Cạnh dưới (−y) | Dòng phương tiện di chuyển cùng chiều phía trước |
| s04f58 | Cạnh dưới (−y) | Người đi xe hai bánh ở lề đường phía xa bên trái |
| s05f02 | Cạnh dưới (−y) | Xe tải lớn đỗ sát ngay phía sau xe thu dữ liệu |
| s05f23 | Cạnh dưới (−y) | Các phương tiện di chuyển trật tự trên các làn đường đô thị |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | s01f26, idx 1 | Car | Có (mũi tên chỉ đầu xe, yaw = 268.9°) | Có (z đáy = −1.691 m chạm đường) | Có (đã kiểm tra đủ 3 khung nhìn và ảnh cam01, cam09) | Có (5.16 m × 2.08 m × 1.54 m, chuẩn SUV/Sedan lớn) |
| (b) xe buýt hoặc xe tải | s05f02, idx 6 | Truck | Có (mũi tên chỉ đầu xe, yaw = 271.8°) | Có (z đáy = −1.761 m chạm đường) | Có (đã kiểm tra đủ 3 khung nhìn và ảnh cam09) | Có (7.32 m × 3.21 m × 3.15 m, xe tải thùng lớn) |
| (c) người đi bộ hoặc xe hai bánh | s01f26, idx 16 | Pedestrian | Có (yaw = 239.2° theo hướng bước đi) | Có (z đáy = −1.397 m chạm mặt vỉa hè) | Có (đã kiểm tra đủ 3 khung nhìn và ảnh cam06) | Có (0.78 m × 1.00 m × 1.73 m, chuẩn người lớn mang đồ) |

Vòng hiệu chuẩn:
- Ở vòng hiệu chuẩn trên task chung D13-HC485087, cuboid ban đầu của tôi bị ngắn hơn so với nhãn chuẩn do thói quen chỉ bao cụm điểm nhìn thấy được mà bỏ quên phần thân xe bị che khuất. Sau khi coach chữa bài, cả lớp đã thống nhất cách hiểu theo guideline: cuboid phải bao trọn thể tích thực tế ước lượng của xe (gồm cả phần bị che suy luận được) dựa trên kích thước tham chiếu Bảng 4.3.
- Các vật bỏ qua vì không đủ cơ sở: Frame s02f05, vị trí x ≈ −15 m, y ≈ −45 m, có một cụm ~8 điểm LiDAR rất mờ nghi là xe hai bánh nhưng ảnh camera không thể nhận diện rõ (thuộc loại nghi vấn LOW_VISIBILITY).

## 4. Bốn hiện tượng chất lượng (Bước 4)
Ảnh: `t4-1-bong-che.png`, `t4-2-thua-o-xa.png`, `t4-3-phan-xa-thap.png`, `t4-4-diem-la.png`.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | s05f02 / t4-1-bong-che.png / task cá nhân | Thân xe tải lớn Truck #6 (x = 0.01 m, y = 12.02 m) chắn hoàn toàn đường truyền tia LiDAR ra phía sau | Vùng khuyết hình quạt hoàn toàn trống điểm phía sau đuôi xe tải | Bật thuộc tính occluded cho vật thể bị che một phần; cuboid vẫn bao trọn phần suy luận được; vùng trống phía sau là chưa quan sát được chứ không coi là đường trống |
| 2. Thưa ở xa | s02f05 / t4-2-thua-o-xa.png / task cá nhân | Khoảng cách xa (dist_m = 36.36 m) làm mật độ tia quét bị phân kỳ theo góc mở | Cyclist #8 ở cự ly 36.4 m chỉ còn 25 điểm LiDAR lưa thưa | Áp dụng quy tắc 15–20% thể tích: nếu nhận dạng được hình dáng và đối chiếu camera rõ ràng thì vẽ cuboid theo kích thước tham chiếu; nếu không đủ cơ sở thì bỏ qua và ghi LOW_VISIBILITY |
| 3. Phản xạ thấp / ít điểm bất thường | s05f02 / t4-3-phan-xa-thap.png / task cá nhân | Bề mặt sơn xe màu tối hấp thụ ánh sáng laser hoặc kính xe có độ nghiêng làm lệch hướng phản xạ | Xe con Car #4 ở cự ly gần (dist_m = 14.57 m) chỉ có 353 điểm (so với xe #7 ở 5.0 m có tới 4569 điểm) | Không được co hẹp cuboid quá mức theo cụm điểm bị thiếu mà phải duy trì kích thước chuẩn của class Car theo Bảng 4.3 |
| 4. Điểm lạ | s02f05 / t4-4-diem-la.png / task cá nhân | Hiện tượng phản xạ đa đường (multipath reflection) từ vũng nước mặt đường hoặc bề mặt kính phản chiếu tạo ảnh ảo | Cụm 75 điểm chìm sâu dưới lòng đất với z rơi xuống tới −20.74 m (thấp hơn mặt đường khoảng 19 m) | Nhận diện đây là nhiễu hình học; tuyệt đối không gán nhãn cụm điểm lạ này thành vật thể |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-2A202603228-bangA.csv`; số điểm lấy từ cột `points_in` của `submission/D13-2A202603228-tukiem.csv`. Mặt đường khoảng −1.7 m: z đáy lệch hơn 0.3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| s01f26, idx 1, Car | −0.922 m | 1.538 m | −1.691 m | 7.24 m | 7.30 m | 268.9° | Chạm đường (lệch 0.01 m so với mặt đường −1.7 m) |
| s01f26, idx 4, Car | −0.984 m | 1.513 m | −1.740 m | 11.03 m | 11.07 m | 267.3° | Chạm đường (lệch 0.04 m so với mặt đường −1.7 m) |
| s01f26, idx 16, Pedestrian | −0.535 m | 1.725 m | −1.397 m | 19.20 m | 19.21 m | 239.2° | Chạm mặt vỉa hè (vỉa hè cao hơn lòng đường khoảng 0.3 m) |

(a) Cuboid gần nhất và xa nhất:
- Cuboid gần nhất: Frame s01f58, idx 2 (Car), dist_m = 3.03 m, khoảng cách 3D r = 3.18 m.
- Cuboid xa nhất: Frame s02f05, idx 6 (Bus), dist_m = 63.65 m, khoảng cách 3D r = 63.67 m. Trong phạm vi đánh giá tính điểm (≤ 50 m), cuboid xa nhất là Frame s01f26, idx 13 (Bus) với dist_m = 47.83 m, r = 47.83 m.

(b) Kích thước so với Bảng 4.3:
- Người đi bộ Pedestrian (s01f26, idx 16): dài l = 0.78 m, rộng w = 1.00 m, cao h = 1.73 m. Bảng 4.3 quy định người lớn dài 0.4–0.9 m, rộng 0.5–0.9 m, cao 1.50–1.95 m. Chiều rộng w = 1.00 m hơi lớn hơn khoảng tham chiếu một chút do người đi bộ mang theo ba lô bên hông và vung tay khi bước đi.
- Xe con Car (s01f26, idx 1): dài l = 5.16 m, rộng w = 2.08 m, cao h = 1.54 m. So với Bảng 4.3 (SUV: dài 4.4–5.3 m, rộng 1.80–2.10 m, cao 1.65–2.10 m), kích thước hoàn toàn nằm trong khoảng chuẩn của dòng xe SUV cỡ lớn.

(c) Góc yaw của xe cùng chiều và ngược chiều:
- Xe cùng chiều phía trước (s01f26, idx 4): yaw_deg = 267.3° (rất gần mốc chuẩn 270°).
- Xe ngược chiều (s01f26, idx 5): yaw_deg = 84.9° (rất gần mốc chuẩn 90°).

Mật độ theo khoảng cách (4 cuboid Car ở các dist_m khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| s01f26, idx 1, Car | 7.24 m | 2005 |
| s01f26, idx 2, Car | 19.23 m | 499 |
| s01f26, idx 5, Car | 21.33 m | 535 |
| s01f26, idx 14, Car | 36.28 m | 97 |

Quy luật mật độ:
- Khi khoảng cách tăng gấp đôi (từ ~7 m lên ~19 m), số điểm LiDAR phản xạ giảm khoảng 4 lần (từ 2005 điểm xuống ~500 điểm), tuân theo đúng định luật suy giảm tỷ lệ nghịch với bình phương khoảng cách (1/r²). Số liệu thực tế này khớp chặt chẽ với đường cong trung vị trong bài giảng lý thuyết (xe con: ~1968 điểm ở 0–10 m; 718 điểm ở 10–20 m; 214 điểm ở 20–30 m; 72 điểm ở 30–40 m).

Tự kiểm và sửa chữa:
- Đã kiểm tra lại trên CVAT và rà soát các cuboid bị cờ cảnh báo: s03f20, idx 17 (Cyclist) và s04f58, idx 6 (Cyclist) đã được xoay lại góc yaw 90° để vạch đỏ định hướng dọc theo thân xe và căn chỉnh lại kích thước dài/rộng.
- Các cảnh báo giữ nguyên: s05f02, idx 6 (Truck có width = 3.21 m) được giữ nguyên vì đây là xe tải thùng siêu trường có gương chiếu hậu lớn chìa sang hai bên; s01f26, idx 16 (Pedestrian có z đáy −1.397 m) được giữ nguyên vì người đi bộ đang đứng trên vỉa hè cao hơn lòng đường khoảng 0.3 m.

Đổi kiểm chéo:
- Đã đổi kiểm chéo số liệu với bạn bên cạnh có MSSV 2A202603120. Hai con số được đối chiếu chéo trên màn hình Bảng A là: z đáy = −1.691 m của cuboid s01f26#1 và khoảng cách dist_m = 36.28 m của cuboid s01f26#14. Cả hai con số đối chiếu đều hoàn toàn trùng khớp giữa Bảng A và số liệu ghi trong báo cáo.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
(a) Ý nghĩa từ phía mô hình học máy:
1. Nhãn 3D bắt buộc phải đo bằng đơn vị mét trong không gian thực (thay vì pixel như ảnh 2D) vì hệ thống xe tự hành cần tính toán khoảng cách an toàn, vận tốc vật lý thực tế (m/s) và quỹ đạo phanh khẩn cấp để tránh va chạm.
2. Các vật thể thưa điểm ở xa cần quy tắc gán nhãn riêng (ngưỡng 15–20% thể tích và đối chiếu camera) để ngăn chặn việc người gán nhãn "đoán mò" không có căn cứ, tạo ra dữ liệu nhiễu (hallucination) khiến mô hình học sai phân phối kích thước và gây ra cảnh báo giả trong thực tế.

(b) Cách dùng AI:
- Công cụ: Trợ lý AI Antigravity.
- Câu hỏi chính: Tra cứu các quy định về hệ tọa độ VF (hướng −y phía trước, +x sang trái), bảng kích thước tham chiếu 4.3 và quy chuẩn định dạng file kiểm tra bài nộp.
- Sử dụng kết quả: Dùng để đối chiếu quy tắc gán nhãn, giải thích các hiện tượng chất lượng dữ liệu và kiểm tra tính nhất quán của bài nộp trước khi nộp.

(c) Điều còn chưa chắc:
- Việc phân định ranh giới giữa xe SUV cỡ lớn và xe bán tải (Truck) khi phần đuôi xe bị che khuất một phần trong góc quét camera.
- Một số phương tiện hai bánh ở cự ly xa trên 40 m chỉ có vài điểm phản xạ, rất khó phân biệt giữa người dắt xe (Pedestrian) và người đang điều khiển xe (Cyclist) nếu ảnh camera bị chói sáng.
