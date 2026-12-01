# HCM-KS26-CNTT1_IT103_Session02_Ex08
THIẾT KẾ HỆ THỐNG CHỮ CHO MÀN HÌNH HÓA ĐƠN CHUYẾN ĐI

IT103 – SESSION 02 – EX08

Họ và tên: Phạm Thành Đạo
Lớp: HCM-KS26-CNTT1
Môn học: IT103 – Typography & Font Pairing
Công cụ thực hiện: FigJam, Fontjoy
Chủ đề: Thiết kế hệ thống chữ cho màn hình hóa đơn chuyến đi

⸻

I. MỤC TIÊU BÀI TẬP

* Phân chia nội dung hóa đơn thành 5 tầng chữ: H1, H2, H3, Body và Caption.
* Lựa chọn họ font, độ đậm và line-height phù hợp với từng tầng thông tin.
* Sử dụng font Monospace cho các dữ liệu định danh như biển số xe và mã chuyến.
* Thiết kế màn hình hóa đơn chuyến đi với kích thước 375 × 812px.
* Áp dụng hệ thống Typography vào một màn hình trong ứng dụng thực tế.

II. REPORT – BÁO CÁO THIẾT KẾ

BƯỚC 1. PHÂN TẦNG NỘI DUNG

1.1. Nguyên tắc phân tầng

Hệ thống chữ được chia thành 5 tầng theo mức độ quan trọng của thông tin:

Tầng	Cỡ chữ	Vai trò
H1	32px	Thông tin quan trọng nhất
H2	24px	Tiêu đề và thông tin chính
H3	20px	Thông tin nổi bật cấp hai
Body	16px	Nội dung thông thường
Caption	12px	Ghi chú và thông tin phụ

1.2. Phân loại 8 nội dung của hóa đơn

STT	Nội dung	Tầng chữ	Cỡ chữ	Độ đậm
1	Tổng thanh toán: 68.400đ	H1	32px	ExtraBold 800
2	Lộ trình: 85 Hàng Nón đến Sân bay Nội Bài	H2	24px	SemiBold 600
3	Tên tài xế: Lê Quang Minh	H3	20px	Medium 500
4	Cước 12 km: 57.000đ	Body	16px	SemiBold 600
5	Phụ phí giờ cao điểm x1.2: +11.400đ	Body	16px	Regular 400
6	Biển số xe: 30K-108.01	Body	16px	Medium 500
7	Mã chuyến: GR-20108K	Body	16px	Medium 500
8	Hóa đơn điện tử đã gửi về email của bạn	Caption	12px	Regular 400

Giải thích lựa chọn:

* H1 dành cho tổng thanh toán vì đây là thông tin hành khách cần nhận biết đầu tiên.
* H2 dành cho lộ trình vì giúp hành khách xác định điểm đi và điểm đến.
* H3 dành cho tên tài xế để người dùng dễ nhận diện người thực hiện chuyến đi.
* Body dành cho chi tiết chi phí và dữ liệu chuyến đi.
* Caption dành cho ghi chú phụ, không cần thu hút sự chú ý bằng các thông tin chính.

BƯỚC 2. TÍNH LINE-HEIGHT

2.1. Quy tắc tính

* H1, H2, H3: line-height từ 1,2 đến 1,35 lần cỡ chữ.
* Body, Caption: line-height từ 1,4 đến 1,6 lần cỡ chữ.

2.2. Bảng tính line-height

Tầng	Cỡ chữ	Phép tính	Line-height
H1	32px	32 × 1,25	40px
H2	24px	24 × 1,33	32px
H3	20px	20 × 1,3	26px
Body	16px	16 × 1,5	24px
Caption	12px	12 × 1,5	18px

Giải thích:

Line-height hợp lý giúp các dòng chữ không bị dính vào nhau, đặc biệt là các dấu thanh trong tiếng Việt. Tiêu đề lớn sử dụng line-height thấp hơn nội dung thông thường để giữ bố cục gọn gàng.

BƯỚC 3. LỰA CHỌN FONT CHỮ

3.1. Hệ thống font sử dụng

Bài thiết kế sử dụng tối đa 2 họ font chính và 1 font Monospace.

Font	Nhóm font	Vị trí sử dụng
Work Sans	Sans-serif	H1, H2
Open Sans	Sans-serif	H3, Body, Caption
Roboto Mono	Monospace	Biển số xe, mã chuyến

3.2. Lý do lựa chọn

Work Sans:

* Kiểu chữ hiện đại, rõ ràng.
* Phù hợp với giao diện ứng dụng di động.
* Tạo sự nổi bật cho thông tin quan trọng.

