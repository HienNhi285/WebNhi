# Danh s�ch API v� hu?ng d?n s? d?ng

### Ngu?n danh s�ch v� d?a ch? truy c?p

Danh s�ch du?i d�y g?m **74 thao t�c HTTP**, d?i chi?u t? [OpenAPI snapshot](docs/api/openapi.json) v� [inventory](docs/api/endpoint-inventory.md) trong repo. D�y l� h?p d?ng da luu, chua ph?i k?t qu? ki?m tra server dang ch?y. B?n checkout hi?n t?i kh�ng c� thu m?c `backend/` v� `frontend/`, n�n chua th? d?i chi?u handler ho?c kh?i ch?y ?ng d?ng t? ri�ng b? file n�y.

| D?a ch? khi ch?y local | M?c d�ch |
|---|---|
| [Web](http://127.0.0.1:3000) | Giao di?n s? d?ng |
| [Swagger UI](http://127.0.0.1:8000/docs) | Xem schema v� th? API |
| [OpenAPI tr?c ti?p](http://127.0.0.1:8000/openapi.json) | H?p d?ng c?a backend dang ch?y |
| `GET /api/v1/health` | Ki?m tra ti?n tr�nh API |
| `GET /api/v1/health/ready` | Ki?m tra s?n s�ng, c� ph? thu?c DB |

Base URL local l� `http://127.0.0.1:8000`. C�c path b�n du?i da ch?a prefix `/api/v1`; thay tham s? `{...}` b?ng ID ho?c ma th?c t?. C?t m� t? gi? t�n thao t�c trong OpenAPI d? ti?n t�m tr�n Swagger. C�c nh�m l� c�ch ph�n lo?i ch?c nang, kh�ng thay cho ki?m tra quy?n.

## Danh s�ch API
#### H? th?ng v� n?i dung c�ng khai

| Method | Endpoint | Thao t�c (OpenAPI) |
|---|---|---|
| GET | `/api/v1/health` | Health |
| GET | `/api/v1/health/ready` | Ready |
| GET | `/api/v1/home/metrics` | Home Metrics |
| GET | `/api/v1/site-content/{content_key}` | Site Content |
| GET | `/api/v1/themes` | Active Theme |

#### X�c th?c v� phi�n dang nh?p

| Method | Endpoint | Thao t�c (OpenAPI) |
|---|---|---|
| POST | `/api/v1/auth/activity` | Activity |
| POST | `/api/v1/auth/demo-login/{role}` | Demo Login |
| POST | `/api/v1/auth/login` | Login |
| POST | `/api/v1/auth/logout` | Logout |
| GET | `/api/v1/auth/me` | Me |
| POST | `/api/v1/auth/recover` | Recover |
| POST | `/api/v1/auth/register` | Register |

#### Ho?t d?ng v� n?p don

| Method | Endpoint | Thao t�c (OpenAPI) |
|---|---|---|
| GET | `/api/v1/activities` | Activities |
| POST | `/api/v1/activities/{activity_id}/apply` | Apply |
| GET | `/api/v1/activities/{identifier}` | Activity Detail |
| GET | `/api/v1/activities/filters` | Activity Filters |

#### H? so, don c� nh�n, ch?ng nh?n v� th�ng b�o

| Method | Endpoint | Thao t�c (OpenAPI) |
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

#### Ban t? ch?c

| Method | Endpoint | Thao t�c (OpenAPI) |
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

#### Qu?n tr?

| Method | Endpoint | Thao t�c (OpenAPI) |
|---|---|---|
| POST | `/api/v1/admin/activities/{activity_id}/review` | Review Activity |
| GET | `/api/v1/admin/activities/pending` | Admin Pending Activities |
| GET | `/api/v1/admin/audit-logs` | Admin Audit Logs |
| GET | `/api/v1/admin/audit-logs/export` | Export Audit Logs |
| GET | `/api/v1/admin/metrics` | Admin Metrics |
| GET | `/api/v1/admin/organizations` | Admin Organizations |
| GET | `/api/v1/admin/organizations/{organization_id}/document-url` | Organization Document Url |
| POST | `/api/v1/admin/organizations/{organization_id}/review` | Review Organization |

#### Module m? r?ng (full)

| Method | Endpoint | Thao t�c (OpenAPI) |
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

### Quy?n truy c?p v� ch? d? ?ng d?ng

API ri�ng y�u c?u header:

```http
Authorization: Bearer <access_token>
```

D�ng access token c?a ngu?i d�ng da dang nh?p, kh�ng d�ng Supabase Publishable Key thay token. Backend c�n ki?m tra phi�n, vai tr�, quy?n s? h?u t�i nguy�n v� MFA admin theo c?u h�nh. Prefix `/me/` thao t�c d? li?u c?a ngu?i d�ng hi?n t?i; `/organizer/` d�nh cho nghi?p v? t? ch?c; `/admin/` d�nh cho qu?n tr?.

Theo t�i li?u trong repo, `APP_MODE=simple` ch?n 404 v?i stories, admin stories/themes, favorites, story-likes v� documents d� c�c route v?n c� trong snapshot. Ch? d? full c?n c?u h�nh d?ng b? `APP_MODE` v� `NEXT_PUBLIC_APP_MODE`. Demo login ph? thu?c c?u h�nh v� c� th? b? t?t; kh�ng d�ng l�m lu?ng dang nh?p ch�nh.

## Hu?ng d?n s? d?ng

### Kh?i ch?y tr�n Windows

1. Chu?n b? b?n ma ngu?n c� d? `backend/` v� `frontend/`. B?n checkout hi?n t?i c�n thi?u hai thu m?c n�y; `start.bat` v?n tham chi?u c�c file trong d� n�n chua ch?y du?c ch? v?i repo hi?n c�.
2. C�i Python v� Node.js/npm. Chu?n b? Supabase c� schema, Storage v� t�i kho?n DB runtime `volunteerhub_api`; xem [SQL v� thi?t l?p Supabase](supabase/README.md). Wizard kh�ng t? ch?y migration ho?c seed.
3. Khi da c� d? ma ngu?n, m? PowerShell t?i g?c d? �n v� ch?y:

```powershell
.\start.bat --setup-only
.\start.bat --check
.\start.bat --local-only
```

`--setup-only` hu?ng d?n c?u h�nh Supabase v� ghi env khi ki?m tra th�nh c�ng; `--check` ki?m tra c?u h�nh; `--local-only` ch?y web/API tr�n m�y. L?nh `.\start.bat` m?c d?nh c�n m? Tailscale Funnel d? chia s? web c�ng khai. Nh?n Ctrl+C trong c?a s? ch?y d? d?ng d?ch v?.

| File c?u h�nh | Gi� tr? ch�nh |
|---|---|
| `backend/.env` | `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, `SUPABASE_DB_URL`, `APP_MODE` |
| `frontend/.env.local` | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `NEXT_PUBLIC_API_BASE_URL`, `NEXT_PUBLIC_APP_MODE` |

URL, publishable key v� mode c?a hai ph�a ph?i kh?p. Secret key v� m?t kh?u DB ch? d?t ? backend. Xem th�m [hu?ng d?n local](docs/05-local-setup.md).

### D�ng API b?ng PowerShell ho?c Swagger

Th? API c�ng khai tru?c:

```powershell
$baseUrl = 'http://127.0.0.1:8000'
Invoke-RestMethod "$baseUrl/api/v1/health"
Invoke-RestMethod "$baseUrl/api/v1/activities?page=1&limit=6"
```

Danh s�ch ho?t d?ng h? tr? `search`, `city`, `category`, `featured`, `time` (`7d` ho?c `30d`), `status`, `page` (t? 1) v� `limit` (1-100, m?c d?nh 12).

Dang nh?p b?ng t�i kho?n da dang ky, x�c minh theo c?u h�nh Supabase:

```powershell
$credential = Get-Credential -Message 'Nh?p email v� m?t kh?u t�i kho?n'
$body = @{
    email = $credential.UserName
    password = $credential.GetNetworkCredential().Password
} | ConvertTo-Json
$login = Invoke-RestMethod -Method Post -Uri "$baseUrl/api/v1/auth/login" -ContentType 'application/json' -Body $body
$headers = @{ Authorization = "Bearer $($login.access_token)" }
Invoke-RestMethod "$baseUrl/api/v1/auth/me" -Headers $headers
Invoke-RestMethod "$baseUrl/api/v1/me/applications" -Headers $headers
```

V� d? tr�n �p d?ng khi dang nh?p b?ng m?t kh?u kh�ng y�u c?u CAPTCHA. Schema `AuthLogin` c�n h? tr? `gotrue_meta_security`; khi CAPTCHA du?c b?t, s? d?ng lu?ng giao di?n v� token CAPTCHA h?p l?. Login tr? d? li?u provider v?i `access_token` ? c?p ngo�i c�ng. Kh�ng m?c d?nh m?i endpoint d?u tr? envelope `success/data`: login/register d�ng response provider, recover c� th? tr? `{}`.

Tr�n Swagger, m? endpoint  **Try it out**  di?n path/query/body theo schema  **Execute**. V?i endpoint ri�ng, truy?n Bearer token qua ph?n Authorize n?u du?c cung c?p ho?c header Authorization trong client. Schema, tru?ng b?t bu?c v� response c?a backend dang ch?y l?y t? `/openapi.json`; c� th? kh�c snapshot trong repo.

### D�ng Postman

1. Import [collection](docs/api/teacher.postman_collection.json) v� [environment m?u](docs/api/teacher.postman_environment.json).
2. Ch?n environment, d?t `baseUrl` th�nh `http://127.0.0.1:8000` ho?c URL backend du?c c?p, kh�ng th�m `/api/v1`.
3. Di?n token tuong ?ng: `accessToken`, `volunteerToken`, `organizerToken`, `adminToken`; thay path/query b?ng d? li?u th?t. Request upload c?n ch?n file trong Body  form-data.
4. Collection m?c d?nh b? qua POST/PUT/PATCH/DELETE v� GET t?i PDF. D? g?i m?t request n�y, d?t `allowRequest` d�ng to�n b? t�n request, v� d? `POST /api/v1/auth/login`, r?i b?m **Send** ri�ng request d�; x�a bi?n sau khi d�ng. Gi? nguy�n placeholder trong t�n nhu `{activity_id}`.
5. Kh�ng ch?y c? collection b?ng Runner v� d�y l� danh s�ch h?p d?ng, chua ph?i chu?i d? li?u ki?m th? t? d?ng. Xem [hu?ng d?n Postman chi ti?t](docs/api/README.md).

### Hu?ng d?n s? d?ng theo vai tr�

| Vai tr� | Tr�nh t? tr�n giao di?n | API ch�nh |
|---|---|---|
| Kh�ch | M? `/activities`, t�m ho?t d?ng, xem chi ti?t; x�c minh ma t?i `/certificates/verify` | `GET /activities`, `GET /activities/{identifier}`, `GET /certificates/verify/{code}` |
| T�nh nguy?n vi�n | Dang ky/dang nh?p t?i `/auth`  b? sung `/profile`  ch?n ho?t d?ng v� n?p don  theo doi t?i `/volunteer/dashboard`  xem `/certificates` sau khi du?c di?m danh | `POST /auth/register`, `PATCH /me/profile`, `POST /activities/{activity_id}/apply`, `GET /me/applications`, `GET /me/certificates` |
| Ban t? ch?c | T?o h? so t? ch?c v� ch? duy?t  t?o ho?t d?ng t?i `/organizer/create-event`  qu?n ly ho?t d?ng/?ng vi�n t?i `/organizer/manage`  duy?t don v� di?m danh | `POST /organizer/organization`, `POST /organizer/activities`, `POST /organizer/applications/{application_id}/review`, `POST /organizer/applications/{application_id}/checkin` |
| Qu?n tr? vi�n | Dang nh?p t�i kho?n du?c c?p quy?n, ho�n t?t MFA n?u y�u c?u  m? `/admin/moderation`  duy?t t? ch?c/ho?t d?ng, theo doi s? li?u v� audit | `POST /admin/organizations/{organization_id}/review`, `POST /admin/activities/{activity_id}/review`, `GET /admin/metrics`, `GET /admin/audit-logs` |

C�c path ? c?t API ch�nh du?c vi?t g?n; khi g?i ph?i th�m `/api/v1`. Payload duy?t, di?u ki?n h?y don, di?m danh v� upload ph?i theo schema/di?u ki?n nghi?p v? c?a endpoint, xem [checklist theo vai tr�](docs/08-teacher-api-checklist.md). Dang ky t�i kho?n kh�ng t? c?p quy?n admin.

### X? ly l?i thu?ng g?p

| Hi?n tu?ng | Ki?m tra |
|---|---|
| Kh�ng m? du?c web ho?c Swagger | Da c� d? ma ngu?n, d?ch v? dang ch?y, d�ng port; xem c?a s? startup |
| Readiness chua th�nh c�ng | C?u h�nh DB, k?t n?i m?ng v� quy?n runtime role |
| 401 | Token thi?u, h?t h?n ho?c phi�n kh�ng h?p l?; dang nh?p l?i |
| 403 | Vai tr�, quy?n s? h?u t�i nguy�n ho?c y�u c?u MFA |
| 404 | ID/path kh�ng t?n t?i ho?c module b? t?t trong simple |
| 409 | Tr?ng th�i nghi?p v? xung d?t, ch?ng h?n dang ky tr�ng |
| 422 | Body/query sai ki?u ho?c thi?u tru?ng; d?i chi?u schema Swagger |

