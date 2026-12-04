# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo**: `yolo26n.pt`, dùng cho baseline và huấn luyện thống nhất ở tất cả vòng.
- **Số ảnh test và số box theo từng lớp**: 30 ảnh test; 91 box `car`, 6 box `truck`, 11 box `pedestrian`—tổng cộng 108 box.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do**: Chọn bằng `python3 tools/al.py init --seed 42`, tạo ngẫu nhiên 20 ảnh khác nhau từ pool. Việc dùng seed cố định giúp vòng 0 có thể tái tạo lại.
- **Quy ước tôi tự thêm khi gán nhãn**: N/A — không ghi thêm quy ước ngoài [GUIDELINE.md](/d:/AI20K_LAB/K5-L2-DAY19-TranThanhHung-2A202603247-ActiveLearningPipeline/docs/GUIDELINE.md).

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.719 | 0.837 | 0.759 | 0.796 | 0.836 | 0.425 | 0.897 |
| round0 | 20 | 0.792 | 0.878 | 0.796 | 0.835 | 0.877 | 0.645 | 0.855 |
| round1 | 35 | 0.859 | 0.829 | 0.852 | 0.840 | 0.902 | 0.798 | 0.876 |
| round2 | 50 | 0.874 | 0.829 | 0.852 | 0.840 | 0.902 | 0.809 | 0.910 |

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng IoU 0,50. **mAP50** là trung bình AP50 của ba lớp trên cùng bộ test 30 ảnh.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 48 / 6 / 3 / 10 / 12 | `d19_172` có uncertainty 0.8869 và `d19_239` có uncertainty 0.7946; có nhiều box dự đoán gần nhau hoặc độ tin cậy thấp. |
| round2 | 15 / 15 | 56 / 0 / 0 / 5 / 0 | `d19_172` được chọn ở vòng trước, còn `d19_239` và `d19_193` là các ảnh xuất hiện trong danh sách uncertainty cao từ model vòng 1. |

Danh sách vòng 2 được model chọn đầy đủ và đã duyệt 15/15 ảnh.

## 4. Phân tích

- **So sánh model sau train với baseline COCO**:
  - mAP50 tăng từ 0.719 ở baseline lên 0.874 ở round2.
  - AP50 `car` tăng từ 0.836 lên 0.902.
  - AP50 `truck` tăng mạnh nhất, từ 0.425 lên 0.809.
  - AP50 `pedestrian` tăng nhẹ từ 0.897 lên 0.910.

- **Lớp cải thiện nhiều nhất và kém nhất**:
  - Cải thiện nhiều nhất là `truck`, tăng 0.384 AP50; nguyên nhân có thể do mẫu train ban đầu ít và mỗi vòng bổ sung thêm các trường hợp xe tải.
  - Kém nhất so với baseline và cũng là lớp khó nhất ở vòng 2 là `truck` với AP50 0.809, do số nhãn ground truth chỉ có 6 box và vẫn còn FP lớn.

- **Lỗi theo ID ảnh**:
  - **Bỏ sót**: `d19_266.jpg`. Bên trái ảnh có người/nhóm người gần các xe; có thể có pedestrian ở vùng `xtl` khoảng 279–296 px nhưng model không tạo dự đoán pedestrian tương ứng. Giả thuyết: người bị che hoặc trộn trong bóng, vật nhỏ và chỉ chiếm ít pixel.
  - **Nhận nhầm**: `d19_049.jpg`, FN = 13 và FP = 8 ở round2. Model dự đoán cả `car` và `truck` gần cùng vị trí của một box `car` ground truth. Box `truck` gần box 151.1–188.6 px là khả năng FP. Giả thuyết: van/pickup/truck có ngoại hình tương đồng nên model không phân biệt rõ hai lớp.

- **Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0**:
  - Vòng 0 chọn ngẫu nhiên seed 42 để phủ nhiều ảnh đại diện.
  - Vòng 1 và vòng 2 chọn 15 ảnh theo uncertainty từ dự đoán model, ưu tiên box có độ tin cậy gần 0,5 hoặc ảnh có dự đoán nhiều nhưng không chắc. Vì vậy tập sau tập trung vào biên giới quyết định thay vì phân bố ngẫu nhiên.

## 5. Giới hạn

- Bộ test gồm 30 ảnh từ ba đoạn ghi R04, R05 và R06. Phép đo chỉ phản ánh ba đoạn có trong bộ test, nên không thể khẳng định model tổng quát cho mọi điều kiện ánh sáng, vị trí camera hoặc địa điểm.
- Bộ test có phân bố lớp mất cân bằng: 91 box `car`, 6 box `truck`, 11 box `pedestrian`. Đánh giá truck đặc biệt nhạy cảm do ground truth ít.
- Dừng sau round2: round0 có 20 ảnh train, round1 bổ sung 15 ảnh, round2 bổ sung 15 ảnh và đạt tổng cộng 50 ảnh train; đã có kết quả đầy đủ cho cả bốn phase cùng bộ test.
- Nếu có thêm hai giờ: gán vòng 3 gồm 15 ảnh do round2 sinh ra, train lại và so sánh kết quả; nếu có thể, cân nhắc bổ sung thêm nhãn truck/pedestrian để cải thiện hai lớp hiếm.