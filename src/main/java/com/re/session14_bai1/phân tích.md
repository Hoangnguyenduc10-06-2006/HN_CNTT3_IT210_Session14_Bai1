Đơn hàng bị cập nhật sai vì các bước không nằm trong cùng một transaction hoặc thiếu rollback. Luồng thường là: cập nhật trạng thái đơn → commit → sau đó trừ tiền bị lỗi. Do trạng thái đã commit trước nên không bị hoàn tác, dẫn đến sai lệch (đơn thành công nhưng tiền chưa trừ).

Thiếu các lệnh quan trọng trong vòng đời transaction:

begin transaction (bắt đầu)
commit (chỉ khi tất cả bước thành công)
rollback (khi có lỗi)

Cách đúng: đặt cập nhật đơn + trừ tiền trong cùng transaction, nếu lỗi thì rollback toàn bộ.