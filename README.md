# Trello MERN Advanced – Web

Ứng dụng React quản lý bảng, cột và thẻ. Giao diện dùng Vite, Material UI, Redux Toolkit, dnd-kit và Socket.IO. Mã nguồn backend nằm trong dự án riêng `final-full-stack-mern-api`.

## Chạy nhanh trên máy

Dùng Node.js từ 18.16.0 và Yarn Classic. Dự án đã được kiểm tra với Node.js 24.22.1 và Yarn 1.22.22. Giữ `yarn.lock` khi cài để các máy dùng cùng phiên bản thư viện.

Từ thư mục web, cài thư viện lần đầu bằng lệnh sau.

```sh
yarn install --frozen-lockfile
```

### Khi có backend và MongoDB trên máy

Đặt hai thư mục `final-full-stack-mern-web` và `final-full-stack-mern-api` cạnh nhau. Khởi động MongoDB tại `127.0.0.1:27017`. Trong thư mục API, tạo `.env` từ `.env.example` nếu chưa có và cấu hình khóa ký, thời hạn token, host `localhost`, cổng `8017` và địa chỉ web `http://localhost:5173`.

Mở hai terminal trong thư mục web.

**Terminal 1** cài thư viện backend lần đầu và chạy API.

```sh
yarn --cwd ../final-full-stack-mern-api install --frozen-lockfile
yarn dev:api:local
```

Lệnh `dev:api:local` đặt `MONGODB_URI=mongodb://127.0.0.1:27017` và `DATABASE_NAME=trello_local` cho tiến trình API. Tệp `.env` của backend được giữ nguyên. Kiểm tra [trạng thái API](http://localhost:8017/v1/status) trước khi đăng nhập.

**Terminal 2** chạy frontend.

```sh
yarn dev
```

Mở [http://localhost:5173](http://localhost:5173). Vite sẽ báo lỗi nếu cổng 5173 đã được sử dụng. Dừng từng tiến trình bằng `Ctrl+C` trong terminal tương ứng.

Database mới chưa có tài khoản. Để đăng ký và nhận email xác minh, hãy cấu hình Brevo và địa chỉ người gửi ở backend. Tính năng tải ảnh cần khóa Cloudinary ở backend.

### Khi đã có API đang chạy

Mặc định web gọi `http://localhost:8017` khi phát triển. Nếu API dùng địa chỉ khác, sao chép `.env.example` thành `.env.development.local`, sửa `VITE_API_ROOT` rồi khởi động lại `yarn dev`. Dùng URL gốc cho cả REST và Socket.IO, bỏ phần `/v1`. Backend cần cho phép yêu cầu từ địa chỉ web kèm cookie.

Mọi biến `VITE_*` đều có thể xuất hiện trong mã gửi tới trình duyệt. Chỉ lưu thông tin công khai ở frontend. Các tệp `.env` riêng, `node_modules` và `dist` đã được loại khỏi Git.

## Kiểm tra và đóng gói

| Lệnh | Tác dụng |
| --- | --- |
| `yarn lint` | Kiểm tra JavaScript và JSX bằng ESLint. |
| `yarn build` | Tạo bản production trong `dist/`. |
| `yarn preview` | Xem bản đã build tại [http://localhost:4173](http://localhost:4173). |

Khi build, đặt `VITE_API_ROOT` trong môi trường triển khai hoặc `.env.production.local` nếu API có địa chỉ riêng. Để thử bản build với API cục bộ, đặt giá trị này thành `http://localhost:8017` trước khi chạy `yarn build`. Nếu bỏ trống, bản build gọi API cùng địa chỉ với web.

Khi triển khai ở đường dẫn gốc, cấu hình máy chủ trả `index.html` cho các trang React Router như `/boards/:boardId`. Nếu web và API dùng chung tên miền, chuyển tiếp `/v1` và `/socket.io` đến backend trước khi xử lý các trang React.

## Nguồn khóa học Full Stack MERN Advanced

- Link YouTube Playlist khóa Pro: https://www.youtube.com/playlist?list=PLP6tw4Zpj-RJP2-YrhtkWqObMQ-AA4TDy

- Link YouTube Playlist khóa Advanced: https://youtube.com/playlist?list=PLP6tw4Zpj-RJbPQfTZ0eCAXH_mHQiuf2G&si=zmt9y6TYo-e3sIwv

Video cuối của playlist Advanced hướng dẫn cài đặt mã nguồn gốc với Node.js từ 18.16.0, npm 9.5.1 và Yarn 1.22.19.

### About Me - Thông tin về mình:

Author: **Trungquandev - Một Lập Trình Viên** & **CodeTQ**

Blog: https://trungquandev.com/

CV: https://cv.trungquandev.com/

YouTube 01 (Trungquandev - Một Lập Trình Viên): https://www.youtube.com/@trungquandev

YouTube 02 (CodeTQ): https://www.youtube.com/@code-tq

"Learning new everyday not the copycat of yesterday!"

"A bit of fragrance clings to the hand that gives flowers!"

Thanks for watching!
