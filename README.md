# ServerPageBundle

Trang tĩnh đơn giản dùng làm host cho Unity Addressables bundles, deploy qua **GitHub Pages**.

## Cấu trúc

```
ServerPageBundle/
├── index.html          # Trang chủ hiển thị base URL + status
├── .nojekyll           # Tắt Jekyll processing để GitHub Pages serve file như-is
└── DataGame/           # Thả Addressables build output vào đây
    └── README.md       # Hướng dẫn layout file
```

## URL sau khi deploy

```
https://<github-username>.github.io/ServerPageBundle/
```

Bundle sẽ được serve tại:

```
https://<github-username>.github.io/ServerPageBundle/DataGame/<BuildTarget>/<bundle-file>
```

## Bật GitHub Pages

1. Push repo lên GitHub (đã có remote `origin`).
2. Vào **Settings → Pages**.
3. **Source**: `Deploy from a branch`.
4. **Branch**: `main` / `(root)`.
5. Save, chờ vài phút để page build xong.

## Cấu hình trong Unity (Addressables)

Vào **Window → Asset Management → Addressables → Profiles**, sửa profile `Remote`:

| Field           | Value                                                         |
| --------------- | ------------------------------------------------------------- |
| `RemoteLoadPath`  | `https://<user>.github.io/ServerPageBundle/DataGame/[BuildTarget]` |

Build Addressables (`Window → Asset Management → Addressables → Groups → Build → New Build → Default Build Script`) rồi copy toàn bộ output vào folder `DataGame/` tương ứng với `BuildTarget`.

## Lưu ý

- File `.nojekyll` đảm bảo GitHub Pages serve các file `.bundle`, `.json`, `.hash` mà không qua bộ lọc Jekyll.
- Không cần server riêng — GitHub Pages đã đủ cho việc test load Addressables.
- CORS: GitHub Pages mặc định cho phép mọi origin, nên Unity Editor / Build có thể fetch trực tiếp.