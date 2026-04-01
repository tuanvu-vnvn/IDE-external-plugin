# Tài liệu kiến trúc, tạo secret và triển khai cho Developer

Lưu ý quan trọng:
- Agent đọc trực tiếp manifest trên Vault tại `kv/data/apps/<owner>/<env>/<repo>/manifest`, parse danh sách `ManifestItem`, rồi materialize từng secret ra file và/hoặc biến môi trường.
- Phần triển khai trên máy dev trong tài liệu này dùng `vault-agent-cpp` binary static cho Linux và Windows.

## 1. Kiến trúc và các thành phần của hệ thống

### 1.1. Các thành phần

#### Sơ đồ Kiến trúc hệ thống

```mermaid
flowchart LR
    DEV["👨‍💻 Developer"]

    subgraph DEVBOX["💻 Nhóm triển khai trên máy Developer"]
        direction TB
        IDE["🧩 IDE External Plugin"]
        AGENT["🔐 Vault Agent"]
    end

    subgraph VAULTSIDE["☁️ Nhóm dịch vụ xác thực và quản lý secret"]
        direction TB
        GMAIL["📧 Gmail / OIDC Login"]
        VAULT["🏦 Vault Server"]
        GCP["☁️ GCP Secret Engine"]
    end

    DEV -->|"Run / Debug"| IDE
    IDE -->|"POST /resolve"| AGENT
    AGENT -->|"Mở browser đăng nhập"| GMAIL
    GMAIL -->|"OIDC callback / identity"| VAULT
    AGENT -->|"Đọc manifest + secret static"| VAULT
    VAULT -->|"Sinh dynamic secret"| GCP
    GCP -->|"Service Account Key"| VAULT
    VAULT -->|"Manifest + secret + lease"| AGENT
    AGENT -->|"Ghi .env / .vault-agent.env / .secrets"| DEVBOX

    classDef dev fill:#E6F4EA,stroke:#2E7D32,stroke-width:2px,color:#1B4332;
    classDef local fill:#E8F0FE,stroke:#1565C0,stroke-width:2px,color:#0B3D91;
    classDef auth fill:#FFF4E5,stroke:#EF6C00,stroke-width:2px,color:#8A3B00;
    classDef infra fill:#F3E8FF,stroke:#7B1FA2,stroke-width:2px,color:#4A148C;
    classDef cloud fill:#E0F7FA,stroke:#00838F,stroke-width:2px,color:#005662;

    class DEV dev;
    class IDE,AGENT local;
    class GMAIL auth;
    class VAULT infra;
    class GCP cloud;
```
**Hệ thống gồm các thành phần sau:**

1. `GCP`
- Được dùng làm dynamic secret backend cho Vault.
- Vault gọi engine GCP để sinh Service Account key động.

2. `Vault Server`
- Là nơi lưu trữ secret tĩnh, secret động, manifest và chính sách phân quyền.
- Xác thực người dùng qua OIDC.
- Lưu manifest theo service tại:
  - `kv/apps/<owner>/<env>/<repo>/manifest`
- Lưu static item theo từng path do manifest khai báo, ví dụ:
  - `kv/apps/<owner>/<env>/<repo>/items/<item-name>`
- Phân quyền có thể dựa trên email và group ở phía Vault role/policy.

3. `Vault Agent`
- Chạy trên máy lập trình viên.
- Expose HTTP API cục bộ:
  - `GET /healthz`
  - `POST /resolve`
  - `POST /revoke`
- Nhận request từ IDE External Plugin.
- Nếu chưa có `VAULT_TOKEN`, agent thực hiện OIDC login, mở trình duyệt để người dùng đăng nhập, nhận callback local, lấy token Vault rồi đọc manifest và secrets.
- Materialize secrets vào thư mục project dưới dạng:
  - file thật
  - `.env`
  - `.vault-agent.env`
  - lưu file secret vào thư mục `.secrets/...` hoặc do cấu hình từ VaultServer

4. `IDE External Plugin`
- Chạy trên máy lập trình viên, cùng phía triển khai với Vault Agent.
- Bản chất hiện tại là một binary client C++ gọi `POST /resolve` vào agent.
- Thu thập `current_path`, `repo`, `owner`, `env`, `pid`, `ppid` rồi gửi cho agent.
- Có thể được tích hợp vào luồng Run/Debug của IntelliJ, VSCode, Cursor như một external command/pre-launch task.

