# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Trước vòng lặp, lệnh dict.fromkeys khởi tạo cả ba khóa Ba Đình, Cầu Giấy, Hai Bà Trưng cùng trỏ tới một đối tượng list rỗng duy nhất (gọi là L1).

| Chuyến | groups sau chuyến |
|---|---|
| (CX101, Ba Đình) | Ba Đình, Cầu Giấy, Hai Bà Trưng đều trỏ tới L1 = [CX101] |
| (CX102, Cầu Giấy) | Ba Đình, Cầu Giấy, Hai Bà Trưng đều trỏ tới L1 = [CX101, CX102] |
| (CX103, Ba Đình) | Ba Đình, Cầu Giấy, Hai Bà Trưng đều trỏ tới L1 = [CX101, CX102, CX103] |
| (CX104, Long Biên) | Ba quận trên vẫn trỏ tới L1 = [CX101, CX102, CX103]; Khác trỏ tới list mới L2 = [CX104] |
| (CX105, Cầu Giấy) | Ba quận trên trỏ tới L1 = [CX101, CX102, CX103, CX105]; Khác vẫn trỏ tới L2 = [CX104] |
| (CX106, Ba Đình) | Ba quận trên trỏ tới L1 = [CX101, CX102, CX103, CX105, CX106]; Khác vẫn trỏ tới L2 = [CX104] |
| (CX107, Gia Lâm) | Ba quận trên trỏ tới L1 = [CX101, CX102, CX103, CX105, CX106]; Khác bị ghi đè sang list mới L3 = [CX107] |

Khi kết thúc hàm, trong groups chỉ có đúng 2 đối tượng list khác nhau: một list chung L1 cho cả ba quận theo dõi và một list riêng L3 cho khóa Khác. Có thể kiểm chứng bằng lệnh in id(v) cho từng cặp k, v trong groups.items(): Ba Đình, Cầu Giấy và Hai Bà Trưng cho cùng một địa chỉ id, còn Khác cho một địa chỉ id khác.

## 2. Vì sao các quận dùng chung list

- Khi gọi dict.fromkeys(districts, []), biểu thức [] chỉ được Python tạo ra đúng một lần trước khi hàm chạy, sau đó tham chiếu tới cùng một đối tượng list đó được gán làm giá trị cho toàn bộ các khóa trong districts. Vì vậy mọi lệnh append trên bất kỳ quận theo dõi nào cũng đều sửa chung list đó và hiện lên ở cả các quận khác.
- Cách viết lại phần khởi tạo để mỗi quận có một list riêng: dùng dict comprehension groups = {district: [] for district in districts} (hoặc dùng vòng lặp for để gán [] mới ở từng lượt). Với cách này, biểu thức [] được đánh giá lại ở mỗi khóa nên tạo ra các đối tượng list độc lập nhau.

## 3. Lỗi của khóa "Khác"

- Dòng làm khóa Khác chỉ còn lại chuyến cuối cùng là dòng groups[Khác] = [code] trong nhánh else. Mỗi lần gặp chuyến thuộc quận ngoài danh sách, dòng này tạo một list mới chỉ gồm chuyến hiện tại và ghi đè lên giá trị cũ nên các chuyến trước đó (như CX104) bị mất sạch, chỉ còn lại chuyến cuối (CX107).
- Cách sửa bằng setdefault: groups.setdefault(Khác, []).append(code).
- Cách sửa bằng if kiểm tra khóa: nếu Khác chưa có trong groups thì tạo groups[Khác] = [], sau đó mới gọi groups[Khác].append(code).
- Hai cách có cùng độ phức tạp thời gian là O(1) trung bình cho mỗi chuyến vì đều chỉ băm khóa kiểm tra tồn tại trong dict rồi append vào cuối list (cách dùng if còn tiết kiệm hơn một chút vì không cấp phát list rỗng thừa ở những lần gọi sau).

## 4. max(groups, key=len) so sánh gì

- Hàm max(groups, key=len) duyệt qua các khóa của dict (tức là các chuỗi tên quận) và gọi hàm len lên từng chuỗi đó để so sánh độ dài tên quận, chứ không phải so sánh số lượng chuyến nằm trong list giá trị của mỗi quận.
- Trong kịch bản mẫu, độ dài chuỗi của từng khóa lần lượt là: Ba Đình dài 7 ký tự, Cầu Giấy dài 8 ký tự, Hai Bà Trưng dài 12 ký tự và Khác dài 4 ký tự (tính cả dấu cách). Do đó max chọn Hai Bà Trưng dù quận này thực tế không có chuyến nào.
- Cách viết lại busiest bằng một vòng lặp: nếu groups rỗng thì trả None; khởi tạo best_district = None và best_count = -1 (để trường hợp mọi quận đều có 0 chuyến vẫn lấy đúng quận đầu tiên); duyệt từng cặp district, codes trong groups.items(), nếu len(codes) > best_count thì cập nhật best_district và best_count; hết vòng lặp trả về best_district.

