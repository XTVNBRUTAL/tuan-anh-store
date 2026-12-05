# TA-STORE-VN V45.3 — deploy GitHub `main` lên Railway

Tài liệu này dành cho bản full-stack có backend Node.js. **Không dùng GitHub Pages**: GitHub Pages chỉ host file tĩnh, không chạy API đăng nhập Admin, lưu key hoặc endpoint `/api/verify`.

## 1. Đưa source lên GitHub

1. Tạo một repository **Private** trên GitHub.
2. Giải nén ZIP. Mở thư mục `TuanAnhStore_V45_Railway`.
3. Đưa **toàn bộ nội dung bên trong** thư mục này lên thư mục gốc repository. Sau khi upload, `Dockerfile`, `railway.json`, `server.js`, `app.js` và `index.html` phải nằm ngay ở root, không nằm sâu thêm một thư mục.
4. Đặt branch chính là `main` và push source lên branch đó.

Có thể dùng Git trong terminal tại thư mục source:

```bash
git init -b main
git add .
git commit -m "Deploy TA-STORE-VN V45.3"
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

Thay `USERNAME/REPOSITORY` bằng repository của bạn. Không đưa `.env`, `config.json`, `data/store.json`, API token hoặc mật khẩu thật vào GitHub. `.gitignore` đã bỏ qua dữ liệu riêng và `.env`.

## 2. Kết nối Railway với branch `main`

1. Đăng nhập Railway và chọn **New Project → Deploy from GitHub Repo**.
2. Kết nối GitHub nếu Railway yêu cầu, sau đó chọn repository vừa tạo.
3. Chọn branch `main`. Railway sẽ phát hiện `Dockerfile` ở root và build bằng Docker.
4. Mở service vừa tạo. Trong Settings/Source, kiểm tra đúng repository và branch `main`; bật Automatic Deployments cho branch này nếu đang tắt.

Sau đó mỗi lần bạn `git push origin main`, Railway sẽ tạo deployment mới tự động.

## 3. Tạo Volume để giữ dữ liệu

Trong service Railway, tạo một **Volume** và đặt Mount Path chính xác là:

```text
/persist
```

Ứng dụng lưu `config.json`, database key, nhật ký hoạt động và Cloudflare token bên dưới `/persist`. Không bỏ bước này, nếu không dữ liệu nằm trong filesystem tạm của container và có thể mất khi deploy lại.

## 4. Thêm Variables

Trong tab **Variables**, tạo các biến sau:

```env
NODE_ENV=production
TA_STORE_HOST=0.0.0.0
TA_STORE_DATA_DIR=/persist/data
TA_STORE_CONFIG_FILE=/persist/config.json
TA_STORE_ADMIN_USERNAME=ADMIN
TA_STORE_ADMIN_PASSWORD=THAY_BANG_MAT_KHAU_RIENG_DAI_TU_16_KY_TU
```

- Tự tạo một mật khẩu riêng, dài tối thiểu 10 ký tự; nên dùng 16–24 ký tự trở lên.
- Không dùng mật khẩu ví dụ trong tài liệu và không gửi mật khẩu qua chat.
- Khi thay `TA_STORE_ADMIN_PASSWORD` ở Railway Variables, backend sẽ cập nhật hash Admin kể cả khi `/persist/config.json` đã tồn tại. Mật khẩu thô không được ghi vào config hoặc log.
- Không tự đặt `PORT`: Railway cấp `PORT` cho container; backend đã đọc biến này.

Bấm Deploy/Redeploy sau khi thêm variables.

## 5. Tạo link HTTPS và đăng nhập

1. Chờ deployment ở trạng thái **Healthy/Success**.
2. Mở service → **Settings → Networking → Public Networking → Generate Domain**.
3. Mở đường dẫn health-check theo domain Railway:

```text
https://TEN-APP.up.railway.app/api/health
```

Kết quả cần có `"ok":true` và version `public-web-v45-interactive-fix`.
4. Mở domain gốc `https://TEN-APP.up.railway.app/`. Bấm mục quản trị để hiện form đăng nhập.
5. Đăng nhập bằng username `ADMIN` và mật khẩu bạn đã tự nhập ở `TA_STORE_ADMIN_PASSWORD`.

Đây là URL website + Admin backend trên cùng một service. Không đăng nhập quản trị qua link `github.io`.

## 6. Đưa URL vào ứng dụng/game của bạn

API xác thực license công khai là:

```text
POST https://TEN-APP.up.railway.app/api/verify
Content-Type: application/json
```

Body mẫu:

```json
{
  "key": "TAS-YOUR-KEY",
  "deviceId": "DEVICE-001",
  "application": "TA-STORE-VN"
}
```

Trong client/game chỉ dùng URL `/api/verify` cùng license key của client. **Không nhúng mật khẩu Admin, session cookie hoặc Cloudflare API token vào client/game.**

## 7. Kiểm tra khi có lỗi

- `502 / Application failed to respond`: kiểm tra Docker build/deploy logs; xác nhận `TA_STORE_HOST=0.0.0.0` và backend đang đọc `PORT` do Railway cấp.
- Service restart ngay khi khởi động: kiểm tra đủ `NODE_ENV=production` và `TA_STORE_ADMIN_PASSWORD` dài ít nhất 10 ký tự.
- `/api/health` trả 200 nhưng login báo sai: xác nhận service Variables đang chứa đúng `TA_STORE_ADMIN_USERNAME` và `TA_STORE_ADMIN_PASSWORD`; redeploy sau khi chỉnh. Environment variables được đồng bộ vào hash Admin ở lần khởi động.
- Dữ liệu không giữ sau deploy: xác nhận Volume mount đúng `/persist` và các biến `TA_STORE_DATA_DIR`, `TA_STORE_CONFIG_FILE` đúng như mục 4.
- Chỉ chạy **một replica** cho service này vì database file và session Admin hiện được quản lý trong một tiến trình Node.

Railway là hosting chạy service; GitHub lưu source và kích hoạt deploy. GitHub không tự tạo URL chạy backend cho project này.
