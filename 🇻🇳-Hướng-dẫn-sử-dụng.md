# Giới thiệu

Trang này sẽ hướng dẫn bạn cách kết nối thiết bị Android và sử dụng nyaadenwa.

### Một số từ ngữ

Trong hướng dẫn này. Chúng tôi sẽ gọi tắt một số từ ngữ để bạn đọc thấy ngắn gọn hơn:

- Thiết bị cần quản lí chạy Android (điện thoại, máy tính bảng,...) sẽ gọi là **Thiết bị A**.
- Thiết bị dùng để quản lí thiết bị cần quản lí (điều khiển,...) (máy tính, laptop, điện thoại B, máy tính bảng B,...) sẽ gọi là **Thiết bị B**

## 0. Chuẩn bị

Để kết nối được thiết bị Android của bạn vào nyaadenwa. Bạn cần chuẩn bị một số thứ cơ bản sau đây:

- Thiết bị cần quản lí phải chạy hệ điều hành Android phiên bản 5.0 (API 21) trở lên.
- Dây cáp USB để kết nối thiết bị cần quản lí tới thiết bị chính.
- Trình duyệt hỗ trợ [WebUSB](https://caniuse.com/webusb). Khuyến khích bạn sử dụng các trình duyệt như Google Chrome, Microsoft Edge,... (hoặc các trình duyệt dựa trên Chromium) và đang ở phiên bản mới nhất.

## 1. Kích hoạt chế độ gỡ lỗi trên thiết bị A

Tuỳ vào một số thiết bị, nhưng cách bật đều chung giống nhau.

- Bước 1: Truy cập vào **Cài đặt > Thông tin thiết bị**

  ![qemu-system-x86_64_1nwfSSRe1a](https://github.com/user-attachments/assets/4f6bd763-8413-481b-b132-946f0341b886)

- Bước 2: Kéo xuống phần **Số hiệu bản dựng**, sau đó nhấn liên tục như ảnh cho đến khi hiện **Bạn đã là nhà phát triển!**

  ![qemu-system-x86_64_a1hCKF6BCW](https://github.com/user-attachments/assets/f368eb0f-5620-4f89-8aeb-5a7a2d46ed27)

- Bước 3: Quay lại Cài đặt > chọn **Hệ thống > Tuỳ chọn cho nhà phát triển**

  ![qemu-system-x86_64_IGW3QwX8Z8](https://github.com/user-attachments/assets/18455f7a-f721-443b-9857-d1b5f5f8d99f)
  ![qemu-system-x86_64_LnnTGTU6oN](https://github.com/user-attachments/assets/9f10b198-2f53-4e0c-b966-0e9e68ba594c)

- Bước 4: Kéo xuống tìm **Gỡ lỗi USB** sau đó bật (Nếu nó hiện thông báo chỉ việc nhấn OK)

  ![qemu-system-x86_64_mLxzN3jVrR](https://github.com/user-attachments/assets/ca60d5de-92ec-4ec8-bb75-974a79b0201b)

## 2. Cắm cáp USB từ thiết bị A vào thiết bị B

Sử dụng dây cáp USB (có hỗ trợ truyền dữ liệu) để kết nối từ điện thoại vào máy tính.

## 3. Kết nối

- Truy cập vào trang web [`nyaadenwa.michioxd.ch`](https://nyaadenwa.michioxd.ch). Sau đó nhấn vào biểu tượng hình hamburger như hình

  ![chrome_ViN11Krvm0](https://github.com/user-attachments/assets/a698fcc7-7dd7-40a8-8439-37e1691e962f)

- Nhấn **Thêm thiết bị** > **USB**. Sau đó chọn thiết bị mà bạn vừa kết nối

  ![chrome_t3lW4stvj5](https://github.com/user-attachments/assets/5068fe73-3032-49f5-a6b9-353a1295a119)

- Sau đó mở thiết bị bạn vừa thêm 

  ![chrome_5IX8SMEJ8V](https://github.com/user-attachments/assets/280d783b-9e91-4f4b-a0e8-a6a1bed3b664)

- Nếu hiện như này. Có thể máy bạn đang chạy phần mềm `adb` hoặc các ứng dụng tương tự (như các ứng dụng sync của hãng hoặc Android Studio). Hãy thử tắt nó, sau đó thử thử gõ lệnh `adb kill-server` trong terminal để tắt `adb`.

  ![chrome_A62dWY9hDx](https://github.com/user-attachments/assets/bd274f05-85f0-4040-9295-3edee7a03451)

- Sau đó trên thiết bị A, hãy nhấn **Cho phép**

  ![Screenshot_20250518-2021502](https://github.com/user-attachments/assets/42f5e444-486a-42de-9290-2fa958f440a3)

- Vậy là đã kết nối xong!