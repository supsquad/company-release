# Company Mobile cho Android

Company Mobile giúp quản trị viên theo dõi sản phẩm, xử lý việc và sự cố, đọc
thông báo bằng tài khoản Company Console.

## Tải APK

Mở [GitHub Releases](https://github.com/supsquad/company-release/releases) và
chọn phiên bản muốn cài. Bản ổn định mới nhất có nhãn **Latest**. Các bản thử
nghiệm có nhãn **Pre-release**.

Trong **Assets**, tải `company-mobile-v<version>.apk`. Để kiểm tra tệp đã tải,
đối chiếu mã SHA-256 của APK với giá trị trong `SHA256SUMS.txt` của cùng bản
phát hành.

## Cập nhật

Từ bản `v0.1.2-beta.2`, bạn chỉ cần cài APK một lần. Khi có bản mới, ứng
dụng hiện **Có bản cập nhật**. Bấm **Cập nhật** để tải và cài. Lần đầu, Android
hỏi quyền **Cho phép từ nguồn này** cho Company Console. Bật quyền đó rồi quay lại
ứng dụng. Kiểm tra thủ công hoặc chọn nhận bản thử nghiệm ở **Cài đặt → Cập nhật
ứng dụng**. Bản `v0.1.2-beta.1` trở về trước cần tải và cài tay một lần.

Ứng dụng đọc `android/stable.json` hoặc `android/beta.json` trong repo này để
biết bản mới nhất. CI của Company Mobile ghi hai file đó sau mỗi lần phát hành,
không sửa tay.

## Ghi chú phát hành

<!-- Khi chuẩn bị phát hành, thêm mục mới nhất ở đầu phần này với tiêu đề
     `### v<version> — YYYY-MM-DD` và các thay đổi dành cho người dùng. -->

### v0.1.2-beta.18 — 2026-12-31

- Khi sản phẩm báo rõ vấn đề nằm ở đâu, tên sự cố kèm mã đó, ví dụ **Nguồn proxy ngừng (genrouter)**. Nhờ vậy bạn phân biệt được các sự cố cùng loại đang mở của một sản phẩm.
- Sản phẩm có thể tự báo đã hồi phục để đóng đúng sự cố của mình. Trong **Chi tiết** của sự cố, **Cách đóng** khi đó ghi **Sản phẩm báo đã hồi phục**.

### v0.1.2-beta.17 — 2026-12-30

- App gọn lại, chỉ giữ những phần đang dùng: **Hôm nay**, **Việc cần làm**, **Sản phẩm**, **Sự cố**, **Tăng trưởng**, **Hạ tầng theo sản phẩm** và **Lịch sử thông báo**. Company Console trên web có cùng các màn hình này.
- Đã gỡ **Quyết định**, **Kế hoạch tuần**, đánh giá và nhận xét của AI, chi phí LLM, danh mục **Repo** và **Tài nguyên**. Sơ đồ hạ tầng chỉ dựa trên manifest do sản phẩm gửi.
- Trong **Việc cần làm**, đã gỡ hoãn việc và chấm phân loại của AI. Vuốt phải để đánh dấu đã xử lý như trước. Việc loại sự cố có đường dẫn **Xem sự cố** để mở thẳng sự cố đó.
- Cần cập nhật lên bản này: máy chủ sắp bỏ dữ liệu của các phần đã gỡ, nên vài màn hình ở bản trước sẽ báo lỗi.

### v0.1.2-beta.16 — 2026-12-24

- **Bản tin ngày** có giao diện mới. Đầu bản tin là một câu kết luận về điều đáng chú ý nhất trong ngày, kèm nhận xét của AI và đường dẫn mở đúng sản phẩm hoặc sự cố.
- **Tăng trưởng** trong bản tin gọn lại thành một bảng: mỗi sản phẩm một dòng với một chỉ số chính, đường 7 ngày, số hôm qua và phần trăm thay đổi. Màu xanh là thay đổi tốt, màu đỏ là thay đổi xấu. Sản phẩm cần xem nằm trên cùng, sản phẩm thiếu báo cáo ghi **Chưa gửi**.
- **Hôm nay** chỉ hiện kết luận và bảng tăng trưởng. Mở bản tin từ thông báo để xem thêm số việc cần làm, sự cố mở, quyết định chờ duyệt và các sự cố trong 24 giờ qua.
- Giao diện mới áp dụng từ bản tin kế tiếp. Các bản tin đã gửi trước đó vẫn hiện dạng chữ.

### v0.1.2-beta.15 — 2026-12-21

- Logo mới của Company: chữ C kèm một chấm tín hiệu, màu trắng trên nền tím. Logo giống hệt trên Company Console, trong app và ở icon trên màn hình chính.
- Trên Android, icon app không còn bị thu nhỏ vào vòng tròn trắng và đổi màu theo chủ đề của máy từ Android 13. Thông báo đẩy hiện logo Company thay cho ô vuông trắng.
- Có giao diện tối. Chọn **Theo hệ thống**, **Sáng** hoặc **Tối** ở **Cài đặt → Giao diện**. Mặc định app theo cài đặt sáng tối của máy.

### v0.1.2-beta.14 — 2026-12-18

- Giao diện mới, cùng kiểu với Company Console: nền xám nhạt, thẻ trắng viền mảnh, chữ Inter, giữ màu tím của Company. Nút, nhãn trạng thái, bộ lọc và danh sách trông giống nhau trên mọi màn hình.
- **Bản tin ngày** trên **Hôm nay**, và khi mở bản tin từ thông báo, chia thành từng mục có tiêu đề thay cho một khối chữ. Đầu bản tin có nhãn **Ổn**, **Có cảnh báo** hoặc **Có sự cố**; mỗi việc có nhãn P1, P2, P3 và nhận xét AI nằm trên một dòng riêng.
- Đã gỡ **Tự động hóa**. Company không còn chạy kịch bản xử lý cho sản phẩm, nên mọi sự cố đều chuyển cho người vận hành. Sự cố mất khả dụng tự đóng khi sản phẩm báo hoạt động bình thường liên tục 30 phút. Trạng thái **Đang giảm thiểu** không còn.

### v0.1.2-beta.13 — 2026-12-16

- **Tăng trưởng** chỉ hiện số liệu mà từng sản phẩm tự báo cáo mỗi ngày, kèm đánh giá AI. Company không còn tự tính chỉ số nào cho sản phẩm, nên đã gỡ **Định nghĩa chỉ số**, chi phí LLM ước tính, bản tin trong ngày và hai nút **Tính lại số liệu**, **Tạo bản tin**.
- Bản rà soát mới trong **Kế hoạch tuần** gồm sự cố vận hành, tự động hóa và phụ thuộc. Tự động hóa chỉ xuất hiện với sản phẩm có kịch bản xử lý. Kế hoạch không còn đề nghị bổ sung chỉ số hay đối chiếu chi phí LLM.
- Sản phẩm muốn theo dõi một khoản chi phí, chẳng hạn chi phí LLM, tự khai chỉ số đó trong manifest và gửi trong báo cáo ngày.

### v0.1.2-beta.12 — 2026-12-16

- Trong **Kế hoạch tuần**, bản rà soát mới tập trung vào chỉ số, sự cố vận hành, tự động hóa, phụ thuộc và chi phí LLM. Khi bạn duyệt một mục, ứng dụng ghi nhận trạng thái **Đã duyệt**.
- Đã gỡ **Tiếp thị RoProxy** và **Cải tiến RoProxy** khỏi trang sản phẩm. Bạn vẫn có thể xem tình trạng, sự cố, tăng trưởng và hạ tầng của RoProxy.
- Đã gỡ công cụ khôi phục số liệu xuất bản Blog khỏi **Tự động hóa**. Mỗi sản phẩm tự quản lý nội dung của mình.

### v0.1.2-beta.11 — 2026-12-16

- Trong **Hạ tầng theo sản phẩm**, mở một sản phẩm để xem mục **Dịch vụ bên thứ ba**: các dịch vụ bên ngoài mà sản phẩm dùng, như Resend hay Axiom. Mỗi dịch vụ ghi công dụng (Email, Nhật ký, Thanh toán…), tình trạng và việc sản phẩm dùng dịch vụ đó. Dịch vụ mà sản phẩm vẫn chạy được khi thiếu ghi **Tùy chọn**.
- Chạm vào một dịch vụ để xem mọi sản phẩm đang dùng nó.
- Mục này có dữ liệu khi sản phẩm khai báo dịch vụ trong manifest. Dịch vụ bên ngoài khai báo theo cách cũ cũng hiện ở đây.

### v0.1.2-beta.10 — 2026-12-15

- Sự cố có tên và lời giải thích. Mở một sự cố, hoặc một việc loại sự cố trong **Việc cần xử lý**, để xem mục **Đang gặp sự cố gì**: từng vấn đề kèm mức độ, ảnh hưởng và việc nên làm trước. Sản phẩm chưa khai báo phần giải thích thì sự cố vẫn hiện mã tín hiệu như trước.
- Ứng dụng dùng tiếng Việt giống Company Console trên web. Màn chi tiết không còn hiện tên trường hay mã tiếng Anh, chẳng hạn lý do xử lý sự cố, trạng thái lần chạy hay nguồn dữ liệu.
- Một số tên đổi cho khớp bản web: **Tiếp thị RoProxy**, **kịch bản xử lý**, **bản rà soát**, **đề bài**, và chế độ tự động hóa **Tắt**, **Thủ công**, **Theo giờ và thủ công**.

### v0.1.2-beta.9 — 2026-12-15

- Ứng dụng nhận thông báo đẩy kể cả khi đang đóng, ví dụ khi có việc P1 hoặc khi sản phẩm gặp sự cố. Chạm vào thông báo để mở việc tương ứng.
- Sau khi đăng nhập, ứng dụng xin quyền gửi thông báo. Nếu đã từ chối, bật lại trong cài đặt thông báo của điện thoại.

### v0.1.2-beta.8 — 2026-12-15

- Sản phẩm giờ chỉ có mã, không còn tên riêng. Danh sách sản phẩm, trang sản phẩm, **Phân tích** và **Việc cần xử lý** hiện mã sản phẩm, ví dụ `broma-workspace`.
- Khi **Thêm sản phẩm**, nhập mã gồm chữ thường, số và dấu gạch ngang, ví dụ `company-app`. Mã không đổi được sau khi tạo.
- Cần cập nhật lên bản này: từ nay bản trước không mở được danh sách sản phẩm.

### v0.1.2-beta.7 — 2026-12-11

- Sản phẩm chạy trên nhiều máy chủ hiện tình trạng theo từng nơi chạy. Trong **Hạ tầng theo sản phẩm**, sản phẩm và thành phần ghi số nơi chạy đang hoạt động, ví dụ "1/2 nơi chạy hoạt động". Mở một thành phần để xem mục **Theo nơi chạy** với tình trạng và thời điểm báo gần nhất của từng máy chủ. Chạm vào một nơi chạy để mở máy chủ đó.
- Khi chỉ một trong các máy chủ gặp sự cố, thành phần hiện Suy giảm thay vì Ngừng hoạt động.

### v0.1.2-beta.6 — 2026-12-10

- Trong **Hạ tầng theo sản phẩm**, mở một sản phẩm để xem các thành phần bên trong theo từng nhóm, kèm tình trạng do sản phẩm báo: Hoạt động, Suy giảm, Ngừng hoạt động, Mất tín hiệu hoặc Chưa theo dõi. Thành phần bị một dịch vụ hỏng kéo theo ghi rõ dịch vụ đó. Chạm vào thành phần để xem nó gọi tới đâu.
- Hộp thông báo nhận cảnh báo **Tài nguyên ngừng hoạt động** khi một máy chủ hay dịch vụ dùng chung ngừng, kèm các sản phẩm bị ảnh hưởng.
- Trang sản phẩm mở trạng thái kết nối thay cho nút kiểm tra tình trạng. Các công cụ không còn dùng được đã được gỡ: quy tắc tinh chỉnh, trang bản phát hành ổn định, xuất bản nháp Blog và ghi nhận nguồn RoProxy trong Marketing.

### v0.1.2-beta.5 — 2026-12-09

- Mở **Hạ tầng theo sản phẩm** để xem từng sản phẩm triển khai ở đâu, phụ thuộc vào dịch vụ nào và bên nào đang dùng sản phẩm. Chạm vào một đích để xem các quan hệ và phạm vi ảnh hưởng.
- Hai công cụ **Marketing RoProxy** và **Cải tiến RoProxy** nằm trong trang sản phẩm RoProxy. Bạn có thể mở hạ tầng từ trang của bất kỳ sản phẩm nào.

### v0.1.2-beta.4 — 2026-12-09

- Trên màn **Hôm nay**, chạm vào P1, P2 hoặc P3 để mở danh sách việc ở mức ưu tiên đó. Chạm vào thẻ tình trạng để xem chi tiết sản phẩm.
- Trong **Cài đặt**, bạn có thể tìm công cụ theo tên hoặc duyệt các nhóm lịch sử, vận hành sản phẩm và hạ tầng.
- Khi điền biểu mẫu dài, nút lưu hoặc xác nhận luôn nằm ở cuối màn hình, kể cả khi cuộn qua các trường.
- Màn đăng nhập, thanh điều hướng và nhãn trạng thái dùng cùng phong cách với Company Admin trên web.

### v0.1.2-beta.3 — 2026-12-06

- Ứng dụng có cùng màu và kiểu giao diện với Company Console trên web: màu tím chủ đạo, thanh tab tối, nhãn trạng thái có màu và màn đăng nhập mới. Biểu tượng ứng dụng cũng đổi sang màu tím.
- **Hôm nay** hiện mỗi sản phẩm thành một thẻ có dải màu theo tình trạng, kèm điểm AI, số sự cố đang mở và ngày báo cáo gần nhất. Khi mọi điều chỉnh tự động đang tạm dừng, ứng dụng báo ở đầu trang.
- Danh sách sản phẩm, quyết định và sự cố hiện trạng thái bằng nhãn màu. Việc quá hạn và việc mà luật cố định yêu cầu xử lý ngay hiện trong khung màu đỏ.
- Khi phóng to chữ, các nút trong thẻ việc tự xuống dòng thay vì bị cắt.

### v0.1.2-beta.2 — 2026-12-05

- Ứng dụng tự báo khi có bản mới. Bấm **Cập nhật** để tải và cài ngay trong ứng dụng, không cần tải APK từ GitHub nữa. Lần đầu, Android hỏi quyền **Cho phép từ nguồn này** cho Company Console. Bật quyền đó rồi quay lại ứng dụng để cài tiếp.
- **Cài đặt → Cập nhật ứng dụng** cho biết phiên bản đang dùng và nội dung của bản mới. Bạn có thể kiểm tra cập nhật ngay hoặc bật **Nhận bản thử nghiệm**.
- Cần cài tay bản này một lần. Từ bản sau, ứng dụng tự cập nhật.

### v0.1.2-beta.1 — 2026-12-04

- Ứng dụng có 4 tab mới: **Hôm nay**, **Việc cần làm**, **Sản phẩm** và **Cài đặt**. Quyết định, sự cố, lịch sử thông báo và các công cụ vận hành nằm trong **Cài đặt**.
- **Hôm nay** cho biết số việc cần xử lý theo mức P1, P2, P3 và tình trạng của từng sản phẩm.
- **Việc cần làm** gom sự cố, yêu cầu duyệt và các việc còn dở. Vuốt sang phải để đánh dấu đã xử lý, vuốt sang trái để nhắc lại sau 1 giờ, 08:00 sáng mai hoặc 3 ngày. Mở một việc để xem lý do, duyệt hoặc từ chối, hoặc bỏ qua kèm lý do.
- Khi bấm vào thông báo nhắc việc, ứng dụng mở thẳng việc đó.
- Nút **Đăng xuất** chuyển sang tab **Cài đặt**.

### v0.1.1 — 2026-12-02

- Sau khi đăng nhập, bạn có thể đóng rồi mở lại ứng dụng trong tối đa 30 ngày mà không phải nhập lại mật khẩu. Ứng dụng lưu phiên trong kho bảo mật của điện thoại.
- Nếu mất mạng trong lúc gia hạn phiên, ứng dụng sẽ thử lại khi bạn dùng tiếp. Khi chọn **Công cụ → Đăng xuất**, phiên trên điện thoại sẽ được thu hồi.

### v0.1.0 — 2026-12-02

- Đăng nhập bằng tài khoản quản trị Company Console để xem sản phẩm, theo dõi tăng trưởng và kiểm tra các sự cố trên điện thoại Android.
- Mở một quyết định để xem bằng chứng, duyệt hoặc từ chối và ghi lý do xử lý.
- Đọc bản tin ngày và thông báo trong hộp thư của ứng dụng. Bản này chưa hỗ trợ thông báo đẩy.
