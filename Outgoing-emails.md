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
Đi qua các bước sau để định cấu hình máy chủ Thư đi với tài khoản Exchange hoặc Office 365.

Trước khi định cấu hình, chúng tôi cần biết một số chi tiết về máy chủ SMTP Exchange hoặc Office365 của bạn từ quản trị viên của bạn.

1) Cổng SMTP của máy chủ
2) Tên máy chủ SMTP
3) Phương thức mã hóa (ssl / tls)
-> Các phương thức mã hóa mặc định cho Exchange hoặc Office365 là TLS

Bây giờ, trong cài đặt Máy chủ thư đi.

Chọn Kiểu máy chủ là Office 365 từ trình đơn thả xuống.
Nhập trường Tên máy chủ là EncryptionMethod: // Tên máy chủ SMTP: Cổng SMTP
(Ví dụ: - tls: //smtp.office365.com: 587 (hoặc) tls: //smtp.exchange.com: 587)
Nhập tên người dùng, mật khẩu và email từ
Bật hộp kiểm Yêu cầu xác thực
Nhấp vào lưu
Lưu ý !: Đối với tài khoản Office365 Từ Email là bắt buộc và phải giống với Tên người dùng, vì Microsoft sẽ không cho phép gửi email có địa chỉ email khác. Vtiger gửi một email thử nghiệm trong khi định cấu hình, vì vậy nếu Từ email và Tên người dùng khác nhau, việc gửi email sẽ không thành công.
**Đối với các tài khoản khác.**
Nếu bạn đang sử dụng bất kỳ tài khoản thư nào khác không được liệt kê trong Vtiger, hãy làm theo các bước dưới đây:

Trong Server Type drop-down menu, chọn Others
Nhập Tên Máy chủ, Tên người dùng và Mật khẩu của tài khoản của bạn
Chỉ định địa chỉ From Email. Tất cả các email sẽ được gửi từ id email bạn đã chỉ định ở đây. Ví dụ: Nếu máy chủ thư đi của bạn là Rediffmail, id Gmail của bạn sẽ được sử dụng để gửi thư, tức là yourusername@rediffmail.com
Nhấp vào hộp kiểm để bật xác thực trước khi gửi email.
Nếu máy chủ email của bạn cho phép ghi đè địa chỉ FROM, vui lòng bật hộp kiểm này. Nó sẽ cho phép người dùng chọn địa chỉ TỪ khi gửi email quảng cáo đến khách hàng của bạn.
Bạn có thể xem danh sách email chưa được xác minh trong trang Cài đặt email.

**Email Tracking(Theo dõi email)**
Quản lý Khách hàng tiềm năng và Danh sách liên hệ của bạn với cuối cùng theo dõi tương tác email một-một của họ bằng cách bật hộp kiểm Theo dõi email.

Chú thích! Email được gửi từ Chiến dịch email luôn được theo dõi theo mặc định và không phụ thuộc vào cài đặt này.
**Reply-To Address(Địa chỉ trả lời)**
Configure your Reply-To emails for Cases and Ad-hoc emails. Choose any one of the three options mentioned below for Reply-To email:

* User’s Primary Email address - The primary email configured in My Preferences.
* User’s Primary Group Email - The email address of the primary group configured in My Preferences.
* Outgoing email address - The email address configured in Mail Server Settings (SMTP).
* Helpdesk Email/Other - Enter the Reply-To email id and the name to which customer will send a reply.
**Email Verification(Email xác thực)**
Xác minh email là một dịch vụ giúp bạn dọn sạch danh sách email bằng cách xác thực địa chỉ email để cải thiện khả năng phân phối.

Trong Vtiger, ngăn chặn email giả mạo và tránh các email đích trong thư mục spam bằng cách xác minh tất cả các địa chỉ email được thêm vào trong cá thể của bạn.

Xác minh địa chỉ email được thêm vào tên người dùng, email chính của người dùng và từ các trường email trả lời email cài đặt(Email settings).
Địa chỉ email được sử dụng trong nhiều lĩnh vực cần xác minh một lần từ bất kỳ khu vực nào.

Quản trị viên có thể gửi liên kết xác minh đến địa chỉ email được thêm vào từ trường và các trường trả lời bằng cách nhấp vào biểu tượng cảnh báo.
Nếu bạn sở hữu địa chỉ email, hãy mở email xác minh và nhấp vào Có, tôi sở hữu nút myemailaddres@domain.com.

Hãy nhớ!
1. Mỗi địa chỉ email từ và trả lời được thêm vào trong CRM cần xác minh để gửi email.
2. Để gửi email, việc xác minh tất cả các email được thêm vào trong cấu hình cài đặt Email là phải.
3. Bạn không thể lưu cài đặt email mà không cần xác minh tất cả địa chỉ email.
4. Bạn cũng có thể gửi email xác minh đến và trả lời các địa chỉ từ việc soạn email và cửa sổ gửi email của luồng công việc.