Open Sans:

* Dễ đọc ở nhiều kích thước.
* Phù hợp với nội dung dài và thông tin phụ.
* Hỗ trợ hiển thị tiếng Việt.

Roboto Mono:

* Các ký tự có độ rộng bằng nhau.
* Hỗ trợ việc đối chiếu dữ liệu định danh.
* Phù hợp với biển số xe và mã chuyến.

3.3. Phân bổ font và độ đậm

Tầng	Font	Font Weight
H1	Work Sans	ExtraBold 800
H2	Work Sans	SemiBold 600
H3	Open Sans	Medium 500
Body	Open Sans	Regular 400 / SemiBold 600
Caption	Open Sans	Regular 400
Dữ liệu định danh	Roboto Mono	Medium 500

3.4. Sử dụng Fontjoy

Fontjoy được sử dụng để tham khảo cách ghép cặp font chữ.

Quy trình thực hiện:

1. Truy cập Fontjoy.
2. Chọn mức Contrast Balanced.
3. Khóa font Work Sans cho tầng tiêu đề.
4. Sử dụng Generate để tìm font phù hợp cho nội dung.
5. Kiểm tra khả năng hiển thị tiếng Việt có dấu.
6. Kiểm tra khả năng đọc ở kích thước 12px.
7. Kiểm tra tổng số họ font được sử dụng.

Kết luận: Fontjoy chỉ đóng vai trò gợi ý. Quyết định cuối cùng dựa trên khả năng đọc, tính nhất quán và mức độ phù hợp với giao diện thực tế.

BƯỚC 4. KIỂM TRA DỮ LIỆU ĐỊNH DANH

4.1. Font sử dụng

Roboto Mono – Medium 500, kích thước 16px, line-height 24px.

4.2. Kiểm tra mã chuyến

Mã chuyến: GR-20108K

Ký tự dễ nhầm	Số lần xuất hiện
Số 0	2
Chữ O	0
Số 1	1
Chữ I	0
Tổng cộng	3

4.3. Kiểm tra biển số xe

Biển số: 30K-108.01

Sử dụng Roboto Mono để các ký tự có độ rộng đồng đều và dễ đối chiếu.

4.4. Nhận xét

Mã chuyến GR-20108K có 3 ký tự thuộc nhóm dễ nhầm lẫn, gồm 2 số 0 và 1 số 1. Việc sử dụng Roboto Mono giúp phân biệt các ký tự rõ ràng hơn, hạn chế sai sót khi hành khách đối chiếu mã chuyến và thông tin tài xế.

Lưu ý: Cần phóng to và kiểm tra hình dạng thực tế của số 0, chữ O, số 1 và chữ I trong font được chọn.

⸻

III. DESIGN – THIẾT KẾ HÓA ĐƠN

BƯỚC 1. THIẾT LẬP KHUNG THIẾT KẾ

1.1. Kích thước màn hình

Thành phần	Kích thước
Chiều rộng frame	375px
Chiều cao frame	812px
Số cột	4 cột
Margin trái	20px
Margin phải	20px
Gutter	12px
Chiều rộng vùng nội dung	335px
Chiều rộng mỗi cột	74,75px

Công thức tính chiều rộng mỗi cột:

(335 - 3 × 12) / 4 = 74,75px.

1.2. Bảng màu

Thành phần	Mã màu	Công dụng
Background	#F5F7FA	Nền màn hình
Surface	#FFFFFF	Nền hóa đơn
Primary Text	#172033	Chữ chính
Secondary Text	#667085	Chữ phụ
Accent	#087E5B	Nhấn mạnh tổng tiền
Divider	#E5E7EB	Đường phân cách

BƯỚC 2. BỐ CỤC HÓA ĐƠN

2.1. Nội dung hóa đơn

HÓA ĐƠN CHUYẾN ĐI

TỔNG THANH TOÁN

68.400đ

Đã thanh toán

⸻

CHI TIẾT CHI PHÍ

Khoản mục	Số tiền
Cước 12 km	57.000đ
Phụ phí giờ cao điểm x1.2	+11.400đ
Tổng thanh toán	68.400đ

⸻

THÔNG TIN CHUYẾN ĐI

Lộ trình

85 Hàng Nón đến Sân bay Nội Bài

Tài xế

Lê Quang Minh

Biển số xe

30K-108.01

Mã chuyến

GR-20108K

⸻

GHI CHÚ

Hóa đơn điện tử đã gửi về email của bạn.

2.2. Nguyên tắc bố cục

