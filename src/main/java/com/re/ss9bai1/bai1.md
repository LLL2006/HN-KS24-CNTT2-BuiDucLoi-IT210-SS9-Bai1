đoạn code trên lại gây ra hiện tượng "mất trí nhớ" vì cơ chế của HttpServletRequest là 
Đối tượng request chỉ có vòng đời trong một lần giao dịch duy nhất giữa Client và Server.

Lỗi do lệnh redirect Khi trình duyệt tạo Request mới, đối tượng request cũ sẽ bị hủy bỏ. Request tại /checkout là một đối tượng mới tinh, không hề biết gì về dữ liệu myCart trước đó