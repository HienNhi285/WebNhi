# Danh sách API và hướng dẫn sử dụng

## Danh sách API

Danh sách gồm **74 thao tác HTTP**, lấy từ [OpenAPI snapshot](docs/api/openapi.json) và [inventory](docs/api/endpoint-inventory.md) trong repo. Snapshot mô tả hợp đồng đã lưu, chưa phải kết quả kiểm tra server đang chạy.

Base URL local: `http://127.0.0.1:8000`. Các endpoint dưới đây đã có prefix `/api/v1`. Thay `{...}` bằng ID hoặc mã thực tế. Cột thao tác giữ tên trong OpenAPI để tiện tìm trên Swagger.

### Hệ thống và nội dung công khai
| Method | Endpoint | Thao tác (OpenAPI) |
|---|---|---|
| GET | `/api/v1/health` | Health |
| GET | `/api/v1/health/ready` | Ready |
| GET | `/api/v1/home/metrics` | Home Metrics |
| GET | `/api/v1/site-content/{content_key}` | Site Content |
| GET | `/api/v1/themes` | Active Theme |

### Xác thực và phiên đăng nhập
| Method | Endpoint | Thao tác (OpenAPI) |
|---|---|---|
| POST | `/api/v1/auth/activity` | Activity |
| POST | `/api/v1/auth/demo-login/{role}` | Demo Login |
| POST | `/api/v1/auth/login` | Login |
| POST | `/api/v1/auth/logout` | Logout |
| GET | `/api/v1/auth/me` | Me |
| POST | `/api/v1/auth/recover` | Recover |
| POST | `/api/v1/auth/register` | Register |

### Hoạt động và nộp đơn
| Method | Endpoint | Thao tác (OpenAPI) |
|---|---|---|
| GET | `/api/v1/activities` | Activities |
| POST | `/api/v1/activities/{activity_id}/apply` | Apply |
| GET | `/api/v1/activities/{identifier}` | Activity Detail |
| GET | `/api/v1/activities/filters` | Activity Filters |

### Hồ sơ, đơn cá nhân, chứng nhận và thông báo
| Method | Endpoint | Thao tác (OpenAPI) |
|---|---|---|
| GET | `/api/v1/certificates/{code}/pdf` | Download Certificate |
| GET | `/api/v1/certificates/verify/{code}` | Verify Certificate |
| GET | `/api/v1/me/applications` | My Applications |
| PATCH | `/api/v1/me/applications/{application_id}` | Update Application |
| DELETE | `/api/v1/me/applications/{application_id}` | Cancel Application |
| POST | `/api/v1/me/applications/{application_id}/cancel` | Cancel Application |
| POST | `/api/v1/me/avatar` | Upload Avatar |
| GET | `/api/v1/me/certificates` | My Certificates |
| GET | `/api/v1/me/notifications` | My Notifications |
| PATCH | `/api/v1/me/notifications/{notification_id}/read` | Mark Notification Read |
| POST | `/api/v1/me/notifications/read-all` | Mark All Notifications Read |
| GET | `/api/v1/me/profile` | My Profile |
| PATCH | `/api/v1/me/profile` | Update Profile |
| GET | `/api/v1/notifications` | Notifications |
| PATCH | `/api/v1/notifications/{notification_id}` | Update Notification |
| POST | `/api/v1/notifications/read-all` | Mark Notifications Read |
| GET | `/api/v1/notifications/summary` | Notification Summary |

