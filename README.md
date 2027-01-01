# bhl-public

Build image cho bot. Repo này chỉ chứa workflow, còn image thì công khai. 15 phút một lần, GitHub Actions xem repo gốc có code mới thì build image rồi đẩy lên `ghcr.io/namphamdev/bhl-go` (`latest` và mã commit). Muốn build ngay: tab **Actions > Image > Run workflow**.

## Cần đặt một lần

Secret `SOURCE_TOKEN` để đọc repo gốc: tạo fine-grained token trên GitHub, chỉ chọn repo gốc, chỉ quyền **Contents: Read-only**, rồi dán vào **Settings > Secrets and variables > Actions > New repository secret** của repo này. Token hết hạn thì tạo lại.

Repo công khai không có commit nào trong 60 ngày thì GitHub tự tắt lịch chạy. Vào tab Actions bật lại là được.