## 5. Quy tắc khi bằng nhau

- Nếu đổi điều kiện so sánh trong busiest từ dấu > sang dấu >=, mỗi khi gặp một quận đứng sau có số chuyến bằng với quận đang dẫn đầu, biến best_district sẽ bị ghi đè. Kết quả là hàm sẽ chọn quận đứng sau cùng thay vì quận đứng trước.
- Đặc tả cần quy định rõ cách xử lý khi bằng nhau để kết quả luôn nhất quán trên mọi cách cài đặt và kiểm thử, giúp bảng điều phối không chọn nhầm quận nhận xe dự phòng khi nhiều khu vực có cùng số chuyến cao nhất.

## 6. Độ phức tạp

Gọi n là số chuyến trong trips và k là số quận theo dõi trong districts:
- Bước khởi tạo {district: [] for district in districts} tạo k khóa, tốn O(k).
- Vòng lặp duyệt n chuyến: mỗi lượt kiểm tra district in groups tốn O(1) trung bình, append vào list tốn O(1) khấu hao và setdefault tốn O(1) trung bình, nên cả vòng lặp tốn O(n).
- Tổng độ phức tạp thời gian của group_by_district sau khi sửa là O(n + k) trung bình (bộ nhớ cũng là O(n + k)).
- Lý do không kiểm tra district in districts: districts là một list nên mỗi lần dùng toán tử in phải quét tuyến tính tốn O(k). Đặt kiểm tra đó trong vòng lặp n chuyến sẽ làm tổng độ phức tạp bị đẩy lên O(n * k), rất chậm khi dữ liệu lớn. Trong khi đó groups là dict dùng bảng băm nên district in groups chỉ tốn O(1) trung bình.

## 7. Thứ tự khóa

- Từ Python 3.7 trở đi, dict luôn giữ nguyên thứ tự các khóa theo đúng thứ tự lúc được thêm vào.
- Bước khởi tạo đưa toàn bộ các quận trong districts vào groups trước tiên theo đúng thứ tự gốc. Khóa Khác chưa được thêm lúc khởi tạo mà chỉ được chèn ở vòng lặp phía sau khi gặp chuyến đầu tiên thuộc quận ngoài danh sách, vì vậy Khác luôn tự động nằm ở cuối cùng mà không cần sắp xếp. Nếu không có chuyến nào ở quận ngoài danh sách thì khóa Khác không hề được tạo.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến: trips rỗng, districts gồm Ba Đình và Cầu Giấy | groups là Ba Đình -> [], Cầu Giấy -> [] (không có khóa Khác); busiest trả về Ba Đình | groups là Ba Đình -> [], Cầu Giấy -> []; busiest trả về Ba Đình |
| Mọi chuyến ở quận ngoài danh sách: trips gồm (CX1, Long Biên) và (CX2, Gia Lâm), districts gồm Ba Đình và Cầu Giấy | groups là Ba Đình -> [], Cầu Giấy -> [], Khác -> [CX1, CX2]; busiest trả về Khác | groups là Ba Đình -> [], Cầu Giấy -> [], Khác -> [CX1, CX2]; busiest trả về Khác |
| Danh sách quận rỗng: trips rỗng và districts rỗng; trường hợp khác trips gồm (CX1, Long Biên) và districts rỗng | Lần lượt: groups rỗng {} và busiest trả None; với CX1 thì groups là Khác -> [CX1] và busiest trả Khác | Trả về đúng {} kèm None, và Khác -> [CX1] kèm Khác |
| Hai quận bằng số chuyến: Tây Hồ có [A], Hoàn Kiếm có [B], Bắc Từ Liêm có [] | busiest trả về Tây Hồ (quận đứng trước) | busiest trả về Tây Hồ |
| Quận tên dài nhất nhưng ít chuyến nhất: Ba Đình có [CX1, CX2], Hai Bà Trưng có [], Bắc Từ Liêm có [CX3] | busiest trả về Ba Đình (2 chuyến, không bị chọn nhầm quận tên dài hơn) | busiest trả về Ba Đình |