5. `Gmail`
- Được dùng làm danh tính đăng nhập trong luồng OIDC.
- Agent mở trình duyệt, người dùng đăng nhập bằng Gmail, sau đó Vault trả token để agent truy xuất manifest và secrets theo quyền được cấp.

### 1.2. Hoạt động

Luồng hoạt động tổng quát:

#### Sơ đồ Luồng hoạt động hệ thống

```mermaid
flowchart TD
    A["👨‍💻 Developer nhấn Run / Debug"] --> B["🧩 IDE External Plugin được kích hoạt"]
    B --> C["🔐 Vault Agent nhận POST /resolve"]
    C --> D{"🔎 Đã có Vault token hợp lệ?"}
    D -- "Chưa" --> E["🌐 Agent mở browser đăng nhập"]
    E --> F["📧 Developer đăng nhập Gmail"]
    F --> G["🏦 Vault xử lý OIDC callback và cấp token"]
    G --> H["📄 Agent đọc manifest tại kv/data/apps/<owner>/<env>/<repo>/manifest"]
    D -- "Rồi" --> H
    H --> I["🧩 Parse danh sách ManifestItem"]
    I --> J{"📌 Loại item?"}
    J -- "static" --> K["🗂️ Đọc KV v2 từ source_path"]
    J -- "dynamic" --> L["☁️ Gọi dynamic engine để sinh secret"]
    K --> M["📝 Materialize secret"]
    L --> M
    M --> N["📁 Ghi file vào workspace: .env / .vault-agent.env / .secrets/..."]
    N --> O["🚀 IDE tiếp tục chạy service"]
    O --> P["🧹 Agent theo dõi pid / ppid để cleanup và revoke lease"]

    classDef step fill:#E8F0FE,stroke:#1565C0,stroke-width:2px,color:#0B3D91;
    classDef decision fill:#FFF4E5,stroke:#EF6C00,stroke-width:2px,color:#8A3B00;
    classDef auth fill:#FCE8E6,stroke:#C62828,stroke-width:2px,color:#7F1D1D;
    classDef vault fill:#F3E8FF,stroke:#7B1FA2,stroke-width:2px,color:#4A148C;
    classDef output fill:#E6F4EA,stroke:#2E7D32,stroke-width:2px,color:#1B4332;

    class A,B,C,H,I,K,L step;
    class D,J decision;
    class E,F auth;
    class G vault;
    class M,N,O,P output;
```

#### Sequence Diagram Luồng hoạt động hệ thống

```mermaid
sequenceDiagram
    autonumber
    actor DEV as 👨‍💻 Developer
    participant IDE as 🧩 IDE External Plugin
    participant AGENT as 🔐 Vault Agent
    participant GMAIL as 📧 Gmail / Browser Login
    participant VAULT as 🏦 Vault Server
    participant GCP as ☁️ GCP Secret Engine

    DEV->>IDE: Nhấn Run / Debug
    IDE->>AGENT: POST /resolve(current_path, repo, owner, env, pid, ppid)

    alt Chưa có Vault token hợp lệ
        AGENT->>GMAIL: Mở browser để đăng nhập
        GMAIL->>VAULT: Xác thực OIDC
        VAULT-->>AGENT: OIDC callback + Vault token
    else Đã có Vault token hợp lệ
        AGENT->>AGENT: Dùng token đã cache
    end

    AGENT->>VAULT: Đọc manifest kv/data/apps/<owner>/<env>/<repo>/manifest
    VAULT-->>AGENT: Trả về manifest
    AGENT->>AGENT: Parse danh sách ManifestItem

    loop Với từng item trong manifest
        alt grant_type = static
            AGENT->>VAULT: Đọc KV v2 từ source_path
            VAULT-->>AGENT: Trả về static secret
        else grant_type = dynamic
            AGENT->>VAULT: Gọi dynamic secret path
            VAULT->>GCP: Sinh Service Account Key
            GCP-->>VAULT: Trả về key động
            VAULT-->>AGENT: Trả về dynamic secret + lease
        end

        AGENT->>AGENT: Materialize secret
    end

    AGENT->>IDE: Trả response resolve thành công
    AGENT->>AGENT: Ghi .env / .vault-agent.env / .secrets/...
    IDE->>DEV: Tiếp tục chạy service
    AGENT->>AGENT: Theo dõi pid / ppid để cleanup và revoke lease
```