* Tổng thanh toán 68.400đ phải là nội dung nổi bật nhất.
* Tên các khoản mục căn lề trái.
* Các giá trị tiền căn lề phải trên cùng một đường thẳng đứng.
* Các dòng khoản mục chỉ sử dụng một dòng.
* Lộ trình và ghi chú tối đa hai dòng, nội dung dài hơn được cắt bằng dấu ba chấm (…).
* Biển số xe và mã chuyến sử dụng Roboto Mono.
* Khoảng cách giữa các nhóm thông tin từ 16px đến 24px.

BƯỚC 3. GHI CHÚ TYPOGRAPHY TRÊN FIGJAM

Phần tử	Font	Cỡ chữ	Weight	Line-height
Tổng thanh toán	Work Sans	32px	800	40px
Lộ trình	Work Sans	24px	600	32px
Tên tài xế	Open Sans	20px	500	26px
Cước 12 km	Open Sans	16px	600	24px
Phụ phí	Open Sans	16px	400	24px
Biển số xe	Roboto Mono	16px	500	24px
Mã chuyến	Roboto Mono	16px	500	24px
Ghi chú	Open Sans	12px	400	18px

⸻

IV. ÁP DỤNG TYPOGRAPHY VÀO ỨNG DỤNG THỰC TẾ

1. Ứng dụng lựa chọn

ShopeeFood – Màn hình chi tiết đơn hàng / Hóa đơn đơn hàng.

Mục tiêu là giúp người dùng nhận biết nhanh tổng thanh toán, tên món ăn và các thông tin liên quan đến đơn hàng.

2. Phân tầng nội dung

Sử dụng một ví dụ minh họa đơn hàng:

Nội dung	Tầng	Cỡ chữ	Line-height
Tổng thanh toán: 80.000đ	H1	32px	40px
Tên món: Phở bò tái	H2	24px	32px
Phí giao hàng: 16.000đ	Body	16px	24px
Ghi chú: Đơn hàng đã được xác nhận	Caption	12px	18px

3. Hai dòng báo cáo áp dụng

Mình đã áp dụng hệ thống Typography vào màn hình chi tiết đơn hàng của ShopeeFood, giúp người dùng dễ dàng nhận biết tổng thanh toán và tên món ăn.

Mình sử dụng các tầng chữ nhỏ hơn cho thông tin phụ, kết hợp khoảng cách dòng hợp lý để tăng khả năng đọc và tạo sự nhất quán cho giao diện.

⸻

V. TỔNG KẾT

1. Kiến thức đạt được

Sau khi thực hiện bài tập, em hiểu và vận dụng được:

* Bốn thông số Typography: Typeface, Font Weight, Line-height và Letter-spacing.
* Cách phân chia nội dung thành năm tầng chữ H1, H2, H3, Body và Caption.
* Cách tính line-height phù hợp cho từng tầng.
* Cách lựa chọn Sans-serif, Serif và Monospace theo mục đích sử dụng.
* Cách sử dụng Fontjoy để tham khảo và ghép cặp font chữ.
* Cách sử dụng Monospace cho các dữ liệu định danh.
* Cách tổ chức thông tin để người dùng nhận biết nội dung quan trọng nhanh hơn.

2. Những nguyên tắc cần ghi nhớ

1. Tổng tiền và thông tin quan trọng phải được ưu tiên về kích thước và độ đậm.
2. Nội dung thông thường cần line-height từ 1,4 đến 1,6 lần cỡ chữ.
3. Tiêu đề cần line-height từ 1,2 đến 1,35 lần cỡ chữ.
4. Không sử dụng quá nhiều họ font trên cùng một màn hình.
5. Dữ liệu định danh nên sử dụng Monospace.
6. Không phụ thuộc hoàn toàn vào gợi ý của AI; phải kiểm tra khả năng hiển thị tiếng Việt và độ dễ đọc.

3. Kết luận

Typography là một yếu tố quan trọng trong thiết kế UI/UX. Việc tổ chức chữ hợp lý không chỉ giúp giao diện đẹp và chuyên nghiệp hơn mà còn giúp người dùng đọc nhanh, hiểu đúng và hạn chế nhầm lẫn thông tin.

Thông qua bài tập này, em đã hiểu cách xây dựng hệ thống chữ có phân cấp, lựa chọn font phù hợp và ứng dụng Typography vào thiết kế giao diện thực tế.

⸻

KẾT THÚC BÀI TẬP

Sinh viên thực hiện: Phạm Thành Đạo
Lớp: HCM-KS26-CNTT1
Môn học: IT103 – Session 02 – Exercise 08
