# bhl-public

Build image cho bot. Repo này chỉ chứa workflow, còn image thì công khai. Repo gốc có code mới thì gọi sang đây để build image rồi đẩy lên `ghcr.io/namphamdev/bhl-go` (`latest` và mã commit). Lịch 10 phút một lần để build bù nếu lỡ. Muốn build ngay: tab **Actions > Image > Run workflow**.

## Cần đặt một lần

Ở **Settings > Secrets and variables > Actions** của repo này:

- `SOURCE_TOKEN`: token để đọc repo gốc. Tạo fine-grained token trên GitHub, chỉ chọn repo gốc, chỉ quyền **Contents: Read-only**. Token hết hạn thì build dừng, tạo lại rồi thay vào đây.
- `DOKPLOY_WEBHOOK`: build xong thì gọi địa chỉ này để Dokploy tự deploy. Trong Dokploy bật **Autodeploy** ở Settings > Source, rồi vào tab Deployments, menu ⋯, chọn **Copy webhook URL**. Chưa đặt thì phải bấm Deploy tay.

Build hay deploy hỏng thì workflow tự mở issue gắn nhãn `loi-build`, lần sau chạy được thì tự đóng. Lịch chạy không bị tắt sau 60 ngày vì cứ quá 30 ngày không có commit thì workflow tự commit một dòng.