### Ban tổ chức
| Method | Endpoint | Thao tác (OpenAPI) |
|---|---|---|
| GET | `/api/v1/organizer/activities` | Organizer Activities |
| POST | `/api/v1/organizer/activities` | Create Activity |
| DELETE | `/api/v1/organizer/activities/{activity_id}` | Delete Activity Draft |
| PUT | `/api/v1/organizer/activities/{activity_id}` | Save Activity Draft |
| GET | `/api/v1/organizer/activities/{activity_id}` | Get Activity Draft |
| POST | `/api/v1/organizer/activities/{activity_id}/banner` | Upload Activity Banner |
| GET | `/api/v1/organizer/applicants` | Organizer Applicants |
| POST | `/api/v1/organizer/applications/{application_id}/checkin` | Checkin Application |
| POST | `/api/v1/organizer/applications/{application_id}/review` | Review Application |
| GET | `/api/v1/organizer/export-csv` | Export Applicants |
| GET | `/api/v1/organizer/organization` | Organizer Organization |
| POST | `/api/v1/organizer/organization` | Register Organization |
| DELETE | `/api/v1/organizer/organization` | Withdraw Organization |
| PATCH | `/api/v1/organizer/organization` | Update Organization |
| POST | `/api/v1/organizer/organization/documents` | Upload Organization Document |

### Quản trị
| Method | Endpoint | Thao tác (OpenAPI) |
|---|---|---|
| POST | `/api/v1/admin/activities/{activity_id}/review` | Review Activity |
| GET | `/api/v1/admin/activities/pending` | Admin Pending Activities |
| GET | `/api/v1/admin/audit-logs` | Admin Audit Logs |
| GET | `/api/v1/admin/audit-logs/export` | Export Audit Logs |
| GET | `/api/v1/admin/metrics` | Admin Metrics |
| GET | `/api/v1/admin/organizations` | Admin Organizations |
| GET | `/api/v1/admin/organizations/{organization_id}/document-url` | Organization Document Url |
| POST | `/api/v1/admin/organizations/{organization_id}/review` | Review Organization |

### Module mở rộng (full)
| Method | Endpoint | Thao tác (OpenAPI) |
|---|---|---|
| GET | `/api/v1/admin/stories` | Admin Stories |
| DELETE | `/api/v1/admin/stories/{story_id}` | Admin Delete Story |
| GET | `/api/v1/admin/stories/stats` | Admin Stories Stats |
| GET | `/api/v1/admin/themes` | Admin Themes |
| POST | `/api/v1/admin/themes` | Create Theme |
| PUT | `/api/v1/admin/themes/{theme_id}` | Update Theme |
| PUT | `/api/v1/admin/themes/{theme_id}/activate` | Activate Theme |
| GET | `/api/v1/me/documents` | Profile Documents |
| POST | `/api/v1/me/documents` | Add Profile Document |
| GET | `/api/v1/me/documents/{document_id}/url` | Profile Document Url |
| GET | `/api/v1/me/favorites` | My Favorites |
| POST | `/api/v1/me/favorites` | Add Favorite |
| DELETE | `/api/v1/me/favorites/{activity_id}` | Remove Favorite |
| GET | `/api/v1/me/story-likes` | My Story Likes |
| GET | `/api/v1/stories` | Stories |
| POST | `/api/v1/stories` | Share Story |
| PUT | `/api/v1/stories/{story_id}/like` | Like Story |
| POST | `/api/v1/stories/upload-image` | Upload Story Image |

## Hướng dẫn sử dụng

### 1. Khởi chạy trên Windows

Bản repo hiện tại thiếu thư mục `backend/` và `frontend/`. Cần bổ sung đầy đủ mã nguồn trước khi chạy; file `start.bat` đang tham chiếu các thư mục này.

1. Cài Python và Node.js/npm.
2. Chuẩn bị Supabase có schema, Storage và tài khoản DB runtime `volunteerhub_api`; xem [thiết lập Supabase](supabase/README.md). Wizard không tự chạy migration hoặc seed.
3. Khi đã có đủ mã nguồn, mở PowerShell tại gốc dự án và chạy lần lượt:

```powershell
.\start.bat --setup-only
.\start.bat --check
.\start.bat --local-only
```

