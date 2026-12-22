# Landfall

| Competition | VCS CTF 2026 |
| ----------- | ------------ |
| Category    | Web Exploitation |

## Prerequisite

- PHP upload form + MySQL
- Second-order SQL injection through `original_filename`
- MySQL error-based extraction with `ExtractValue`

## Solution

Landfall là web challenge dạng photo gallery "MySecureGallery". Sau khi đăng ký và đăng nhập, người dùng có thể upload ảnh JPG/PNG, xem gallery và xoá ảnh. Form upload có file `photo`, field `description` và hidden `uploaded_by=1`; gallery hiển thị tên file gốc và nút Delete gọi `delete_photo.php` bằng `photo_id`.

![Trang đăng nhập](./assets/01-login.png)

![Form upload ảnh](./assets/02-upload.png)

Ảnh thật dùng để test trong các bước dưới: [yuwkaa.jpg](./assets/yuwkaa.jpg). Upload ảnh này thành công; gallery hiển thị đúng ảnh và tên file gốc:

![Gallery sau khi upload ảnh thật](./assets/03-gallery.png)

### Thử hướng upload shell

Chức năng chính là upload ảnh nên hướng đầu tiên là upload file PHP hoặc ảnh chứa code PHP để lấy shell.

- Đổi tên ảnh thật `yuwkaa.jpg` thành `yuwkaa.php` rồi upload: server trả `Error: Invalid file type. Only JPG and PNG images are allowed.`
- Thử double extension `yuwkaa.php.jpg`: upload thành công nhưng file được lưu với tên random `Public/photo_<uniqid>.jpg`; PHP không được thực thi.
- Thử ảnh polyglot: copy `yuwkaa.jpg` và nối thêm `<?php ... ?>` vào cuối file. Upload thành công; request tới file trả `Content-Type: image/jpeg`, đúng 539.379 byte và vẫn chứa đoạn PHP, tức server chỉ serve raw bytes.
- Không tìm thấy endpoint include ảnh hay file PHP nào được ghi ra webroot.

![Thử upload file có đuôi .php bị từ chối](./assets/04-upload-filter.png)

Kết quả: hướng upload ảnh để lấy shell bị chặn bởi allowlist extension và kiểm tra magic bytes; file được lưu random extension `.jpg/.png`.

### Từ `original_filename` đến SQL injection

Gallery hiển thị tên file gốc qua `original_filename`. Thử upload ảnh thật với tên file `yuwkaa'.php.jpg`: tên vẫn kết thúc bằng `.jpg`, nội dung là JPEG hợp lệ nên qua bước kiểm tra upload. Gallery hiện `Name: yuwkaa'.php.jpg`:

![Gallery sau khi upload tên chứa dấu nháy](./assets/05-gallery-quote.png)

Khi bấm Delete, response trả JSON có lỗi MySQL:

```text
You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '.php.jpg'' at line 1
```

![Alert MySQL syntax error khi xoá ảnh](./assets/06-sqli-error.png)

Lỗi chỉ xuất hiện ở bước xoá, không xảy ra ở bước upload. `original_filename` được lưu nguyên văn vào database và sau đó được ghép trực tiếp vào câu SQL xoá, nên dấu nháy đơn làm vỡ câu query. Đây là second-order SQL injection.

Trong lúc kiểm tra, lỗi khi gửi `description` quá dài cho thấy app dùng MySQL và `mysqli_stmt->execute()` ở câu insert (`Data too long for column 'caption'`, `upload.php:39`); các field như description/username không tạo lỗi SQL khi thử dấu nháy.

### Khai thác error-based với `ExtractValue`

Lỗi MySQL được trả trong field `message` của JSON nên dùng được error-based injection. Payload đặt trong tên file upload:

```text
x' OR (SELECT ExtractValue(1,CONCAT(0x7e,(<expr>))))#.jpg
```

Các phần chính:

- `x'` đóng chuỗi `original_filename` trong câu SQL xoá.
- `OR (SELECT ExtractValue(...))` chèn subquery vào điều kiện.
- `0x7e` là ký tự `~`; XPath bắt đầu bằng `~` không hợp lệ nên MySQL trả lỗi chứa dữ liệu sau dấu `~`.
- `#` comment phần còn lại của câu SQL (gồm `.jpg'`); đuôi cuối vẫn là `.jpg` để qua filter upload.

Mỗi bước đều dùng ảnh thật `yuwkaa.jpg`, đổi tên thành payload kết thúc bằng `.jpg`, upload, mở gallery rồi bấm Delete. Alert có dạng `XPATH syntax error: '~<dữ liệu>'`; phần sau dấu `~` là kết quả truy vấn:

Đầu tiên, `version()` cho biết MySQL `26.10.0`.

![Lấy version](./assets/07-sqli-version.png)

Tiếp theo, `DATABASE()` trả về database đang dùng `myappdb`.

![Lấy database](./assets/08-sqli-database.png)

Để lấy các bảng, payload dùng `GROUP_CONCAT(table_name)` từ `information_schema.tables` với `table_schema=DATABASE()`; kết quả là `flag,photos,users`.

![Lấy danh sách bảng](./assets/09-sqli-tables.png)

Tên cột của bảng `flag` lấy từ `information_schema.columns` (`0x666c6167` là hex của `flag`) cho ra `secret`.

![Lấy cột bảng flag](./assets/10-sqli-columns.png)

Cuối cùng, `SELECT secret FROM flag LIMIT 1` trả về flag `VCS{f41lIn9_L4nd_weq43jk1}`.

![Lấy flag](./assets/11-sqli-flag.png)

## Flag

```text
VCS{f41lIn9_L4nd_weq43jk1}
```

## Root cause và cách sửa

`delete_photo.php` ghép trực tiếp `original_filename` vào câu SQL xoá sau bước kiểm tra quyền sở hữu, trong khi câu insert lúc upload dùng prepared statement. Cần dùng prepared statement cho cả câu DELETE (hoặc chỉ xoá theo `photo_id` và user hiện tại), không ghép filename vào SQL; đồng thời tắt hiển thị lỗi database ra client.