1. Developer mở IDE và nhấn `Run` hoặc `Debug`.
2. IDE kích hoạt `IDE External Plugin`.
3. `IDE External Plugin` gọi `Vault Agent` qua endpoint `/resolve`.
4. Nếu agent chưa có token hợp lệ:
- agent mở trình duyệt mặc định
- người dùng đăng nhập Gmail
- Vault hoàn tất OIDC callback về local listener của agent

5. Sau khi xác thực thành công, agent gọi Vault để đọc manifest tại:
- `kv/data/apps/<owner>/<env>/<repo>/manifest`

6. Agent parse danh sách `ManifestItem` trong manifest.
7. Với từng item:
- nếu `grant_type=static`, agent đọc KV v2 từ `source_path`
- nếu `grant_type=dynamic`, agent gọi dynamic engine để sinh secret

8. Agent materialize secret ra:
- file trong workspace
- `.env`
- `.vault-agent.env`
- hoặc đường dẫn file được gắn vào biến môi trường, ví dụ `GOOGLE_APPLICATION_CREDENTIALS`

9. IDE tiếp tục chạy service với các file/env vừa được chuẩn bị.
10. Agent theo dõi `pid` và `ppid` do plugin gửi lên để cleanup secret và revoke lease khi process kết thúc đủ điều kiện.

## 2. Các bước tạo secrets trên Vault

### 2.1. Entity

Trong mô hình hiện tại nên phân tách 3 thực thể:

1. `secret`
- Là dữ liệu bí mật thực tế được dùng bởi ứng dụng.
- Có thể là:
  - static secret trong KV v2
  - dynamic secret do Vault sinh ra từ engine như GCP

2. `manifest`
- Là bản mô tả tập secret mà một service cần.
- Là dữ liệu đầu vào chính để agent biết phải đọc secret nào, ở đâu, và ghi ra theo cách nào.
- Được đặt tại:
  - `kv/apps/<owner>/<env>/<repo>/manifest`

3. `item`
- Là từng phần tử trong manifest.
- Mỗi item mô tả một secret cần cấp cho service.
- Các field quan trọng theo code hiện tại:
  - `name`
  - `grant_type`: `static` hoặc `dynamic`
  - `target_type`: `env`, `file`, `env_file`
  - `secret_path`: Đường dẫn lưu trữ bí mật trên Vault
  - `engine`: Vault engine: gcp, aws,
  - `env_name`: Tên biến môi trường chỉ có giá trị khi `target_type`: `env`, `env_file`
  - `file_path`: Đường dẫn file bí mật trên máy dev
  - `alg`: Thuật toán mã hóa/giải mã secrets. Hiện hỗ trợ: `X25519+A256GCM`, `RSA-OAEP-256+A256GCM` hoặc `'', null: không mã hóa`.

### 2.2. Thực hiện

#### Bước 1. Tạo manifest

Ví dụ `manifest.json`:

```json
{
  "owner": "drjoy",
  "env": "develop",
  "repo": "service-group",
  "dev_group": "developer",
  "description": "Secrets for service-group develop branch",
  "secrets": [
    {
      "name": "stripe-api-key",
      "grant_type": "static",
      "target_type": "env",
      "secret_path": "kv/apps/drjoy/develop/service-group/items/stripe-api-key"
    },
    {
      "name": "oauth2-crt",
      "grant_type": "static",
      "target_type": "file",
      "secret_path": "kv/apps/drjoy/develop/service-group/items/oauth2-crt",
      "file_path": ".secrets/oauth2.crt"
    },
    {
      "name": "oauth-secret-public",
      "grant_type": "static",
      "target_type": "env_file",
      "secret_path": "kv/apps/drjoy/develop/service-group/items/app-config-json",
      "env_name": "APP_CONFIG_JSON",
      "file_path": ".secrets/app-config.json"
    },
    {
      "name": "firebase-service-account",
      "grant_type": "dynamic",
      "dynamic_engine": "gcp",
      "target_type": "env_file",
      "env_name": "FIREBASE_SERVICE_ACCOUNT",
      "file_path": ".secrets/gcp-firebase.json"
    }
  ]
}

```


