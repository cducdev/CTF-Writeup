# Slopped Wishing Well

| Competition | WannaGame Freshman 2026 |
| ----------- | ----------------------- |
| Category    | Web Exploitation        |

## Solution

Recon 1 vòng thì tại blog Yuuka came by again, ta thấy khá nhiều thông tin hữu ích ở post: `Yuuka came by again`

![yuuka-post](./assets/yuuka-post.png)

Bài post có nói rằng yuuka đã xuất dữ liệu vào file `students.json` ở trong thư mục `schale/files`, tuy nhiên nếu truy cập trực tiếp thông qua domain path thì ta sẽ bị 403 forbirden.

Tuy nhiên thì khi nhìn vào http request khi truy cập trang này, ta lại thấy rằng `cover.png` không được fetch trực tiếp từ 1 file ảnh, mà fetch thông qua endpoint `/api/blogging/files/www?name=cover.png`:

![burp-endpoint](./assets/burp-endpoint.png)

Như vâỵ, có khả năng đây là một read-primitive endpoint, ta có thể thử sử dụng endpoint này để đọc vào `schale/files`. Tuy nhiên, do chưa biết là thứ tự cấp độ folder thế nào nên ta sẽ thử fuzz path-traversal.

Đọc được file `students.json`, ta thấy có file đáng ngờ: `schale_bank_transfer_2026.json`:

![read-students](./assets/read-students.png)

Tiếp tục đọc `schale_bank_transfer_2026.json` và lấy được flag

![flag](./assets/flag.png)