| Lệnh | Chức năng |
|---|---|
| `--setup-only` | Hướng dẫn cấu hình Supabase, lưu env sau khi kiểm tra thành công |
| `--check` | Kiểm tra cấu hình và dependency |
| `--local-only` | Chạy web/API trên máy |
| `.\start.bat` | Chạy web/API và mở Tailscale Funnel để chia sẻ web công khai |

Nhấn Ctrl+C trong cửa sổ chạy để dừng dịch vụ.

| File cấu hình | Giá trị chính |
|---|---|
| `backend/.env` | `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, `SUPABASE_DB_URL`, `APP_MODE` |
| `frontend/.env.local` | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `NEXT_PUBLIC_API_BASE_URL`, `NEXT_PUBLIC_APP_MODE` |

URL, publishable key và mode của hai phía phải khớp. Secret key và mật khẩu DB chỉ đặt ở backend. Xem [hướng dẫn local](docs/05-local-setup.md).

### 2. Địa chỉ truy cập

| Địa chỉ | Mục đích |
|---|---|
| [Web](http://127.0.0.1:3000) | Giao diện sử dụng |
| [Swagger UI](http://127.0.0.1:8000/docs) | Xem schema và thử API |
| [OpenAPI trực tiếp](http://127.0.0.1:8000/openapi.json) | Hợp đồng của backend đang chạy |
| `GET /api/v1/health` | Kiểm tra tiến trình API |
| `GET /api/v1/health/ready` | Kiểm tra sẵn sàng, có phụ thuộc DB |

### 3. Xác thực và phân quyền

Endpoint riêng yêu cầu header:

```http
Authorization: Bearer <access_token>
```

Dùng access token của người dùng đã đăng nhập. Supabase Publishable Key không thay thế token người dùng. Backend còn kiểm tra phiên, vai trò, quyền sở hữu tài nguyên và MFA admin theo cấu hình.

| Prefix | Phạm vi |
|---|---|
| `/me/` | Dữ liệu của người dùng hiện tại |
| `/organizer/` | Nghiệp vụ ban tổ chức |
| `/admin/` | Nghiệp vụ quản trị |

Theo tài liệu repo, `APP_MODE=simple` chặn 404 với stories, admin stories/themes, favorites, story-likes và documents dù vẫn xuất hiện trong OpenAPI. Chế độ full cần cấu hình đồng bộ `APP_MODE` và `NEXT_PUBLIC_APP_MODE`. Demo login phụ thuộc cấu hình và có thể bị tắt.

### 4. Gọi API bằng PowerShell

Thử endpoint công khai:

```powershell
$baseUrl = 'http://127.0.0.1:8000'
Invoke-RestMethod "$baseUrl/api/v1/health"
Invoke-RestMethod "$baseUrl/api/v1/activities?page=1&limit=6"
```

Danh sách hoạt động hỗ trợ `search`, `city`, `category`, `featured`, `time` (`7d` hoặc `30d`), `status`, `page` (từ 1) và `limit` (1–100, mặc định 12).

Đăng nhập bằng tài khoản đã đăng ký và xác minh theo cấu hình Supabase:

```powershell
$credential = Get-Credential -Message 'Email and password'
$body = @{
    email = $credential.UserName
    password = $credential.GetNetworkCredential().Password
} | ConvertTo-Json
$login = Invoke-RestMethod -Method Post -Uri "$baseUrl/api/v1/auth/login" -ContentType 'application/json' -Body $body
$headers = @{ Authorization = "Bearer $($login.access_token)" }
Invoke-RestMethod "$baseUrl/api/v1/auth/me" -Headers $headers
Invoke-RestMethod "$baseUrl/api/v1/me/applications" -Headers $headers
```

Ví dụ áp dụng khi đăng nhập bằng mật khẩu không yêu cầu CAPTCHA. Khi CAPTCHA được bật, sử dụng luồng giao diện và token CAPTCHA hợp lệ; schema `AuthLogin` hỗ trợ `gotrue_meta_security`.

Login trả dữ liệu provider với `access_token` ở cấp ngoài cùng. Không mặc định mọi endpoint đều trả envelope `success/data`: login/register dùng response provider, recover có thể trả `{}`.

### 5. Thử API trên Swagger

1. Mở [Swagger UI](http://127.0.0.1:8000/docs).
2. Chọn endpoint, bấm **Try it out**.
3. Điền path, query và body theo schema.
4. Với API riêng, truyền Bearer token qua **Authorize** nếu có, hoặc header Authorization trong client.
5. Bấm **Execute** để xem status và response.

Schema của backend đang chạy tại `/openapi.json` có thể khác snapshot trong repo.

### 6. Sử dụng Postman

1. Import [collection](docs/api/teacher.postman_collection.json) và [environment mẫu](docs/api/teacher.postman_environment.json).
2. Chọn environment, đặt `baseUrl` là `http://127.0.0.1:8000` hoặc URL backend được cấp, không thêm `/api/v1`.
3. Điền token tương ứng: `accessToken`, `volunteerToken`, `organizerToken`, `adminToken`.
4. Thay path/query bằng dữ liệu thật. Với upload, chọn file tại **Body → form-data**.
5. Collection mặc định bỏ qua POST/PUT/PATCH/DELETE và GET tải PDF. Để gửi riêng một request, đặt `allowRequest` đúng toàn bộ tên request, ví dụ `POST /api/v1/auth/login`, rồi bấm **Send**. Xóa biến sau khi dùng. Giữ nguyên placeholder như `{activity_id}` trong tên request.
6. Không chạy cả collection bằng Runner vì đây là danh sách hợp đồng, chưa phải chuỗi dữ liệu kiểm thử tự động.

