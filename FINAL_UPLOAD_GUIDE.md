# 🎯 UPLOAD LÊN GITHUB - HƯỚNG DẪN CHI TIẾT

## ✅ ĐÃ HOÀN TẤT:

1. ✅ Sửa file `index.html` - Đã clean
2. ✅ Xóa file trùng lặp - Cấu trúc đúng
3. ✅ Build thành công - Không có lỗi
4. ✅ Thêm file `.nojekyll` - Tránh lỗi GitHub Pages
5. ✅ Test local OK - Preview server chạy tốt

## 📤 CÁCH UPLOAD (CHỌN 1 TRONG 2):

---

## 🔷 OPTION 1: GITHUB DESKTOP (KHUYẾN NGHỊ - KHÔNG CẦN GIT)

### Bước 1: Tải và cài đặt
1. Vào: https://desktop.github.com/
2. Tải "Download for Windows"
3. Cài đặt và đăng nhập tài khoản GitHub của bạn

### Bước 2: Thêm project
1. Mở GitHub Desktop
2. Click **File** → **Add Local Repository**
3. Click **Choose...** và chọn folder:
   ```
   C:\Users\Longngn\Downloads\arduino-learning-hub
   ```
4. Click **Add Repository**

   **Nếu báo lỗi "not a Git repository":**
   - Click **Create a repository** thay vì Add
   - Name: `arduino-learning-hub`
   - Bỏ tích "Initialize with README"
   - Click **Create Repository**

### Bước 3: Commit changes
1. Trong GitHub Desktop, bạn sẽ thấy danh sách files bên trái
2. Ở ô **Summary** (góc dưới bên trái), gõ:
   ```
   Fix blank page - clean structure
   ```
3. Click nút xanh **Commit to main** (hoặc **Commit to master**)

### Bước 4: Publish lên GitHub
1. Click nút **Publish repository** ở góc trên
2. Trong popup:
   - Name: `arduino-learning-hub`
   - Description: Arduino Learning Hub - Interactive Course
   - **Bỏ tích** "Keep this code private" (nếu muốn public)
3. Click **Publish Repository**

### Bước 5: Cấu hình GitHub Pages
1. Mở browser, vào: https://github.com/longngn204/arduino-learning-hub
2. Click tab **Settings** (góc trên)
3. Click **Pages** (menu bên trái)
4. Trong phần **Build and deployment**:
   - **Source**: Chọn **GitHub Actions** (QUAN TRỌNG!)
5. Không cần click Save gì cả

### Bước 6: Xem tiến trình deploy
1. Vào tab **Actions** (góc trên repository)
2. Bạn sẽ thấy workflow "Deploy to GitHub Pages" đang chạy
3. Đợi đến khi có dấu ✅ màu xanh (khoảng 1-2 phút)
4. Website sẽ sẵn sàng tại:
   ```
   https://longngn204.github.io/arduino-learning-hub/
   ```

---

## 🔷 OPTION 2: DÙNG GIT (NẾU ĐÃ CÀI GIT)

Mở terminal mới trong VS Code và chạy:

```powershell
# Khởi tạo git (nếu chưa có)
git init

# Thêm tất cả files
git add .

# Commit
git commit -m "Fix blank page - clean structure"

# Tạo nhánh main
git branch -M main

# Kết nối với GitHub
git remote add origin https://github.com/longngn204/arduino-learning-hub.git

# Push lên GitHub
git push -u origin main
```

Sau đó làm theo Bước 5 và 6 ở trên.

---

## 🎉 SAU KHI DEPLOY XONG:

### Kiểm tra website:
1. Vào: https://longngn204.github.io/arduino-learning-hub/
2. Nếu vẫn trắng:
   - Đợi thêm 2-3 phút
   - Nhấn **Ctrl + Shift + R** (hard refresh)
   - Thử chế độ ẩn danh: **Ctrl + Shift + N**
   - Xóa cache: **Ctrl + Shift + Delete**

### Các lần sau khi sửa code:
1. Mở GitHub Desktop
2. Commit changes (gõ message)
3. Click **Push origin**
4. GitHub tự động deploy trong vài phút!

---

## 🆘 NẾU GẶP VẤN ĐỀ:

1. **Không thấy tab Actions trong GitHub**:
   - Vào Settings > Actions > General
   - Chọn "Allow all actions and reusable workflows"

2. **Deploy failed**:
   - Vào Settings > Pages
   - Đảm bảo Source = "GitHub Actions"

3. **404 Not Found**:
   - Kiểm tra URL có `/arduino-learning-hub/` ở cuối
   - Đợi 5-10 phút sau deploy

4. **Vẫn trắng**:
   - Mở Developer Tools (F12)
   - Tab Console xem lỗi gì
   - Screenshot gửi lại để tôi hỗ trợ

---

## 📱 LIÊN HỆ:

Nếu vẫn gặp khó khăn, screenshot màn hình GitHub Desktop hoặc lỗi gửi lại nhé!

**Good luck! 🚀**
