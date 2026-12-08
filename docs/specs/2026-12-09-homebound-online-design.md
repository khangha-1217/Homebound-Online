# Chuyến Tàu Về Quê (Homebound) — Design Specification

**Chủ sản phẩm đã phê duyệt toàn văn ngày 09/12/2026.**

Homebound là trải nghiệm web dành cho người Việt xa quê. Một người có thể mở điện thoại, chọn nơi muốn về rồi ngồi bên cửa sổ tàu nhìn cảnh Việt Nam. Có người đi cùng thì họ có thể chào nhau. Khi toa vắng, bản thân hành trình vẫn phải đáng trải nghiệm. Tài liệu này ghi lại các quyết định trong phiên brainstorming. Những chi tiết ghi **đề xuất** là các phương án tác giả bổ sung và chủ sản phẩm đã duyệt cùng toàn văn. [Brief sản phẩm](../homebound-online-brief.md)

## Người đi tàu và dấu hiệu thành công

Nhóm ưu tiên là người Việt sống xa quê trong nước. Nhóm thứ hai là người Việt ở nước ngoài, có thể mở tàu vào ban ngày tại nơi mình sống và gặp một Việt Nam đang về đêm. Người dùng có thể đi một mình, chỉ ngắm cảnh hoặc trò chuyện. Sản phẩm hướng tới cảm giác nhớ nhà, thư thái và có người đồng hành. Các cơ chế cạnh tranh, thành tích hoặc bắt buộc giao tiếp đi ngược mục tiêu đó.

Mở ga công khai ngay từ đầu đợt thử để hành khách tự khám phá và tự nguyện phản hồi bằng lời của mình. Dấu hiệu chính là **sau chuyến đi, hành khách tự nhắc đến một chi tiết gợi cho họ ký ức về quê nhà**. Lời mời trung tính là “Điều gì còn đọng lại với bạn sau chuyến tàu vừa rồi?”. Ghi nhận cả câu trả lời tiêu cực, trung tính và của người rời sớm. Tỷ lệ đi hết chuyến và việc tự quay lại là tín hiệu bổ sung. Một chuyến ngắn vẫn có thể có ý nghĩa.

## Từ nhà ga đến lúc về nhà

1. **Nhà ga.** Chọn hai ga khác nhau làm điểm đi và điểm đến. Vé khách có biệt danh điền sẵn, có thể đổi trước khi lên tàu. Mục “Quê mình” cho phép ghi nơi riêng tư có ý nghĩa, độc lập với hành trình. **Đề xuất** để trống mục này nếu muốn và chỉ hiện trên vé cá nhân theo mặc định.
2. **Chọn chuyến.** Khởi hành ngay bằng chuyến mới hoặc chọn một chuyến phù hợp đang chạy. Hiện người đang ngồi, chỗ còn nhận, thời gian chờ nếu có và thời gian còn lại đến ga của khách. Khách biết trước nếu sẽ bỏ lỡ phần đầu. Không cần tài khoản.
3. **Lên tàu.** Một chuyến có một toa, 15 ghế, đi trọn hành trình trong 10 phút theo đồng hồ chung của chuyến. Khi lên, khách được xếp ghế trống và có thể đổi ghế. Hai góc máy cố định là *Nhìn ra cửa sổ* và *Nhìn vào toa*. Người vào sau thấy cùng chặng, thời tiết và tiến trình như những người đã ở trong toa.
4. **Trong hành trình.** Có thể ngồi yên, bật âm thanh môi trường, vẫy tay cho một người hoặc gửi tin nhắn tự do cho cả toa. Âm thanh mặc định tắt. Tiếng bánh tàu, mưa và âm thanh theo cảnh không lấn lời báo ga. Mọi lời báo quan trọng đều có chữ. Hành khách có thể thu gọn chat.
5. **Đến ga.** Trước ga trên vé, khách thấy “Xuống tại đây” và “Ngồi tiếp”. Mặc định xuống đúng ga nếu chưa chọn khi tàu đến. Khách ngồi tiếp giữ ghế, ở lại chat. **Đề xuất** nhắc lại trước mỗi ga kế tiếp, mặc định xuống tại ga đó. Tại ga cuối tất cả hành khách đều xuống. Rời toa kết thúc quyền đọc và gửi chat.
6. **Sau chuyến.** Khách nhận bưu thiếp có thể lưu thành ảnh. Cảnh, giờ Việt Nam, thời tiết và tên ga phản ánh *nơi thực sự xuống*. Khi thiếu dữ liệu thời tiết, bưu thiếp dùng cảnh trung tính và bỏ mô tả mưa/nắng. Khách có thể đọc hoặc viết sổ chung của chính ga này. Việc lưu ảnh và chia sẻ do hành khách chủ động.

