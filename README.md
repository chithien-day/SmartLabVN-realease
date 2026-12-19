# SmartLabVN — Phần mềm quản lý phòng máy

SmartLabVN giúp giáo viên quan sát, điều khiển và hỗ trợ các máy học sinh trong cùng mạng nội bộ (LAN / Wi-Fi) của phòng máy. Phần mềm do Chí Thiện ([@chithien_day](https://github.com/chithien-day)) phát triển.

**Tính năng chính:**

- Xem màn hình cả lớp dạng lưới, phóng to một máy, điều khiển chuột / bàn phím (gõ được tiếng Việt).
- Trình chiếu màn hình giáo viên (hoặc của một học sinh) cho cả lớp.
- Khóa màn hình, tắt tiếng, đổi hình nền, tắt / khởi động lại / bật máy qua mạng.
- Chặn hoặc chỉ cho phép một số trang web / ứng dụng, chặn cài phần mềm lạ.
- Gửi / thu bài, tin nhắn, thăm dò ý kiến, học sinh giơ tay xin trợ giúp.
- Cập nhật máy học sinh từ máy giáo viên qua mạng nội bộ (bộ cài có chữ ký số).

Kho này chứa **bộ cài đã build sẵn**:

| File | Cài trên | Ghi chú |
|---|---|---|
| `SmartLabVN-GiaoVien-Setup-x.y.z.exe` | Máy giáo viên | Ứng dụng điều khiển; tự kiểm tra bản mới khi mở. Cần **key bản quyền** |
| `SmartLabVN-HocSinh-Setup-x.y.z.exe` | Từng máy học sinh | Chạy nền dưới dạng dịch vụ Windows. Không cần key |

`latest.json` là thông tin phiên bản mới nhất mà app giáo viên đọc để báo cập nhật — không cần tải.

> **Luôn dùng cùng một phiên bản cho máy giáo viên và máy học sinh.** Khác phiên bản thì hai bên không kết nối được (app giáo viên báo "Khác phiên bản — cần cập nhật").

---

## 1. Yêu cầu

- Windows 10 hoặc 11, bản 64-bit.
- Máy giáo viên và máy học sinh **cùng một mạng nội bộ** (cùng dải IP, cùng Wi-Fi / switch).
- Cài đặt cần **quyền Administrator**. **Tài khoản học sinh dùng hằng ngày phải là tài khoản thường (Standard user)**, không phải Administrator.
- Không cần cài thêm thư viện, không cần Internet khi dùng trong lớp. Internet chỉ dùng để app giáo viên kiểm tra bản mới.
- Bộ cài tự mở tường lửa Windows cho chương trình (cổng TCP **47100–47101**, tìm máy qua mDNS UDP **5353**). Nếu trường dùng tường lửa / phần mềm diệt virus khác, hãy cho phép `smartlab-agent.exe` và `smartlab-master.exe`.

## 2. Cài đặt

### 2.1. Máy học sinh (làm trước)

1. Chạy `SmartLabVN-HocSinh-Setup-x.y.z.exe` bằng tài khoản Administrator.
2. Ở trang **Mật khẩu phòng máy**, đặt một mật khẩu (ít nhất 6 ký tự) **dùng chung cho cả phòng**. Mật khẩu này dùng để ghép nối máy giáo viên với máy học sinh. Hãy giữ kín, dùng mật khẩu dài (≥ 10 ký tự).
3. Hoàn tất. Phần mềm tự chạy cùng Windows. Không có biểu tượng trên Desktop là bình thường; logo SmartLabVN nhỏ hiện ở mép màn hình.

### 2.2. Máy giáo viên

1. Chạy `SmartLabVN-GiaoVien-Setup-x.y.z.exe`, cài như phần mềm thường.
2. Mở **SmartLabVN Giáo viên**. Lần đầu, hộp **Bản quyền** tự hiện: làm theo mục 4 để nhập key.
3. Các máy học sinh trong mạng tự hiện trong lưới sau vài giây (bấm **Quét lại** hoặc **F5** nếu chưa thấy).
4. Lần đầu, dải vàng báo *"N máy chưa nhận máy giáo viên này — Ghép nối…"*: bấm, nhập **mật khẩu phòng máy** một lần. Máy giáo viên không lưu mật khẩu này.

### 2.3. Cập nhật

- App giáo viên tự kiểm tra bản mới khi mở và hiện dải **"Có bản mới — Cập nhật"**. Bấm để tải và cài.
- **Máy học sinh**: sau khi cập nhật máy giáo viên, bấm nút **Cài đặt ⚙ → Cập nhật máy học sinh…** để gửi bản mới qua mạng nội bộ. Máy học sinh chỉ nhận bộ cài có chữ ký số của SmartLabVN và không bao giờ tự cập nhật.

## 3. Sử dụng nhanh

- **Chọn máy rồi bấm lệnh.** Không chọn máy nào nghĩa là lệnh áp cho cả lớp. Giữ Ctrl để chọn nhiều máy, kéo chuột để quét chọn.
- **Nhấp đúp một ô máy** để xem lớn và điều khiển.
- Thanh công cụ phía trên chia theo nhóm: Xem, Trình chiếu, Khóa, Web / Ứng dụng, Gửi / Thu bài, Tin nhắn…; di chuột lên nút để xem mô tả.
- Dải phía trên lưới cho biết chế độ đang bật (khóa, chặn web…) và có nút **Tắt** cho từng chế độ.
- Học sinh giơ tay: ô máy hiện bàn tay, bấm vào để xem lời nhắn.
- **Cài đặt ⚙**: đổi mật khẩu phòng máy, cập nhật máy học sinh, bản quyền, giao diện.

## 4. Bản quyền

SmartLabVN là **phần mềm thương mại**. © 2026 Chí Thiện. Bảo lưu mọi quyền.

- **Máy học sinh cài tự do**, không cần key. **Key gắn với máy giáo viên** và ghi số máy học sinh tối đa được quản lý cùng lúc.
- Hai loại key:
  - **Thuê bao**: dùng tới ngày hết hạn ghi trong key. App báo trước 30 ngày; quá hạn còn 14 ngày ân hạn rồi mới ngừng.
  - **Bán đứt**: dùng không thời hạn với các bản phát hành **trước** ngày hết hạn cập nhật ghi trong key. App không cho cài bản mới hơn hạn đó.
- **Nhập key**:
  1. Mở app giáo viên → **Bản quyền** (bấm dòng bản quyền ở thanh trạng thái dưới cùng, hoặc **Cài đặt ⚙ → Bản quyền…**).
  2. Bấm **Sao chép mã máy**, gửi mã đó cho nhà cung cấp.
  3. Dán key nhận được (chuỗi bắt đầu bằng `SLVN1-`) vào ô, bấm **Lưu key**.
- Key chỉ dùng được trên đúng máy giáo viên đã gửi mã máy. Đổi / cài lại máy giáo viên thì cần key mới — liên hệ nhà cung cấp.
- Giữ **ngày giờ Windows đúng** trên mọi máy. Đồng hồ sai nhiều ngày có thể làm key báo hết hạn.
- Quá số máy trong key: các máy thừa hiện "Vượt số máy bản quyền" và không nhận lệnh. Bỏ bớt máy khỏi danh sách hoặc nâng gói.

Điều khoản sử dụng đầy đủ: xem file [LICENSE](LICENSE).

## 5. Giám sát và quyền riêng tư

Phần mềm cho phép xem màn hình, điều khiển, theo dõi nội dung gõ phím và lịch sử duyệt web của học sinh. Nhà trường cần:

- thông báo cho học sinh và phụ huynh theo quy định của trường và Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân;
- chỉ bật theo dõi gõ phím / lịch sử web khi có mục đích dạy học rõ ràng;
- bảo quản và xóa các file đã xuất khi hết nhu cầu.

Học sinh luôn nhận thông báo *"Máy này có thể được giáo viên giám sát trong giờ học"* mỗi lần đăng nhập, và **ô mật khẩu không bao giờ bị ghi lại**.

Các lệnh *Tắt máy / Khởi động lại / Đăng xuất / Đóng ứng dụng* làm học sinh mất bài chưa lưu — app luôn hỏi xác nhận.

## 6. Hỗ trợ

| Hiện tượng | Cách xử lý |
|---|---|
| Windows báo *"Windows protected your PC"* khi cài | Bộ cài chưa có chữ ký Authenticode: *More info → Run anyway*. Chỉ tải bộ cài từ kho chính thức này. |
| App giáo viên không mở / mở rồi tắt | Cập nhật driver card màn hình. Nhật ký ở `%APPDATA%\SmartLabVN\startup.log`. |
| Không thấy máy học sinh | Kiểm tra cùng mạng, bấm **Quét lại / F5**. Wi-Fi bật "AP isolation / client isolation" thì phải tắt ở bộ phát. |
| Máy hiện "Chưa ghép nối" | Bấm dải vàng → nhập mật khẩu phòng máy. |
| Máy hiện "Khác phiên bản — cần cập nhật" | **Cài đặt ⚙ → Cập nhật máy học sinh…** |
| Máy hiện "Chưa có bản quyền" / "Máy HS từ chối bản quyền" | Mở **Bản quyền** kiểm tra key và ngày giờ trên máy. |

Các việc khác (đổi máy, gỡ phần mềm, đặt lại mật khẩu phòng máy…): liên hệ đội cài đặt / nhà cung cấp.
