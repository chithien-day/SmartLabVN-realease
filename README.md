# SmartLabVN — Phần mềm quản lý phòng máy

SmartLabVN giúp giáo viên quan sát, điều khiển và hỗ trợ các máy học sinh trong cùng mạng nội bộ (LAN / Wi-Fi), tương tự NetSupport School. Tác giả: Chí Thiện ([@chithien_day](https://github.com/chithien-day)).

Kho này chỉ chứa **bộ cài đã build sẵn**. Có hai bộ cài:

| File | Cài trên | Ghi chú |
|---|---|---|
| `SmartLabVN-GiaoVien-Setup-x.y.z.exe` | Máy giáo viên | Ứng dụng điều khiển; tự kiểm tra bản mới khi mở |
| `SmartLabVN-HocSinh-Setup-x.y.z.exe` | Từng máy học sinh | Chạy nền dưới dạng dịch vụ Windows; **không** tự cập nhật |

`latest.json` là thông tin phiên bản mới nhất mà app giáo viên đọc để báo cập nhật — không cần tải.

> **Luôn cài cùng một phiên bản cho máy giáo viên và máy học sinh.** Hai bên khác phiên bản giao thức sẽ không kết nối được với nhau (app giáo viên báo lỗi phiên bản).

---

## 1. Yêu cầu

- Windows 10 hoặc 11, bản 64-bit.
- Máy giáo viên và máy học sinh **cùng một mạng nội bộ** (cùng dải IP, cùng Wi-Fi / switch). Khác dải mạng (qua router) thì không tự tìm thấy nhau.
- Cài đặt cần **quyền Administrator**.
- Không cần cài thêm thư viện nào (đã nhúng sẵn), không cần Internet khi dùng trong lớp. Internet chỉ dùng để app giáo viên kiểm tra bản mới.
- Mạng: bộ cài tự mở tường lửa Windows cho chương trình (cổng TCP **47100** và tìm máy qua mDNS UDP **5353**). Nếu trường dùng tường lửa / phần mềm diệt virus khác, hãy cho phép `smartlab-agent.exe` và `smartlab-master.exe`.

## 2. Cài đặt

### 2.1. Máy học sinh (làm trước)

1. Chạy `SmartLabVN-HocSinh-Setup-x.y.z.exe` bằng tài khoản Administrator.
2. Ở trang **Mật khẩu phòng máy**, đặt một mật khẩu (ít nhất 6 ký tự) **dùng chung cho cả phòng**. Mật khẩu này dùng để:
   - ghép nối máy giáo viên với máy học sinh (mỗi máy giáo viên chỉ cần nhập một lần);
   - gỡ cài đặt / đổi mật khẩu trên máy học sinh.
3. Hoàn tất. Dịch vụ **SmartLabVN Agent** tự chạy và tự khởi động cùng Windows. Không có biểu tượng trên Desktop là bình thường; khi giáo viên kết nối, logo SmartLabVN nhỏ hiện ở mép màn hình.

**Cài hàng loạt (không hỏi gì)** — chỉ dùng trong script triển khai được bảo vệ:

```bat
SmartLabVN-HocSinh-Setup-x.y.z.exe /VERYSILENT /ROOMPASSWORD=matkhau_phong_may
```

Cài lại lên máy **đã có** mật khẩu phòng máy: không có `/ROOMPASSWORD` thì giữ mật khẩu cũ; muốn đổi phải kèm mật khẩu hiện tại `/OLDPASSWORD=matkhau_cu` (thiếu hoặc sai → giữ mật khẩu cũ). Cài có giao diện cũng vậy: muốn đổi phải nhập mật khẩu hiện tại.

> ⚠️ Mật khẩu ghi trong script / dòng lệnh có thể bị lộ (lịch sử lệnh, file `.bat`, log cài đặt). Không bật `/LOG` khi có `/ROOMPASSWORD`, xóa script sau khi dùng, đổi mật khẩu nếu nghi bị lộ.

### 2.2. Máy giáo viên

1. Chạy `SmartLabVN-GiaoVien-Setup-x.y.z.exe`, cài như phần mềm thường.
2. Mở **SmartLabVN Giáo viên**. Các máy học sinh trong mạng tự hiện trong lưới sau vài giây (bấm **Quét lại** hoặc **F5** nếu chưa thấy).
3. Lần đầu, dải vàng báo *"N máy chưa nhận máy giáo viên này — Ghép nối…"*: bấm, nhập **mật khẩu phòng máy** một lần. Các máy đã ghép sẽ nhận máy giáo viên này từ đó về sau (không lưu mật khẩu trên máy giáo viên).
4. Thêm máy giáo viên khác: cài lên máy đó và ghép nối bằng cùng mật khẩu phòng máy.

### 2.3. Cập nhật

- App giáo viên tự kiểm tra bản mới khi mở và hiện dải **"Có bản mới — Cập nhật"**. Bấm để tải và cài.
- **Máy học sinh không tự cập nhật**: tải bộ cài học sinh mới (link có trong hộp cập nhật của app giáo viên, hoặc trong kho này) và cài đè lên từng máy. Cài đè giữ nguyên mật khẩu phòng máy và các máy giáo viên đã ghép.
- Khi phiên bản giao thức thay đổi (ghi trong ghi chú phát hành), phải cập nhật **cả hai phía** thì mới kết nối được.

## 3. Đổi mật khẩu phòng máy

**Cách 1 — từ máy giáo viên (cả lớp cùng lúc):** *nút ⚙ Cài đặt (góc phải thanh công cụ) → Đổi mật khẩu phòng máy…* Áp cho máy đang chọn, hoặc cả lớp nếu không chọn máy nào. Có tùy chọn *"Gỡ quyền các máy giáo viên khác"* (mặc định tắt — chỉ bật khi muốn thu hồi quyền của máy giáo viên cũ).

**Cách 2 — ngay tại máy học sinh** (cần tài khoản Administrator):

1. Mở **Command Prompt** bằng *Run as administrator*.
2. Chạy:
   ```bat
   "C:\Program Files\SmartLabVN\HocSinh\smartlab-agent.exe" reset-password
   ```
3. Nhập **mật khẩu hiện tại**, rồi mật khẩu mới hai lần (khi gõ không hiện chữ là bình thường), chọn có xóa danh sách máy giáo viên hay không.

**Quên mật khẩu:**

```bat
"C:\Program Files\SmartLabVN\HocSinh\smartlab-agent.exe" reset-password --forgot
```

Không cần mật khẩu cũ nhưng **luôn xóa danh sách máy giáo viên** — mọi máy giáo viên phải ghép nối lại bằng mật khẩu mới. Không cần cài lại phần mềm.

## 4. Gỡ cài đặt

### Máy học sinh

- *Settings → Apps → SmartLabVN Học sinh → Uninstall* (cần quyền Administrator).
- Bộ gỡ **hỏi mật khẩu phòng máy** (tối đa 3 lần). Sai hoặc bấm Hủy thì không gỡ gì.
- Cuối quá trình gỡ, bạn được hỏi có xóa cả cấu hình (`C:\ProgramData\SmartLabVN`: mật khẩu phòng máy, danh sách máy giáo viên, nhật ký) không. Giữ lại thì cài lại không phải ghép nối lại.
- Gỡ hàng loạt: `"C:\Program Files\SmartLabVN\HocSinh\unins000.exe" /VERYSILENT /ROOMPASSWORD=matkhau` (thêm `/PURGE=1` để xóa cả cấu hình).
- Bộ gỡ tự xóa các chính sách chặn web / luật tường lửa mà SmartLabVN đã đặt.
- **Không bao giờ xóa** `Documents\SmartLabVN` (bài nhận / bài nộp của học sinh) — tự xóa nếu cần.

### Quên mật khẩu phòng máy nhưng cần gỡ máy học sinh

Giáo viên và học sinh đều quên mật khẩu vẫn gỡ được — chỉ cần **tài khoản Administrator** của máy học sinh (mật khẩu phòng máy chỉ là rào phụ, admin luôn vượt qua được). Làm trên máy học sinh:

**Cách 1 — đặt mật khẩu mới rồi gỡ (khuyên dùng):**
1. Mở **Command Prompt → Run as administrator**.
2. Chạy `"C:\Program Files\SmartLabVN\HocSinh\smartlab-agent.exe" reset-password --forgot` → nhập mật khẩu mới hai lần (không hỏi mật khẩu cũ; danh sách máy giáo viên đã ghép bị xóa).
3. *Settings → Apps → SmartLabVN Học sinh → Uninstall* → nhập mật khẩu mới.

**Cách 2 — bỏ hẳn mật khẩu rồi gỡ:**
1. Command Prompt (admin): `del "C:\ProgramData\SmartLabVN\room_password.txt"`
2. Gỡ trong *Settings → Apps*. Máy không còn mật khẩu phòng máy thì bộ gỡ chỉ cần quyền admin.

Giáo viên quên mật khẩu không ảnh hưởng gì (app giáo viên không lưu mật khẩu). Nếu quên luôn **mật khẩu Administrator của Windows** thì không gỡ được từ trong Windows — phải lấy lại quyền admin trước (khôi phục tài khoản Microsoft hoặc cài lại Windows).

### Máy giáo viên

- *Settings → Apps → SmartLabVN Giáo viên → Uninstall*. Được hỏi có xóa dữ liệu (`%APPDATA%\SmartLabVN`: danh sách máy, cài đặt) không. Không xóa `Documents\SmartLabVN` (bài đã thu, ảnh chụp, file xuất).

## 5. ⚠️ Cảnh báo quan trọng — đọc trước khi dùng trong lớp

1. **Tài khoản học sinh phải là Standard user (không phải Administrator).** Đây là lớp bảo vệ thật duy nhất: với tài khoản Administrator, học sinh (hay bất kỳ ai) luôn có thể dừng dịch vụ, xóa phần mềm, đổi file cấu hình — không mật khẩu nào chặn được. Mật khẩu gỡ cài đặt chỉ là rào phụ.
2. **Giám sát và quyền riêng tư.** Phần mềm cho phép xem màn hình, điều khiển, theo dõi nội dung gõ phím và lịch sử duyệt web của học sinh. Trước khi dùng:
   - thông báo cho học sinh và phụ huynh theo quy định của nhà trường và Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân;
   - chỉ bật theo dõi gõ phím / lịch sử web khi có mục đích dạy học rõ ràng, cho đúng máy cần;
   - dữ liệu theo dõi chỉ nằm trong bộ nhớ, chỉ ghi ra file khi giáo viên bấm *Xuất…* — hãy bảo quản và xóa khi hết nhu cầu.
   Học sinh luôn nhận thông báo *"Máy này có thể được giáo viên giám sát trong giờ học"* một lần mỗi lần đăng nhập, và **ô mật khẩu không bao giờ bị ghi lại**, kể cả ở chế độ "Quan sát kín".
3. **Mất bài chưa lưu.** Các lệnh *Tắt máy / Khởi động lại / Đăng xuất / Đóng ứng dụng* làm học sinh mất bài chưa lưu — app luôn hỏi xác nhận, hãy nhắc học sinh lưu bài trước.
4. **Chặn web không tuyệt đối.** Chặn web hoạt động với Chrome, Edge, Firefox; trình duyệt khác, VPN, proxy, địa chỉ IP trực tiếp có thể lách. Dùng *Danh sách cho phép ứng dụng* hoặc *Ngắt Internet* nếu cần chặn chặt. Firefox cần mở lại mới áp chính sách.
5. **Không bị kẹt.** Nếu máy giáo viên tắt / mất mạng: khóa màn hình, chặn chuột-phím, trình chiếu tự tắt sau tối đa 2 phút; chặn web / ngắt Internet tự gỡ sau 10 phút. Ctrl+Alt+Del luôn dùng được.
6. **Cảnh báo SmartScreen / diệt virus.** Bộ cài chưa có chữ ký số nên Windows có thể hiện *"Windows protected your PC"* → *More info → Run anyway*. Một số phần mềm diệt virus có thể cảnh báo vì chương trình chụp màn hình / theo dõi bàn phím (đúng chức năng) — chỉ tải bộ cài từ kho chính thức này.
7. **Bảo vệ mật khẩu phòng máy.** Ai biết mật khẩu đều ghép được máy giáo viên của mình vào lớp. Đổi mật khẩu khi có người rời đi hoặc nghi bị lộ; dùng mật khẩu dài (≥ 10 ký tự).

## 6. Xử lý sự cố

| Hiện tượng | Cách kiểm tra |
|---|---|
| App giáo viên không mở / mở rồi tắt | Xem `%APPDATA%\SmartLabVN\startup.log`. App tự thử lần lượt: GPU → OpenGL → vẽ bằng CPU; vẫn lỗi thì cập nhật driver card màn hình. |
| Không thấy máy học sinh | Cùng mạng chưa? Bấm **Quét lại / F5**. Wi-Fi chặn thiết bị nói chuyện với nhau ("AP isolation" / "client isolation") thì phải tắt ở bộ phát. |
| Máy hiện "Chưa ghép nối" | Bấm dải vàng → nhập mật khẩu phòng máy. Báo "bị khóa": đã nhập sai 5 lần, chờ hết thời gian khóa. |
| Lỗi "khác phiên bản giao thức" | Cập nhật bộ cài học sinh trên máy đó cho cùng phiên bản với máy giáo viên. |
| Máy học sinh có vấn đề | Command Prompt (admin): `"C:\Program Files\SmartLabVN\HocSinh\smartlab-agent.exe" diag` → mở báo cáo `C:\ProgramData\SmartLabVN\diag-report.txt` (trạng thái dịch vụ, mạng, chụp màn hình, nhật ký). Gửi file này khi cần hỗ trợ. |
| Gõ tiếng Việt khi điều khiển | Bật Unikey trên **máy học sinh**; máy giáo viên để bộ gõ nào cũng được. |

## 7. Giấy phép

Xem file [LICENSE](LICENSE).
