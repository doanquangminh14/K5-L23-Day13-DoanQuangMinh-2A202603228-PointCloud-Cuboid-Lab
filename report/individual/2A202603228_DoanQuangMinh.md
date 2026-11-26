# Báo cáo Day 13 — Đoàn Quang Minh, 2A202603228

## 1. Kết luận trước
- Mã số: 2A202603228 | Task: D13-2A202603228
- 10 frame của tôi: s01f26, s01f58, s02f05, s02f54, s03f20, s03f47, s04f38, s04f58, s05f02, s05f23
- Môi trường làm việc: Windows 11, Google Chrome, CVAT v2.83.0. Bạn ngồi cạnh đổi kiểm: 2A202603120.
- Tổng kết bài làm: Tôi đã vẽ được 91 cuboid trên cả 10 frame được giao (vượt mốc tối thiểu 53 cuboid). Frame ít cuboid nhất là s02f54 (5 hộp) vì đường khá thoáng, ít xe cộ trong bán kính 50 m. Khi chạy selfcheck, có 16/91 hộp bị cờ cảnh báo, chủ yếu do xe tải thùng to hoặc người đi bộ mang theo đồ đạc nên kích thước lệch nhẹ so với bảng tham chiếu. Tôi tự tin nhất ở phần căn góc yaw (các xe cùng chiều đều hướng chuẩn quanh 270°, xe ngược chiều quanh 85°–90°) và đáy hộp áp sát mặt đường quanh −1.7 m. Phần thấy khó nhất là căn ranh giới cho các vật thể ở xa ngoài 35 m vì mật độ điểm LiDAR rất thưa.

Thao tác CVAT:
- Đổi góc nhìn: Kéo chuột trái để xoay 3D Perspective, chuột phải để dời vùng nhìn, lăn con lăn để zoom; nháy đúp chuột vào khoảng trống để reset góc nhìn về mặc định.
- Vẽ và chỉnh cuboid: Chọn nhãn tương ứng, chọn chế độ Shape (không dùng Track), nháy đúp vào cụm điểm để đặt hộp. Căn chỉnh vị trí tâm, dài/rộng và xoay góc yaw ở khung Top; chỉnh độ cao đáy bám mặt đường và chiều cao ở khung Side/Front.
- Kiểm tra hướng và camera: Bật Appearance → Cuboid orientation để vạch đỏ ngắn (+X của cuboid) chỉ đúng về đầu xe; chạy script `python scripts/lab.py preview` để soi lại hình chiếu của box trên cả 7 ảnh camera.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ (s01f26 và s01f58). Ảnh: `t1-s01f26-3d.png`, `t1-s01f26-top.png`, `t1-s01f58-3d.png`, `t1-s01f58-top.png`.

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f26 | Phía trước ở cạnh dưới (−y); +x chỉ sang trái, +y chỉ ra sau | Mặt đường phẳng; thấp hơn LiDAR khoảng 1.7 m (z ≈ −1.7 m) | ~48 m (xe buýt Bus ở 47.8 m phía sau) | Car, Truck, Bus, Pedestrian | Xe buýt và xe con phía sau (cam09); xe con hai bên hông xe (cam06, cam07, cam08) | Cụm điểm phản xạ mờ ở xa phía trước bên phải (x ≈ 20 m, y ≈ −35 m) |
| s01f58 | Phía trước ở cạnh dưới (−y); +x chỉ sang trái, +y chỉ ra sau | Mặt đường phẳng; thấp hơn LiDAR khoảng 1.7 m (z ≈ −1.7 m) | ~25 m (xe con Car ở 24.5 m phía trước) | Car | Các xe con đỗ và chạy song song ở hai bên sườn xe và sau xe (cam05, cam07, cam08, cam09) | Cụm phản xạ yếu ven vỉa hè phía xa bên phải |

3 điều chỉ camera thấy:
1. Màu sơn ngoại thất thực tế của xe (trắng, đen, đỏ...).
2. Nội dung biển báo giao thông, vạch kẻ phân làn và trạng thái đèn tín hiệu (đèn đỏ, đèn phanh đuôi xe đang bật sáng).
3. Đặc điểm chi tiết nhận dạng người đi bộ (trang phục, ba lô, mũ bảo hiểm).