Đưa manifest lên Vault:

```bash
vault kv put kv/apps/drjoy/develop/service-group/manifest @manifest.json
```

#### Bước 2. Tạo Items data

##### 2.2.1. Static item kiểu env

Ví dụ item ghi vào biến môi trường:

```bash
vault kv put kv/apps/drjoy/develop/service-group/items/stripe-api-key \
  env_name="STRIPE_API_KEY" \
  env_value="sk_test_123"
```

Item này sẽ được agent đọc từ `source_path` và ghi thành:

- biến `STRIPE_API_KEY` trong response nội bộ
- dòng tương ứng trong `.env`
- dòng tương ứng trong `.vault-agent.env` nếu cấu hình

##### 2.2.2. Static item kiểu file

Ví dụ item ghi thành file cấu hình:

```bash
vault kv put kv/apps/drjoy/develop/service-group/items/app-config \
  file_path="secrets/app-config.json" \
  file_content='{"region":"asia-southeast1","featureFlag":true}'
```

Item này sẽ được agent ghi ra file thật dưới workspace của project.

##### 2.2.3. Static item kiểu env_file

Ví dụ lưu nội dung secret thành file và gán path file vào env:

```bash
vault kv put kv/apps/drjoy/develop/service-group/items/firebase-sa \
  env_name="GOOGLE_APPLICATION_CREDENTIALS" \
  file_path=".secrets/firebase-sa.json" \
  file_content='{"type":"service_account","project_id":"demo"}'
```

##### 2.2.4. Dynamic item kiểu GCP

Với secret động, dữ liệu thật không được put vào KV v2 item mà do Vault sinh khi agent gọi dynamic engine.

Ví dụ item trong manifest:

```json
{
  "grant_type": "dynamic",
  "target_type": "env_file",
  "dynamic_engine": "gcp",
  "roleset": "my-project/my-role",
  "mount_path": "gcp/key/my-project/my-role",
  "env_name": "GOOGLE_APPLICATION_CREDENTIALS",
  "file_path": ".secrets/gcp-sa.json"
}
```

Khi resolve:

- agent Go gọi `gcp/key/<roleset>`
- agent C++ gọi đúng `mount_path`
- Vault trả về service account key động
- agent ghi file `.secrets/gcp-sa.json`
- agent set env `GOOGLE_APPLICATION_CREDENTIALS` trỏ tới file này
- lease ID được lưu để phục vụ revoke sau này

#### Bước 3. Deploy lên Vault

Quy trình khuyến nghị:

1. Tạo hoặc cập nhật các static item trước.
2. Tạo hoặc cập nhật manifest sau cùng.
3. Kiểm tra lại quyền của role/policy để người dùng đăng nhập qua OIDC chỉ đọc được đúng nhánh cần thiết.
4. Nếu dùng dynamic GCP:
- cấu hình sẵn engine GCP và roleset trên Vault
- kiểm tra path `gcp/key/...` hoạt động

Ví dụ kiểm tra manifest:

```bash
vault kv get kv/apps/drjoy/develop/service-group/manifest
```

Ví dụ kiểm tra static item:

```bash
vault kv get kv/apps/drjoy/develop/service-group/items/stripe-api-key
```

Ví dụ kiểm tra dynamic path:

```bash
vault read gcp/key/my-project/my-role
```

## 3. Cài đặt và triển khai trên máy dev

### 3.1. Cài đặt và triển khai vault-agent

Trong repo hiện có 2 agent:

- `agent/`: agent viết bằng Go
- `vault-agent-cpp/`: agent C++ có binary static Linux/Windows

Để triển khai cho lập trình viên trên Windows và Linux, nên dùng `vault-agent-cpp`.

#### A. Chuẩn bị chung

1. Chọn địa chỉ agent local:
- mặc định `127.0.0.1:8787`

2. Khai báo thông tin Vault:
- `VAULT_ADDR`
- `VAULT_OIDC_PATH`
- `VAULT_OIDC_ROLE`
- `VAULT_OIDC_LISTEN`
- `VAULT_SKIP_VERIFY` nếu đang dùng môi trường dev/test self-signed

