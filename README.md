# Plutus-course-2023
Đây là khóa học về hợp đồng thông minh Plutus trên Cardano

# Để chạy được project này , trước tiên phải chay file docker để setup môi trường
# Hướng dẫn dưới đây dành cho HDH ubuntu 20.04

# B1: Đầu tiên, đảm bảo user có quyền chạy docker Daemon 
# add user vào group
sudo usermod -aG docker $USER
# kiểm tra tên có nằm trong group không
groups
# Apply thay đổi
newgrp docker

# B2: vào thư mục .devcontainer để run file docker, mất khoảng 30' để setup xong
docker-compose up -d
# Để tắt docker-compose, phải tắt bằng tay, nếu ko nó vẫn chạy ngầm
docker-compose down
# kiểm tra docker đã chạy chưa
docker ps
# Bạn sẽ thấy hai container devcontainer-cardano-node-1 và devcontainer-ppp-1 đang ở trạng thái Up

# Truy cập vào container ( môi trường để làm việc)
docker-compose exec ppp bash
=> gõ exit để thoát khỏi môi trường này

# bạn đang đứng ở root@14e9967efe58:/app
cd /workspace
# chạy lệnh sau để đọc file cabal.project để build hết setup chứa trong đó
cabal build all
# sau đó hãy vào thư mục code cần thao tác
# Ví dụ vào Module08 , bạn sẽ thấy file config đuôi .cabal . Hãy chạy lệnh để khởi tạo môi trường
cabal repl
# sau đó Load file cần biên dịch
:l ten-file
# Sau khi đã load file, thì có thể chạy các function ở trong file đó
# Ví dụ trong file Module08/lecture/Free.hs chạy lệnh saveFreePolicy để tạo ra file free.plutus

# Để thoát khỏi môi trường cabal repl , chạy lệnh
:q

