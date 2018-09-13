Welcome to the vtiger_guide wiki!

Máy chủ thư đi(Outgoing Sever) được sử dụng để định tuyến vtiger CRM tới máy chủ email để gửi email.

Tự động hóa tất cả email gửi đi của bạn trong trang Email Setting.
Email được gửi từ Vtiger được chuyển tiếp từ địa chỉ email do người dùng xác định nhưng được gửi qua máy chủ email Vtiger. Quản trị viên có thể thay đổi máy chủ email gửi đi từ Vtiger để sở hữu máy chủ email. Cài đặt Máy chủ thư đi(Outgoing sever), còn được gọi là máy chủ SMTP, được sử dụng để định tuyến vtiger CRM với máy chủ email để gửi email; cụ thể hơn, cho dù email được gửi có hoặc không có xác thực thông tin người dùng của bạn trước tiên.

Thay đổi tài khoản thư cho các email gửi đi từ máy chủ Vtiger sang máy chủ thư của bạn. Các email bạn gửi sẽ được duyệt qua từ máy chủ của bạn.

# Gửi email thông qua máy chủ email Vtiger là sự lựa chọn được đề nghị.
     Máy chủ email Vtiger cho phép người dùng xác định địa chỉ FROM được sử dụng tại thời điểm gửi email. Một số máy chủ email, chẳng hạn như Gmail, không cho phép ghi đè địa chỉ FROM. (Vtiger xác nhận rằng địa chỉ FROM thuộc về bạn trước khi cho phép bạn sử dụng nó).
# Thêm bản ghi SPF và DKIM để cho phép máy chủ email Vtiger cho miền của chúng tôi.
    Điều quan trọng là thêm địa chỉ IP Vtiger vào bản ghi SPF và DKIM của miền của bạn như được hướng dẫn bên dưới để cải thiện tốc độ gửi email.

Lưu ý! Tất cả các email hệ thống được gửi từ CRM sẽ được gửi qua máy chủ thư Vtiger (như <donotreply@crmalerts.vtiger.com> và <message@crmalerts.vtiger.com>) để đảm bảo phân phối đáng tin cậy, bất kể máy chủ thư đi(Outgoing sever) được định cấu hình.

**Cài đặt Máy chủ Thư (SMTP)**
Đối với tài khoản Gmail / Yahoo / Hotmail
***

Để định cấu hình cài đặt máy chủ Gmail, hãy làm theo các bước:

Trong menu thả xuống Loại máy chủ, hãy chọn Gmail
Tên máy chủ sẽ được chọn cho phù hợp
Nhập tên người dùng và mật khẩu của tài khoản Gmail của bạn
Chú thích! Chi tiết email của bạn được mã hóa.

Nhập địa chỉ Email; đây không phải là bắt buộc. Tất cả các email sẽ được gửi từ id email bạn đã chỉ định ở đây. Ví dụ: Nếu máy chủ thư đi của bạn là Gmail, id Gmail của bạn sẽ được sử dụng để gửi thư, tức là yourusername@gmail.com

Chú thích! Nếu email không được chỉ định, email sẽ được gửi qua id email của người dùng đăng nhập hiện tại.

Nhấp vào hộp kiểm để bật xác thực trước khi gửi email.

Để biết thêm thông tin, hãy truy cập Trợ giúp quản trị viên G Suite

Hãy làm theo các bước tương tự để thiết lập tài khoản Yahoo và Hotmail.

**Configure Vtiger Outgoing server with Exchange Server (or) Office 365?**
***