3. Khai báo file env output:
- `VAULT_AGENT_ENV_FILE=.vault-agent.env`

4. Nếu dùng HTTPS cho agent local:
- tạo cert bằng `vault-agent-cpp/gen-certs.sh`
- cấu hình `AGENT_TLS=true`
- cấu hình `AGENT_TLS_CERT`
- cấu hình `AGENT_TLS_KEY`

#### B. Windows

Repo đã có binary:

- `vault-agent-cpp/dist/vault-agent-cpp.exe`

Có thể triển khai theo cách đơn giản:

1. Copy thư mục `vault-agent-cpp/` lên máy dev.
2. Đảm bảo có các file:
- `dist/vault-agent-cpp.exe`
- `certs/server.crt`
- `certs/server.key` nếu dùng TLS

3. Chạy agent:

```powershell
cd D:\infra_tool\vault-agent-cpp

$env:VAULT_ADDR="https://192.168.4.7:8200"
$env:VAULT_OIDC_PATH="oidc"
$env:VAULT_OIDC_ROLE="developer"
$env:VAULT_OIDC_LISTEN="127.0.0.1:8250"
$env:VAULT_SKIP_VERIFY="true"
$env:VAULT_AGENT_ENV_FILE=".vault-agent.env"

$env:AGENT_ADDR="127.0.0.1:8787"
$env:AGENT_TLS="true"
$env:AGENT_TLS_CERT=".\certs\server.crt"
$env:AGENT_TLS_KEY=".\certs\server.key"
$env:AGENT_MONITOR_INTERVAL_MS="1000"
$env:AGENT_SPAWN_GRACE_MS="5000"
$env:AGENT_IDLE_GRACE_MS="10000"

.\dist\vault-agent-cpp.exe
```

4. Kiểm tra health:

```powershell
curl.exe --cacert .\certs\server.crt https://127.0.0.1:8787/healthz
```

#### C. Linux

Repo đã có binary:

- `vault-agent-cpp/dist/vault-agent-cpp`

Triển khai:

1. Copy thư mục `vault-agent-cpp/` lên máy dev.
2. Gán quyền thực thi nếu cần:

```bash
chmod +x ./dist/vault-agent-cpp
```

3. Chạy agent:

```bash
cd vault-agent-cpp

export VAULT_ADDR="https://192.168.4.7:8200"
export VAULT_OIDC_PATH="oidc"
export VAULT_OIDC_ROLE="developer"
export VAULT_OIDC_LISTEN="127.0.0.1:8250"
export VAULT_SKIP_VERIFY="true"
export VAULT_AGENT_ENV_FILE=".vault-agent.env"

export AGENT_ADDR="127.0.0.1:8787"
export AGENT_TLS="true"
export AGENT_TLS_CERT="./certs/server.crt"
export AGENT_TLS_KEY="./certs/server.key"
export AGENT_MONITOR_INTERVAL_MS="1000"
export AGENT_SPAWN_GRACE_MS="5000"
export AGENT_IDLE_GRACE_MS="10000"

./dist/vault-agent-cpp
```

4. Kiểm tra health:

```bash
curl -sS --cacert ./certs/server.crt "https://127.0.0.1:8787/healthz"
```

#### D. Build lại binary nếu cần

Repo hỗ trợ build bằng Docker:

```bash
cd vault-agent-cpp
./build.sh
```

Kết quả:

- `dist/vault-agent-cpp`
- `dist/vault-agent-cpp.exe`

### 3.2. Cài đặt và triển khai IDE External Plugin

Trong repo hiện tại, "IDE External Plugin" là binary:

- Linux: `external-plugin/dist/external-plugin`
- Windows: `external-plugin/dist/external-plugin.exe`

Binary này không chứa adapter riêng cho từng IDE. Vì vậy cách triển khai thực tế là cấu hình IDE gọi binary này trước khi Run/Debug.

#### A. Chuẩn bị chung

1. Copy thư mục `external-plugin/` lên máy dev.
2. Đảm bảo plugin gọi được agent URL, ví dụ:
- `http://127.0.0.1:8787/resolve`
- hoặc `https://127.0.0.1:8787/resolve`

3. Có thể cấu hình qua env hoặc qua CLI args.

Biến môi trường mặc định mà plugin hỗ trợ:

