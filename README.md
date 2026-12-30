# Băng tải phân loại phôi theo hình dạng

Trong đồ án Cơ điện tử 2026, băng tải dùng hai trạm gạt để phân loại ba dạng phôi **tròn, vuông và tam giác**. Máy tính dùng Python và OpenCV để nhận dạng phôi qua camera. ESP32 nhận kết quả qua USB Serial, theo dõi vị trí phôi trên băng tải và điều khiển cơ cấu gạt tương ứng.

## Đường đi của phôi

Servo **M0** đẩy từng phôi từ ống cấp vào buồng chụp. Khi cảm biến hồng ngoại xác nhận có phôi, ESP32 yêu cầu máy tính xử lý ảnh. Nếu kết quả nhận dạng hợp lệ và trên băng còn đủ chỗ, ESP32 điều khiển servo **M1** đẩy phôi lên băng tải.

Theo chiều chạy của băng tải, **trạm B nằm trước trạm A**.

| Phôi (tệp STEP) | Mã | Cách phân loại |
| --- | :---: | --- |
| [Tròn](Phôi%20phân%20loại/phôi%20tròn.step) | `C` | Khi phôi vừa đi qua cảm biến E3F B, M2 gạt phôi vào máng tại trạm B. |
| [Vuông](Phôi%20phân%20loại/phôi%20vuông.step) | `S` | Phôi đi qua trạm B. Khi phôi vừa đi qua cảm biến E3F A, M3 gạt phôi vào máng tại trạm A. |
| [Tam giác](Phôi%20phân%20loại/phôi%20tam%20giác.step) | `T` | Phôi đi thẳng qua cả hai trạm. Cảm biến hồng ngoại ở cuối băng xác nhận phôi đã đi qua. |

Băng tải chạy liên tục trong chu trình. Trong lúc ESP32 theo dõi tối đa hai phôi trên băng, máy tính có thể nhận dạng phôi tiếp theo trong buồng chụp.

## Nhận dạng và giám sát

Camera USB ghi hình phôi dưới ánh sáng của vòng LED WS2812. Trong vùng nhận dạng (ROI), OpenCV tách phôi khỏi nền rồi phân tích đường bao, số đỉnh và độ tròn. Theo cấu hình hiện tại, ít nhất **6 trong 7 khung hình** phải cho cùng một kết quả hợp lệ. Nếu chưa xác định được hình dạng, máy tính gửi mã `U` và ESP32 dừng máy với lỗi `VISION_UNKNOWN`.

Giao diện C# WinForms hiển thị hình ảnh camera, trạng thái các cảm biến và bốn công tắc hành trình KW12. Người vận hành có thể chỉnh vùng nhận dạng, đưa cơ cấu về gốc, chạy hoặc dừng máy. Phần mềm cho phép xuất báo cáo HTML và lưu nhật ký dưới dạng [Excel](nhat_ky_Excel.xlsx) hoặc CSV.

Biểu đồ thể hiện tỷ lệ từng loại phôi theo số chu trình đã hoàn tất. Với phôi tròn và vuông, ESP32 tăng bộ đếm khi cơ cấu gạt đã thu về và các cảm biến trên tuyến báo trống. Hai thùng nhận phôi này chưa có cảm biến xác nhận phôi rơi vào thùng.

![Giao diện điều khiển khi chưa kết nối camera và ESP32](docs/giao-dien-bang-tai.png)

## Thiết kế cơ khí

| [Ống cấp phôi](ống%20cấp%20phôi/) | [Bánh răng và thanh đẩy](Bánh%20răng%20-%20thanh%20đẩy/) | [Máng trượt phôi](máng%20trượt%20phôi/) |
| :---: | :---: | :---: |
| ![Mô hình ống cấp phôi](ống%20cấp%20phôi/ống%20cấp%20phôi%203D.PNG) | ![Các chi tiết của cơ cấu đẩy](Bánh%20răng%20-%20thanh%20đẩy/Bánh%20răng%20-%20thanh%20đẩy%203D%20Solid.PNG) | ![Mô hình máng trượt](máng%20trượt%20phôi/máng%20trượt%203D.PNG) |
| [Bản vẽ 2D (PDF)](ống%20cấp%20phôi/ống%20cấp%20phôi%202D.pdf) | [Bản vẽ 2D (SOLIDWORKS)](Bánh%20răng%20-%20thanh%20đẩy/Bánh%20răng%20-%20thanh%20đẩy%202D.SLDDRW) | [Bản vẽ 2D (PDF)](máng%20trượt%20phôi/máng%20trượt%202D.pdf) |

## Mã nguồn và cách mở dự án

Tải hai tệp ZIP và giải nén vào cùng một thư mục. Giữ nguyên cấu trúc thư mục bên trong từng gói.

| Gói mã nguồn | Cách mở |
| --- | --- |
| [CODE ĐIỀU KHIỂN.zip](CODE%20ĐIỀU%20KHIỂN.zip) | Mở `Firmware/Conveyor/Conveyor.ino` trong Arduino IDE với Arduino-ESP32 3.x. Xem sơ đồ chân trong `BANG_CHAN_VA_DAU_NOI.md` và thông số điều khiển trong `Firmware/Conveyor/Config.h`. |
| [GIAO DIEN BANG TAI.zip](GIAO%20DIEN%20BANG%20TAI.zip) | Mở `BangTai.sln` bằng Visual Studio 2022 với .NET Framework 4.8 hoặc chạy bản đã biên dịch bằng `MO_GIAO_DIEN.cmd`. Mã xử lý ảnh và giao tiếp với ESP32 nằm trong thư mục `Python/`. |

**Khi chuyển sang máy khác**, kiểm tra đường dẫn `PythonExecutable` trong `WinForms/PythonBridge.cs`. Nếu đường dẫn này khác vị trí cài Python, hãy sửa lại và biên dịch lại giao diện. Danh sách thư viện cần dùng nằm trong `Python/requirements.txt`.