3 điều chỉ LiDAR thấy:
1. Khoảng cách vật lý chính xác theo mét tới bề mặt vật thể (tọa độ 3D x, y, z), không bị ảnh hưởng bởi tiêu cự hay góc nhìn camera.
2. Kích thước hình học thực tế (dài, rộng, cao theo mét) không bị méo do hiệu ứng phối cảnh.
3. Tầm nhìn bao quát toàn cảnh 360 độ xung quanh xe, không bị góc mù giữa các camera và hoạt động tốt trong bóng tối.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s02f05 | Cạnh dưới (−y) | Xe buýt lớn phía sau và người đi xe đạp ở xa bên lề đường |
| s02f54 | Cạnh dưới (−y) | Mật độ giao thông thưa, đường vắng xe ở cự ly gần |
| s03f20 | Cạnh dưới (−y) | Người đi bộ và xe máy tập trung rất đông bên vỉa hè |
| s03f47 | Cạnh dưới (−y) | Nhiều xe con dừng đỗ nối đuôi sát lề đường bên phải |
| s04f38 | Cạnh dưới (−y) | Dòng phương tiện chạy cùng chiều thành hàng phía trước |
| s04f58 | Cạnh dưới (−y) | Người đi xe hai bánh ở lề đường phía xa bên trái |
| s05f02 | Cạnh dưới (−y) | Xe tải lớn đỗ sát ngay phía sau xe thu dữ liệu |
| s05f23 | Cạnh dưới (−y) | Dòng xe di chuyển trật tự trên các làn đường đô thị |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | s01f26, idx 1 | Car | Đúng (mũi tên chỉ đầu xe, yaw = 268.9°) | Đúng (z đáy = −1.691 m chạm đường) | Đã kiểm tra đủ 3 khung và đối chiếu cam01, cam09 | Phù hợp (5.16 m × 2.08 m × 1.54 m, cỡ SUV/Sedan lớn) |
| (b) xe buýt hoặc xe tải | s05f02, idx 6 | Truck | Đúng (mũi tên chỉ đầu xe, yaw = 271.8°) | Đúng (z đáy = −1.761 m chạm đường) | Đã kiểm tra đủ 3 khung và đối chiếu cam09 | Phù hợp (7.32 m × 3.21 m × 3.15 m, xe tải thùng lớn) |
| (c) người đi bộ hoặc xe hai bánh | s01f26, idx 16 | Pedestrian | Đúng (yaw = 239.2° theo hướng bước đi) | Đúng (z đáy = −1.397 m trên vỉa hè) | Đã kiểm tra đủ 3 khung và đối chiếu cam06 | Phù hợp (0.78 m × 1.00 m × 1.73 m, người lớn mang đồ) |

Vòng hiệu chuẩn:
- Khi làm vòng hiệu chuẩn trên task chung D13-HC485087, cuboid ban đầu của tôi bị ngắn hơn bình thường do tôi chỉ vẽ ôm theo phần điểm LiDAR nhìn thấy mà chưa tính đến phần đuôi xe bị khuất tia. Sau khi coach sửa bài chung, tôi đã nắm rõ quy tắc: cuboid phải bao trọn toàn bộ thể tích ước lượng của xe (gồm cả phần bị che suy luận được) dựa trên kích thước chuẩn trong Bảng 4.3.
- Vật bỏ qua vì không đủ cơ sở: Ở frame s02f05, vị trí x ≈ −15 m, y ≈ −45 m, có một cụm khoảng 8 điểm LiDAR mờ nhạt nghi là xe hai bánh nhưng ảnh camera bị tối không thể nhìn ra hình dạng; theo guideline tôi quyết định bỏ qua, không đoán mò (thuộc ca LOW_VISIBILITY).