- `AGENT_URL`
- `AGENT_ADDR`
- `CURRENT_PATH`
- `REPO`
- `OWNER`
- `ENV`
- `TIMEOUT_MS`
- `AGENT_CA_FILE`
- `VAULT_SKIP_VERIFY`

Ví dụ chạy tay trên Linux:

```bash
cd external-plugin
./dist/external-plugin \
  --url "https://127.0.0.1:8787/resolve" \
  --ca-file "../vault-agent-cpp/certs/server.crt" \
  --current-path "/tmp/realtest" \
  --repo service-group \
  --owner drjoy \
  --env develop \
  --timeout-ms 240000
```

Ví dụ chạy tay trên Windows:

```powershell
cd D:\infra_tool\external-plugin

.\dist\external-plugin.exe `
  --url "https://127.0.0.1:8787/resolve" `
  --ca-file "..\vault-agent-cpp\certs\server.crt" `
  --current-path "C:\tmp\realtest" `
  --repo service-group `
  --owner drjoy `
  --env develop `
  --timeout-ms 240000
```

#### B. IntelliJ

Cách triển khai khuyến nghị:

1. Tạo một `External Tool` hoặc `Before Launch task`.
2. Chỉ định program là binary plugin:
- Windows: `...\external-plugin\dist\external-plugin.exe`
- Linux: `...\external-plugin\dist\external-plugin`

3. Truyền arguments:

```text
--url https://127.0.0.1:8787/resolve --ca-file <path-to-server.crt> --current-path $ProjectFileDir$ --repo <repo-name> --owner <owner> --env develop --timeout-ms 240000
```

4. Gắn task này vào cấu hình `Run/Debug` của project.

Kết quả mong muốn:

- mỗi lần nhấn `Run/Debug`, IntelliJ gọi plugin trước
- plugin yêu cầu agent resolve secret
- agent ghi `.env`, `.vault-agent.env`, `.secrets/...`
- ứng dụng chạy với secret đã sẵn sàng

#### C. VSCode

Cách triển khai khuyến nghị:

1. Tạo task trong `.vscode/tasks.json` để gọi plugin.
2. Gắn task đó làm `preLaunchTask` trong `.vscode/launch.json`.

Ví dụ task trên Linux:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "resolve-secrets",
      "type": "shell",
      "command": "${workspaceFolder}/external-plugin/dist/external-plugin",
      "args": [
        "--url",
        "https://127.0.0.1:8787/resolve",
        "--ca-file",
        "${workspaceFolder}/vault-agent-cpp/certs/server.crt",
        "--current-path",
        "${workspaceFolder}",
        "--repo",
        "service-group",
        "--owner",
        "drjoy",
        "--env",
        "develop",
        "--timeout-ms",
        "240000"
      ],
      "problemMatcher": []
    }
  ]
}
```

Sau đó gắn vào `launch.json`:

```json
{
  "configurations": [
    {
      "name": "Run service-group",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/app.js",
      "preLaunchTask": "resolve-secrets"
    }
  ]
}
```

#### D. Cursor

Cursor dùng nền tảng VSCode, vì vậy cách triển khai giống VSCode:

1. Tạo `tasks.json` gọi `external-plugin`.
2. Gắn `preLaunchTask` trong `launch.json`.
3. Nếu cần, đưa thêm env chung vào workspace settings hoặc shell profile.

Điểm cần lưu ý:

- Cursor không cần binary riêng.
- Chỉ cần dùng cùng task/launch mechanism như VSCode.

## Khuyến nghị vận hành

1. Nên thống nhất một quy ước path trên Vault:
- `kv/apps/<owner>/<env>/<repo>/manifest`
- `kv/apps/<owner>/<env>/<repo>/items/<item-name>`

2. Nếu muốn tương thích dynamic secret GCP, nên khai báo đủ:
- `dynamic_engine`
- `roleset`
- `mount_path`

3. Nên dùng HTTPS local cho agent và truyền `--ca-file` cho plugin thay vì `--skip-verify`.

4. Nên để plugin chạy như bước tiền xử lý của `Run/Debug`, không gọi thủ công từng lần.

5. Nên kiểm soát quyền trên Vault theo email/group ở OIDC role và policy, không hard-code phân quyền ở plugin hay agent.
