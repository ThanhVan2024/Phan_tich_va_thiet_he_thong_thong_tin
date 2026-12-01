# Phân tích và thiết kế hệ thống QUẢN LÝ SIÊU THỊ
Ngày nay khoa học kỹ thuật phát triển nhanh chóng, lao động trí óc dần thay thế cho lao động chân tay bằng những ứng dụng khoa học kỹ thuật. Và góp phần đắc lực trong cuộc cách mạng khoa học này phải kể đến lĩnh vực công nghệ thông tin Công nghệ thông tin được ứng dụng trong nhiều lĩnh vực. Như chúng ta đã biết, việc quản lý siêu thị của rất nhiều công ty, doanh nghiệp nói chung và siêu thị mini nói riêng vẫn tiến hành rất thủ công, việc ghi chép thông qua sổ sách gặp rất nhiều trở ngại, gần khó khăn cho người quản lý khi muốn xem xét tình trạng các mặt hàng còn hay hết, nguồn hàng đến từ đâu cũng như việc xuất kho hàng như thế nào, tình trạng bán hàng ra sao. Từ thực tế như vậy mà nhóm chúng em đã tiến hành xây dựng một phần mềm quản lý siêu thị cho một siêu thị.
Phần mềm là một chương trình cho phép người sử dụng thực hiện một cách nhanh chóng, chính xác việc nhập dữ liệu, lưu trữ cập nhật thông tin cho các loại sản phẩm, thực hiện yêu cầu tìm kiếm thông tin thống kê bán hàng hay báo cáo tài chính của siêu thị, với giao diện làm việc thân thiện dễ sử dụng. 
Mong rằng với phần mềm này chúng em có thể đóng góp được một phần nào đó vào sự phát triển của các siêu thị.
* Mô tả bài toán như sau
## Đặc tả yêu cầu của khách hàng
1. Quản lý bán hàng
2. Quản lý chương trình khuyến mãi
3. Quản lý khách hàng
4. Quản lý nhập khi
5. Quản lý xuất kho
6. Quản lý đơn giao hàng
7. Quản lý nhân viên
8. Quản lý nhà cung cấp
9. Quản lý loại sản phẩm
10. Quản lý tồn kho
11. Quản lý sản phẩm
12. Quản lý đại lý
13. Báo cáo
14. Quản lý tài khoản
15. Đăng nhập
16. Đăng xuất
## Đặc tả yêu cầu chức năng
- Đối với nhân viên
- Đối với nhân viên quản lý
## Biểu đồ Usecase
## Biểu đồ hoạt động (AD)
## Biểu đồ tuần tự (SD)
## Biểu đồ trạng thái 
## Thiết kế CSDL
Với mô hình quan hệ như sau:
1. Hóa đơn ( mã hóa đơn, mã nhân viên, ngày lập hóa đơn, mã sản phẩm, số lượng, giá tiền giảm)
2. Chi tiết hóa đơn ( mã hóa đơn, mã sản phẩm, thành tiền, tổng tiền
3. Phiếu nhập kho ( mã phiếu nhập, ngày nhập, mã nhà cung cấp, mã nhân viên, mã sản phẩm, số lượng)
4. Chi tiết phiếu nhập (mã phiếu nhập, mã sản phẩm, thành tiền, tổng tiền)
5. Phiếu xuất kho ( mã phiếu xuất, ngày xuất, mã đại lý, mã nhân viên, mã sản phẩm, số lượng)
6. Chi tiết phiếu xuất ( mã phiếu xuất, mã sản phẩm, thành tiền, tổng tiền)
7. Chương trình khuyến mãi ( mã chương trình, tên chương trình, loại khuyến mãi, đối tượng áp dụng)
8. Chương trình khuyến mãi_Sản phẩm ( mã chương trình, mã sản phẩm, ngày bắt đầu, ngày kết thúc, giá tiền giảm)
9. Sản phẩm ( mã sản phẩm,mã loại sản phẩm, tên sản phẩm, tên loại sản phẩm, giá bán, đơn vị)
10. Phiếu đổi (mã phiếu đổi, mã hóa đơn, mã thẻ thành viên, mã sản phẩm, số lượng đổi, ngày lập phiếu, lý do đổi)
11. Phiếu trả (mã phiếu trả, mã hóa đơn, mã thẻ thành viên, mã sản phẩm, số lượng trả, ngày lập phiếu trả, lý do trả, số tiền trả khách)
12. Tài khoản (mã tài khoản, mã nhân viên, tên đăng nhập, mật khẩu, phân quyền)
13. Đại lý ( mã đại lý, tên đại lý, số điện thoại, địa chỉ, ngày hợp tác, ngày hết hạn, mô tả)
14. Khách hàng (mã khách hàng, mã thẻ thành viên, tên khách hàng, ngày sinh, giới tính, địa chỉ, số điện thoại, điểm tích lũy, mô tả)
15. Nhân viên (mã nhân viên, tên nhân viên, chức vụ, giới tính, ngày sinh, số điện thoại, địa chỉ, mô tả)
16. Nhà cung cấp (mã nhà cung cấp, tên nhà cung cấp, ngày hợp tác, ngày kết thúc, địa chỉ, số điện thoại, mô tả)
17. Loại sản phẩm (mã loại sản phẩm, tên loại sản phẩm, mã nhà cung cấp, mô tả)
## Thiết kế giao diện
https://www.figma.com/design/cFo6AoE4nqF7tJ1XpiFZNa/PTTKHT?node-id=0-1&p=f&t=0CPE5olE5PcamkhF-0