## 4. Bốn hiện tượng chất lượng (Bước 4)
Ảnh: `t4-1-bong-che.png`, `t4-2-thua-o-xa.png`, `t4-3-phan-xa-thap.png`, `t4-4-diem-la.png`.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | s05f02 / t4-1-bong-che.png / task cá nhân | Thân xe tải thùng lớn Truck #6 (x = 0.01 m, y = 12.02 m) cản toàn bộ chùm tia LiDAR chiếu ra phía sau | Xuất hiện khoảng trống hình quạt hoàn toàn không có điểm phản xạ phía sau đuôi xe tải | Bật thuộc tính occluded cho vật bị che một phần; cuboid vẫn bao trọn phần suy luận được; hiểu vùng trống là chưa quan sát được chứ không coi là đường trống |
| 2. Thưa ở xa | s02f05 / t4-2-thua-o-xa.png / task cá nhân | Vật ở cự ly xa (dist_m = 36.36 m) nên góc mở của chùm tia LiDAR bị phân kỳ, mật độ tia quét trúng rất ít | Người đi xe đạp Cyclist #8 ở cự ly 36.4 m chỉ còn 25 điểm LiDAR rải rác | Áp dụng quy tắc 15–20% thể tích: nếu nhận dạng được hình dáng và đối chiếu camera rõ ràng thì vẽ cuboid theo kích thước tham chiếu; nếu không đủ cơ sở thì bỏ qua và ghi LOW_VISIBILITY |
| 3. Phản xạ thấp / ít điểm bất thường | s05f02 / t4-3-phan-xa-thap.png / task cá nhân | Bề mặt sơn xe màu tối hấp thụ ánh sáng laser hoặc kính xe có độ nghiêng làm lệch hướng phản xạ | Xe con Car #4 ở cự ly gần (dist_m = 14.57 m) chỉ có 353 điểm (so với xe #7 ở 5.0 m có tới 4569 điểm) | Không được co hẹp cuboid quá mức theo cụm điểm bị thiếu mà phải duy trì kích thước chuẩn của class Car theo Bảng 4.3 |
| 4. Điểm lạ | s02f05 / t4-4-diem-la.png / task cá nhân | Phản xạ đa đường (multipath reflection) từ vũng nước mặt đường hoặc bề mặt kính phản chiếu tạo ảnh ảo | Cụm 75 điểm chìm sâu dưới lòng đất với z rơi xuống tới −20.74 m (thấp hơn mặt đường khoảng 19 m) | Nhận diện đây là nhiễu hình học; tuyệt đối không gán nhãn cụm điểm lạ này thành vật thể |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-2A202603228-bangA.csv`; số điểm lấy từ cột `points_in` của `submission/D13-2A202603228-tukiem.csv`. Mặt đường khoảng −1.7 m: z đáy lệch hơn 0.3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| s01f26, idx 1, Car | −0.922 m | 1.538 m | −1.691 m | 7.24 m | 7.30 m | 268.9° | Chạm đường (lệch 0.01 m so với mặt đường −1.7 m) |
| s01f26, idx 4, Car | −0.984 m | 1.513 m | −1.740 m | 11.03 m | 11.07 m | 267.3° | Chạm đường (lệch 0.04 m so với mặt đường −1.7 m) |
| s01f26, idx 16, Pedestrian | −0.535 m | 1.725 m | −1.397 m | 19.20 m | 19.21 m | 239.2° | Chạm vỉa hè (vỉa hè cao hơn lòng đường khoảng 0.3 m) |

(a) Cuboid gần nhất và xa nhất:
- Cuboid gần nhất: Frame s01f58, idx 2 (Car), dist_m = 3.03 m, khoảng cách 3D r = 3.18 m.
- Cuboid xa nhất: Frame s02f05, idx 6 (Bus), dist_m = 63.65 m, khoảng cách 3D r = 63.67 m. Nếu xét trong phạm vi tính điểm (≤ 50 m) thì cuboid xa nhất là Frame s01f26, idx 13 (Bus) với dist_m = 47.83 m, r = 47.83 m.

(b) Kích thước so với Bảng 4.3:
- Người đi bộ Pedestrian (s01f26, idx 16): dài 0.78 m, rộng 1.00 m, cao 1.73 m. Trong Bảng 4.3, kích thước người lớn là dài 0.4–0.9 m, rộng 0.5–0.9 m, cao 1.50–1.95 m. Chiều rộng 1.00 m hơi lớn hơn khoảng tham chiếu một chút do người đi bộ mang theo túi/ba lô bên hông và vung tay khi bước.
- Xe con Car (s01f26, idx 1): dài 5.16 m, rộng 2.08 m, cao 1.54 m. So với Bảng 4.3 (SUV: dài 4.4–5.3 m, rộng 1.80–2.10 m, cao 1.65–2.10 m), kích thước này hoàn toàn vừa vặn với một chiếc xe SUV đô thị cỡ lớn.

(c) Góc yaw của xe cùng chiều và ngược chiều:
- Xe cùng chiều phía trước (s01f26, idx 4): yaw_deg = 267.3° (rất sát góc chuẩn 270°).
- Xe ngược chiều (s01f26, idx 5): yaw_deg = 84.9° (rất sát góc chuẩn 90°).

Mật độ theo khoảng cách (4 cuboid Car ở các dist_m khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| s01f26, idx 1, Car | 7.24 m | 2005 |
| s01f26, idx 2, Car | 19.23 m | 499 |
| s01f26, idx 5, Car | 21.33 m | 535 |
| s01f26, idx 14, Car | 36.28 m | 97 |

Nhận xét mật độ:
- Khi khoảng cách tăng gấp đôi (từ ~7 m lên ~19 m), số lượng điểm LiDAR phản xạ giảm đi khoảng 4 lần (từ 2005 điểm xuống ~500 điểm), tuân theo đúng quy luật suy giảm 1/r². Kết quả đo đạc thực tế này khớp với đường cong phân bố trung vị được giảng trong bài lý thuyết (xe con: ~1968 điểm ở 0–10 m; 718 điểm ở 10–20 m; 214 điểm ở 20–30 m; 72 điểm ở 30–40 m).

Tự kiểm tra và tinh chỉnh:
- Tôi đã rà soát lại các cuboid bị cảnh báo trên CVAT: hai hộp s03f20, idx 17 (Cyclist) và s04f58, idx 6 (Cyclist) đã được xoay lại góc yaw 90° để vạch đỏ dọc theo hướng di chuyển của xe và chỉnh lại kích thước dài/rộng.
- Các cảnh báo tôi giữ nguyên: xe tải s05f02, idx 6 (Truck rộng 3.21 m) được giữ nguyên vì xe chở thùng hàng cồng kềnh và có gương chiếu hậu to vươn ra ngoài; người đi bộ s01f26, idx 16 (Pedestrian có z đáy −1.397 m) giữ nguyên vì người đang đứng trên vỉa hè cao hơn lòng đường.

Đổi kiểm chéo:
- Tôi đã đổi kiểm chéo với bạn ngồi cạnh (MSSV: 2A202603120). Hai con số được chọn đối chiếu trên màn hình là: z đáy = −1.691 m của cuboid s01f26#1 và khoảng cách dist_m = 36.28 m của cuboid s01f26#14. Cả hai số đều khớp hoàn toàn giữa Bảng A và số liệu ghi trong báo cáo.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
(a) Ý nghĩa từ góc độ mô hình:
1. Nhãn 3D bắt buộc phải đo bằng đơn vị mét trong không gian thực (thay vì pixel 2D) vì xe tự hành cần tính toán chính xác cự ly phanh, vận tốc thực tế (m/s) và lập quỹ đạo đánh lái tránh va chạm.
2. Vật thể ở xa bị thưa điểm cần có quy tắc gán nhãn riêng (ngưỡng 15–20% thể tích và phải đối chiếu camera) để người gán nhãn không đoán mò, tránh nạp vào tập dữ liệu huấn luyện các mẫu nhãn sai lệch khiến mô hình bị ảo giác hoặc cảnh báo phanh gấp ngoài thực tế.

(b) Cách dùng AI:
- Công cụ: Sử dụng trợ lý AI Antigravity.
- Câu hỏi chính: Tra cứu nhanh các khoảng kích thước tham chiếu trong Bảng 4.3, đối chiếu hệ trục tọa độ VF (-y phía trước) và kiểm tra định dạng checklist nộp bài.
- Sử dụng kết quả: Tham khảo để kiểm tra lại góc xoay khi vẽ trên CVAT và rà soát lỗi format trước khi nộp.

(c) Điều còn chưa chắc:
- Một số xe SUV cỡ lớn và xe bán tải (Truck) nhìn từ phía trước khá giống nhau, nếu phần đuôi xe bị che khuất thì khó phân loại chính xác 100%.
- Các phương tiện hai bánh ở xa ngoài 40 m chỉ có một vài điểm phản xạ mờ nhạt, nếu ảnh camera bị chói nắng thì rất khó phân biệt giữa người đi bộ dắt xe (Pedestrian) và người đang lái xe (Cyclist).