Xem [hướng dẫn Postman chi tiết](docs/api/README.md).

### 7. Sử dụng theo vai trò

| Vai trò | Trình tự trên giao diện |
|---|---|
| Khách | Mở `/activities`, tìm và xem chi tiết hoạt động; xác minh mã tại `/certificates/verify` |
| Tình nguyện viên | Đăng ký/đăng nhập tại `/auth` → bổ sung `/profile` → chọn hoạt động và nộp đơn → theo dõi tại `/volunteer/dashboard` → xem `/certificates` sau khi được điểm danh |
| Ban tổ chức | Tạo hồ sơ tổ chức và chờ duyệt → tạo hoạt động tại `/organizer/create-event` → quản lý tại `/organizer/manage` → duyệt đơn và điểm danh |
| Quản trị viên | Đăng nhập tài khoản được cấp quyền, hoàn tất MFA nếu yêu cầu → mở `/admin/moderation` → duyệt tổ chức/hoạt động, xem số liệu và audit |

Payload duyệt, điều kiện hủy đơn, điểm danh và upload phải theo schema và điều kiện nghiệp vụ của endpoint. Xem [checklist theo vai trò](docs/08-teacher-api-checklist.md). Đăng ký tài khoản không tự cấp quyền admin.

### 8. Xử lý lỗi thường gặp

| Hiện tượng | Cách kiểm tra |
|---|---|
| Không mở được web hoặc Swagger | Kiểm tra đủ mã nguồn, dịch vụ đang chạy và đúng port |
| Readiness chưa thành công | Kiểm tra cấu hình DB, kết nối mạng và quyền runtime role |
| 401 | Token thiếu, hết hạn hoặc phiên không hợp lệ; đăng nhập lại |
| 403 | Kiểm tra vai trò, quyền sở hữu tài nguyên và yêu cầu MFA |
| 404 | ID/path không tồn tại hoặc module bị tắt trong simple |
| 409 | Trạng thái nghiệp vụ xung đột, chẳng hạn đăng ký trùng |
| 422 | Body/query sai kiểu hoặc thiếu trường; đối chiếu schema Swagger |
