# 🔐 HƯỚNG DẪN PHÂN QUYỀN — Future Makers
### Dành cho người quản trị (không cần biết lập trình)

---

## 📋 Tổng Quan Hệ Thống Phân Quyền

Sản phẩm Future Makers có **2 vai trò người dùng**:

| Vai trò | Truy cập được | Không truy cập được |
|---------|--------------|-------------------|
| **🧑‍💼 Admin** | Dashboard Pipeline, Analytics, Quản lý ứng viên, Export Data | — |
| **👤 Ứng viên** | Candidate Portal, Gamification (bài test DNA) | Dashboard Admin bị khóa bằng mã PIN |

---

## 🔑 Cách Đăng Nhập Admin

1. Mở trình duyệt, vào trang Admin: `index.html`
2. Màn hình khóa sẽ hiện ra với ô nhập **Mã PIN**
3. Nhập mã PIN: **`2026`** → nhấn **Đăng Nhập**
4. Dashboard Pipeline sẽ hiện ra đầy đủ
5. Phiên đăng nhập giữ **8 tiếng** — sau đó cần nhập lại PIN

> 💡 **Mẹo:** Khi đã đăng nhập Admin, vào trang Candidate sẽ thấy thêm link **"Về Trang Admin"** để quay lại nhanh.

---

## 🔄 Cách Đổi Mã PIN Admin

> ⚠️ **Quan trọng:** Đổi PIN trước khi đưa sản phẩm cho người khác xem hoặc deploy lên mạng.

### Cách làm (3 bước đơn giản):

1. Mở thư mục `future-makers` → mở thư mục `js`
2. Tìm file tên **`auth.js`** → Click phải → chọn **"Open with" → Notepad** (hoặc bất kỳ trình soạn thảo nào)
3. Ở **dòng thứ 7**, bạn sẽ thấy:

```
    adminPIN: '2026',
```

4. Thay `2026` bằng mã PIN mới của bạn. Ví dụ muốn đổi thành `GHN@2026`:

```
    adminPIN: 'GHN@2026',
```

5. Lưu file (Ctrl + S) → **Xong!**

> ⚠️ **Lưu ý:** Không xóa dấu nháy đơn `' '` bao quanh mã PIN. PIN có thể chứa chữ, số, ký tự đặc biệt.

---

## 👤 Cách Gửi Link Cho Ứng Viên

Khi gửi link cho ứng viên làm bài test, hãy gửi theo format sau:

```
candidate.html?email=EMAIL_CUA_UNG_VIEN
```

### Ví dụ cụ thể:

| Ứng viên | Link gửi cho họ |
|----------|----------------|
| Nguyễn Văn A | `candidate.html?email=nva@gmail.com` |
| Trần Thị B | `candidate.html?email=ttb@gmail.com` |

**Lợi ích:** Trang sẽ tự động hiển thị tên ứng viên ở đầu trang, tạo cảm giác cá nhân hóa.

> 💡 Nếu deploy trên Netlify, link đầy đủ sẽ là: `https://ten-trang.netlify.app/candidate.html?email=nva@gmail.com`

---

## 🔒 Những Gì Ứng Viên KHÔNG Thể Làm

✅ **An toàn — Ứng viên chỉ thấy:**
- Trang giới thiệu chương trình (Candidate Portal)
- Bài test Gamification (Chiến Trường Giả Lập)
- Chatbot hỗ trợ

❌ **Bị chặn — Ứng viên KHÔNG thể:**
- Xem Dashboard Pipeline của Admin (bị khóa bằng PIN)
- Thấy link "Về Trang Admin" (bị ẩn hoàn toàn)
- Sửa kết quả bài test (đã mã hóa trong localStorage)

---

## 🚪 Cách Đăng Xuất Admin

1. Trên Dashboard Admin, góc phải trên cùng có nút **"Đăng xuất"**
2. Click vào → Phiên đăng nhập bị xóa → Màn hình khóa PIN hiện lại
3. Ứng viên hoặc người khác dùng máy sẽ không vào được Admin

---

## ❓ Câu Hỏi Thường Gặp

**Q: Quên mã PIN thì sao?**
A: Mở file `js/auth.js` bằng Notepad, xem dòng 7 để biết PIN hiện tại.

**Q: Tôi muốn nhiều tài khoản admin với PIN khác nhau?**
A: Phiên bản hiện tại chỉ hỗ trợ 1 mã PIN chung cho tất cả admin. Nếu cần nhiều tài khoản, sẽ cần nâng cấp lên hệ thống backend.

**Q: Ứng viên có thể inspect code để thấy PIN không?**
A: Có thể, vì PIN nằm trong file JS. Tuy nhiên, với mục đích prototype/demo, mức bảo mật này đủ dùng. Khi đưa lên production, PIN nên được chuyển sang server-side.

**Q: Phiên đăng nhập kéo dài bao lâu?**
A: 8 tiếng. Sau đó tự động đăng xuất, cần nhập PIN lại.