## Mạng ga và thời gian

| Vùng | Điểm đi và đến đã chốt |
|---|---|
| Bắc | Hà Nội, Nam Định, Ninh Bình, Lào Cai, Hải Phòng, Phủ Lý |
| Trung | Huế, Đà Nẵng, Nha Trang, Vinh, Đồng Hới, Tuy Hòa |
| Đông Nam Bộ | Long Khánh, Biên Hòa, Sài Gòn |
| Miền Tây | Mỹ Tho, Vĩnh Long, Cần Thơ, Cà Mau |

Bốn điểm miền Tây ghi rõ **ga ảo Homebound** khi chọn và trên vé. Tất cả 19 điểm dùng được ở hai chiều, tương ứng 342 cặp có hướng. Mạng ảo thể hiện chuyến về quê trong 10 phút. Các địa danh thật cung cấp điểm tham chiếu cho phong cảnh và thời tiết. [Mạng đường sắt hiện hữu](https://baochinhphu.vn/dau-tu-tuyen-duong-sat-my-thuy-lao-bao-sau-nam-2030-102260919170228807.htm) · [Tuyến miền Tây đang được nghiên cứu](https://baochinhphu.vn/tham-dinh-de-xuat-dau-tu-tuyen-duong-sat-toc-do-cao-ket-noi-tphcm-ca-mau-10226012616083168.htm)

**Đề xuất cho bản đồ MVP.** Dùng một trục Hà Nội → Phủ Lý → Nam Định → Ninh Bình → Vinh → Đồng Hới → Huế → Đà Nẵng → Tuy Hòa → Nha Trang → Long Khánh → Biên Hòa → Sài Gòn → Mỹ Tho → Vĩnh Long → Cần Thơ → Cà Mau. Lào Cai và Hải Phòng mỗi nơi nối với Hà Nội bằng một nhánh. Chỉ dùng đoạn giữa hai đầu vé, đảo thứ tự theo chiều đi. Những mốc cảnh như Hải Vân có thể có tọa độ thời tiết riêng mà không xuất hiện trong danh sách ga bán vé. Dùng lại cảnh giữa các tuyến có chặng chung. Nhóm thực hiện quyết định vị trí máy quay và chi tiết phong cảnh, kiểm tra lại nhận diện địa phương với người thử.

Toàn tuyến của mỗi chuyến mới dài **10 phút**; người đón giữa đường đi phần thời gian còn lại. **Đề xuất** chia thời lượng giữa các cặp ga liên tiếp theo phần bằng nhau để ga trung gian trên tuyến dài vẫn có thời gian báo và thao tác. Ga hiển thị thời gian thực còn lại theo đồng hồ chuyến. Hành trình 10 phút không làm tăng tốc chu kỳ ngày đêm.

## Ghế, đồng bộ và trường hợp biên

| Tình huống | Hành vi |
|---|---|
| Đón tàu tại một ga trung gian | Chỉ nhận nếu tàu chưa qua ga đi, còn ghế và sau đó sẽ đến ga đích. Xác nhận giữ ngay một ghế. Hủy chờ giải phóng ghế ngay. Người chờ chưa hiện diện trong toa. |
| Hai người cùng yêu cầu ghế cuối hoặc cùng đổi sang một ghế | Bộ điều phối xác nhận tối đa một yêu cầu. Người còn lại thấy trạng thái mới, giữ nguyên ghế cũ nếu thao tác đổi thất bại. Tổng số ghế có người và số ghế đang giữ không vượt 15. |
| Toa đầy | Báo đủ chỗ trước khi khách chờ. Có thể tìm chuyến khác hoặc khởi hành mới nếu ga còn nhận vé. |
| Tải lại trang, mở lại kết nối hoặc bấm hai lần | Vé khách có mã riêng. Cùng một yêu cầu được xác nhận một lần. Dựa vào đồng hồ và trạng thái của máy chủ để phục hồi đúng ghế, chặng và ga đến. Biệt danh có thể trùng. |
| Mất kết nối khi đang trên tàu | Giữ ghế tối đa 60 giây hoặc đến lúc khách phải xuống, tùy thời điểm nào đến trước. Kết nối lại kịp thì về ghế cũ. Nếu đã xuống ở ga trong khoảng giữ ghế, khi trở lại khách thấy bưu thiếp. Sau khi hết hạn giữ, giải phóng ghế. |
| Khách đóng trang trong khi đợi lên | **Đề xuất** giữ ghế đến ga hẹn. Khi tàu đến, dùng cùng khoảng chờ kết nối tối đa 60 giây, giới hạn bởi ga khách phải xuống. Hủy vé có hiệu lực ngay. |
| Quota hoặc ngân sách sắp hết | Ngừng cấp vé mới đủ sớm để bảo vệ chuyến đang chạy và vé đã xác nhận. Hiện thông báo tại sảnh trước khi khách chọn hành trình. Dành dung lượng cho cả phục hồi kết nối, xuống ga và lưu báo cáo. |

**Lên ngay giữa đường.** Chỉ hiện “Lên ngay” khi chuyến còn chỗ, còn đang chạy và hai đầu chuyến trùng đúng ga đi, ga đến trên vé theo cùng chiều. Hiện thời gian còn lại trước khi khách chọn. Với chuyến có hai đầu khác vé, chỉ hiện “Đón tàu tại [ga đi]” khi ga đi còn ở phía trước và tàu sẽ qua ga đích sau đó. Nếu chuyến này đã qua ga đi, khách có thể chọn chuyến phù hợp khác hoặc khởi hành mới.

## Phong cảnh, thời tiết và khả năng tiếp cận

Mỹ thuật **3D điện ảnh**. Dựng toa, ghế và vật thể gần bằng Blender, xuất GLB, hiển thị trực tiếp bằng Three.js. Phần xa dùng cảnh dựng sẵn có các lớp chuyển động ở tốc độ khác nhau. Tải lớp chuyển động, hiệu ứng và âm thanh sau khung hình đầu tiên. Hai góc nhìn dùng cùng vị trí ghế và cùng trạng thái chuyến. Hành khách mới vào cần thấy đúng chặng và được vẫy tay sớm, kể cả khi hiệu ứng đang tải.

Ánh sáng dùng giờ Việt Nam (`Asia/Ho_Chi_Minh`). Dấu hiệu mùa phụ thuộc từng vùng. Tết là chủ đề trang trí đầu tiên tại các ga. Lịch trang trí và tài nguyên hình, tiếng cần có nguồn và quyền sử dụng phù hợp. Cảnh Tết có thể đồng thời là cảnh mưa.

Open-Meteo cung cấp **ước tính hiện tại theo tọa độ chặng** từ mô hình thời tiết. Máy chủ dùng chung bản tin giữa các chuyến, phát cùng một trạng thái cho cả toa và ghi địa danh, nguồn, thời điểm của dữ liệu. Dữ liệu mô tả thời điểm cách hiện tại tối đa 60 phút còn dùng được. Nếu dịch vụ lỗi hoặc trả lời chậm, dùng bản tin gần nhất của cùng địa danh còn trong giới hạn 60 phút. Khi không có bản tin đủ mới, giữ lịch trình, hiển thị “Chưa có dữ liệu thời tiết” và phong cảnh trung tính đúng giờ Việt Nam. Khi có dữ liệu mới, chuyển hiệu ứng dần. Cần ghi nguồn và dùng gói phù hợp với mục đích phi thương mại của đợt thử. [Open-Meteo](https://open-meteo.com/en/docs#current) · [Điều kiện sử dụng](https://open-meteo.com/en/terms)

**Đề xuất cho thiết bị.** Giữ các nút lên tàu, đổi góc, chọn ghế, chat và xuống ga ở lớp HTML, hỗ trợ bàn phím, tên thao tác cho trình đọc màn hình và chế độ giảm chuyển động. Nếu dựng 3D lỗi hoặc mất ngữ cảnh đồ họa, hiển thị ảnh đại diện của đúng chặng và giữ các thao tác xã hội. Chế độ khôi phục này cũng dùng tiến trình chung. Chất lượng ánh sáng, kích thước GLB và mức chi tiết là các tham số để đo trên máy thật.

## Chat, sổ ga và quyền riêng tư

Chat thuộc về toa hiện tại. Vẫy tay có người nhận cụ thể. Khi khách chặn một người, hai bên không nhận tin nhắn mới của nhau và không thể vẫy tay cho nhau trong phần còn lại của chuyến. Máy chủ lọc theo mã hành khách. Hai người vẫn có thể ở cùng toa và trò chuyện với người khác. Quy tắc chặn có hiệu lực ngay, tồn tại qua lần kết nối lại.

Từ một tin nhắn, khách có thể chọn *Chặn và báo cáo*. Trước khi gửi, khách xem tin chính và tối đa năm tin liền trước họ thực sự nhìn thấy, bỏ bớt ngữ cảnh nếu muốn. Việc đóng bản báo cáo không hoàn tác thao tác chặn. Khi chuyến kết thúc, xóa chat. Bản xem trước đã mở khi còn trong toa cho phép hoàn tất ở ga; chỉ gửi cho người xử lý khi khách bấm gửi. **Đề xuất** lưu tạm bản xem trước ở phiên trình duyệt cùng bằng chứng xác thực nguồn của các tin được chọn; loại bỏ khi hủy, gửi xong hoặc hết phiên. Nội dung báo cáo đã nộp dùng kho riêng có giới hạn truy cập.

Mỗi ga có một cuốn sổ chung tồn tại qua nhiều chuyến. Khách có thể bỏ qua hoặc viết sau khi xuống ga. Trước khi gửi, giao diện cho biết biệt danh và nội dung sẽ công khai sau duyệt. Tác giả thấy *Chờ duyệt* ngay. Chỉ mục đã duyệt hiện cho người khác. **Đề xuất vận hành** chủ dự án đăng nhập khu vực quản trị để duyệt, từ chối, ẩn bài đã đăng và xử lý báo cáo quấy rối. Áp dụng giới hạn tần suất gửi, hiển thị nội dung người dùng dưới dạng văn bản thuần. Tránh đưa nội dung chat, địa danh “Quê mình” hay bản nháp báo cáo vào nhật ký theo dõi. **Đề xuất** xóa bằng chứng báo cáo 30 ngày sau khi xử lý.

**Quyền xử lý quấy rối.** Khi xác nhận báo cáo có căn cứ và chuyến còn chạy, quản trị viên có thể buộc người vi phạm rời toa. Bộ điều phối giải phóng ghế, chấm dứt quyền đọc, gửi chat và vẫy tay, đồng thời thu hồi quyền vào lại chuyến đó bằng vé hiện tại, kể cả khi tải lại trang hoặc đang trong khoảng giữ ghế 60 giây. Việc xử lý chỉ áp dụng cho chuyến liên quan. Nếu chuyến đã kết thúc, quản trị viên ghi nhận kết quả xử lý báo cáo.

## Kiến trúc và những phương án đã cân nhắc

| Quyết định | Lựa chọn và lý do | Phương án khác đã cân nhắc |
|---|---|---|
| Điều phối chuyến | Cloudflare Workers, mỗi chuyến có một Durable Object làm nguồn quyết định cho đồng hồ, vé, ghế, giới hạn chỗ, chat và kết nối lại. Cùng một nơi xử lý những yêu cầu tranh ghế. | Supabase Postgres + Realtime thuận tiện cho truy vấn và duyệt nội dung, nhưng cần phối hợp giao dịch và thông báo để xử lý khách bỏ lỡ sự kiện. |
| Hình ảnh | Toa GLB dựng trực tiếp bằng Three.js, tiền cảnh 3D, hậu cảnh dựng sẵn, hai góc máy. Tập trung chi tiết vào những thứ khách nhìn gần và tương tác. | Minh họa 2.5D và toa kết xuất sẵn giảm phần xử lý hình học. Dựng toàn bộ phong cảnh 3D cho phép nhìn quanh linh hoạt hơn nhưng tăng chi phí làm cảnh và tối ưu thiết bị. |
| Trải nghiệm xã hội | Khởi hành theo nhu cầu; một toa 15 ghế; chat chung, vẫy tay có đích, sổ theo ga và duyệt trước. | Khởi hành theo lịch tạo dịp tụ họp nhưng tăng thời gian chờ. Nhiều toa chia nhỏ cuộc trò chuyện. Sổ chung toàn mạng dày bài hơn nhưng làm yếu liên hệ giữa ký ức và ga vừa đến. |

**Đề xuất kết nối các thành phần.** Frontend TypeScript nhận ảnh đầu và GLB qua tài nguyên tĩnh. Worker cấp vé khách và tìm chuyến theo ga, chiều đi và giờ tới. Danh sách chuyến có thể tạm chậm cập nhật; chỉ trả “Đã giữ ghế” sau xác nhận của Durable Object. Mỗi chuyến lưu trạng thái có thể phục hồi, gửi thay đổi qua WebSocket, gửi lại trạng thái hiện tại khi khách quay lại. Đề xuất dùng D1 cho danh mục ga, chỉ mục chuyến, sổ ga và báo cáo. Dùng bộ nhớ đệm bản tin theo địa danh. Tái sử dụng mã vé và thao tác khi thử lại để tránh cấp ghế hoặc gửi bài hai lần. Chi tiết API, định dạng dữ liệu, thư viện giao diện và tự động hóa xuất GLB bằng Python/bpy do người triển khai quyết định sau thiết kế.

Thư viện Three.js có bộ tải glTF và tùy chọn dùng WebGPU với WebGL 2 dự phòng. Việc chọn backend mặc định cần dựa trên thử nghiệm thiết bị. Cloudflare phục vụ miễn phí yêu cầu lấy tài nguyên tĩnh trực tiếp, còn Worker và Durable Objects có hạn mức riêng. Gói Free có thể từ chối thao tác khi chạm hạn mức ngày. [Three.js GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html) · [WebGPURenderer](https://threejs.org/docs/pages/WebGPURenderer.html) · [Cloudflare Static Assets](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/) · [Durable Objects](https://developers.cloudflare.com/durable-objects/platform/pricing/)

## Quy mô, ngân sách và kiểm thử

- **1.000 lượt lên tàu trong tháng đầu**, miễn phí hoàn toàn. Không quảng cáo, bán vé hoặc kêu gọi đóng góp trong chuyến. **60 hành khách đồng thời** là tải cần kiểm thử. Hai con số là mục tiêu thiết kế; quyết định ngừng nhận khách dựa trên ngân sách và hạn mức thực.
- **120.000 đồng/tháng** cho vận hành, gồm phân phối ảnh và tiếng, đồng bộ thời gian thực, lưu trữ và thời tiết. Tách chi phí sản xuất nội dung 3D. Ghi nhận dung lượng gửi, số thao tác và thời gian xử lý trong một chuyến đại diện; 1.000 lượt × 5 MB là khoảng 5 GB, còn × 20 MB là khoảng 20 GB. Đây là kịch bản tính toán. Điều kiện mở thử là có số đo và khoảng dự phòng cho các vé đang hiệu lực.
- **Ít nhất 90% lượt thử hoàn tất trong 5 giây trở xuống** từ lúc bấm *Lên tàu* đến khi thấy đúng cảnh đầu tiên và có thể gửi một cái vẫy tay. Đo trên cấu hình điện thoại phổ thông và mạng 4G được ghi lại, có lượt bộ nhớ đệm trống, đo riêng cả hai trạng thái bộ nhớ đệm. **Đề xuất** kiểm tra Android/Chrome, iPhone/Safari và luồng chính trên máy tính. Ghi riêng thời gian chờ tàu ở ga trung gian và thời gian tải lên toa.

| Điểm kiểm thử | Hành vi cần chứng minh |
|---|---|
| Mô hình hành trình, thời gian và thời tiết | Tất cả 342 cặp khác ga đi được cả hai chiều theo đúng thứ tự, đúng 10 phút cho chuyến trọn vẹn. Kiểm tra qua nửa đêm Việt Nam, ga cuối, đổi ý ngồi tiếp, bản tin đúng ngưỡng 60 phút và bản tin quá hạn. |
| Hai hoặc nhiều phiên khách | Tranh ghế thứ 15, hủy giữ ghế, đổi ghế đồng thời, ghế trống đúng hạn, kết nối lại đúng hai phía của mốc 60 giây, ga đích đến sớm hơn hạn giữ ghế. Xác nhận đồng bộ khi tab ngủ hoặc đồng hồ điện thoại sai. |
| Lên ngay và đón tại ga | Với vé Huế → Đà Nẵng, cho lên ngay chuyến Huế → Đà Nẵng đã khởi hành còn ghế. Với chuyến Hà Nội → Sài Gòn, cho giữ ghế trước Huế và loại chuyến khỏi lựa chọn sau khi qua Huế. Không cấp vé lên ngay cho chuyến ngược chiều hoặc đã kết thúc. |
| Quyền nhìn thấy nội dung | Hai khách trùng tên, chặn hai chiều, báo cáo có ngữ cảnh, bản nháp đang mở khi tàu đến, xóa chat cuối chuyến. Bài chờ duyệt chỉ tác giả và người có quyền duyệt thấy; khách không xem được báo cáo của người khác. |
| Xử lý báo cáo có căn cứ | Buộc đúng người rời chuyến, kể cả khi trùng biệt danh. Giải phóng ghế một lần. Vé bị thu hồi không thể khôi phục phiên trong chuyến. Hành khách vẫn có thể nhận vé cho chuyến khác. Với chuyến đã kết thúc, chỉ ghi nhận kết quả. |
| Tải và lỗi dịch vụ | 60 khách trong 4 toa kín và rải trên nhiều chuyến; đợt kết nối lại, thời tiết lỗi, tải GLB chậm. Chặn nhận vé mới khi gần hết hạn mức nhưng hoàn tất chuyến đã nhận. |
| Thiết bị và trải nghiệm | Ghi lại thiết bị, cấu hình mạng, thời gian sẵn sàng, độ mượt khi đổi góc và kết quả lưu bưu thiếp. Kiểm tra chế độ im lặng, giảm chuyển động, chỉ dùng bàn phím, và ảnh bưu thiếp khớp ga xuống thật. |
| Thử nghiệm công khai | Nhận phản hồi tự nguyện ngay từ lượt đi đầu tiên. **Đề xuất** đặt mục “Góp ý” tại ga để cả người vừa đến nơi và người chủ động rời toa sớm đều có thể viết hoặc bỏ qua. Chỉ ghi nhận lý do rời sớm khi chính hành khách chia sẻ. |

## Giới hạn của đợt thử

Phạm vi MVP dừng ở 19 ga, hai góc máy, âm thanh môi trường, vé khách, một toa, bưu thiếp và sổ ga. Tùy chỉnh ngoại hình chi tiết, tin nhắn riêng, thư gửi về nhà, phòng riêng cho gia đình, nhạc nền và các sự kiện riêng ngoài Tết được để dành cho quyết định sau. Bưu thiếp có thể lưu để tự chia sẻ lên nền tảng mà khách chọn. Chưa yêu cầu tích hợp đăng trực tiếp lên mạng xã hội.

Tài liệu đã duyệt này là đầu vào cho phiên đặc tả triển khai tiếp theo.
