# Băng tải phân loại phôi theo hình dạng

Trong đồ án Cơ điện tử 2026, băng tải dùng hai trạm gạt để phân loại ba dạng phôi **tròn, vuông và tam giác**. Máy tính dùng Python và OpenCV để nhận dạng phôi qua camera. ESP32 nhận kết quả qua USB Serial, theo dõi vị trí phôi trên băng tải và điều khiển cơ cấu gạt tương ứng.

## Sơ đồ khối hệ thống

```mermaid
flowchart LR
    UI["Giao diện máy tính<br/>C# WinForms"] <-->|JSON| CV["Python và OpenCV<br/>Nhận dạng phôi"]
    CAM["Camera USB"] --> CV
    CV <-->|USB Serial<br/>115200 baud| MCU["ESP32<br/>Điều khiển<br/>chu trình"]
    IR["Cảm biến phôi<br/>IR buồng, E3F B,<br/>E3F A, IR cuối băng"] --> MCU
    HOME["4 công tắc KW12<br/>Vị trí gốc M0 – M3"] --> MCU
    STOP["Nút dừng máy"] --> MCU
    MCU -->|PWM| DRIVE["BTS7960 điều khiển<br/>động cơ băng tải"]
    MCU -->|PWM| FEED["M0 cấp phôi<br/>M1 chuyển phôi"]
    MCU -->|PWM| SORT["M2 gạt phôi tròn<br/>M3 gạt phôi vuông"]
    MCU --> LED["Vòng LED WS2812<br/>Chiếu sáng buồng chụp"]

    classDef control fill:#0f766e,stroke:#115e59,color:#fff,stroke-width:2px
    classDef input fill:#e7f2ff,stroke:#3972a8,color:#143653
    classDef output fill:#e5f6f1,stroke:#258270,color:#134d44
    classDef software fill:#f4f2ff,stroke:#7561bd,color:#372c64
    class MCU control
    class CAM,IR,HOME,STOP input
    class DRIVE,FEED,SORT,LED output
    class CV,UI software
```

ESP32 gửi yêu cầu chụp, trạng thái cảm biến và số đếm về máy tính. Theo chiều ngược lại, máy tính gửi lệnh vận hành và kết quả nhận dạng kèm mã chu trình để ESP32 ghép đúng kết quả với từng phôi.

## Đường đi của phôi

Servo **M0** đẩy từng phôi từ ống cấp vào buồng chụp. Khi cảm biến hồng ngoại xác nhận có phôi, ESP32 yêu cầu máy tính xử lý ảnh. Nếu kết quả nhận dạng hợp lệ và trên băng còn đủ chỗ, ESP32 điều khiển servo **M1** đẩy phôi lên băng tải.

Theo chiều chạy của băng tải, **trạm B nằm trước trạm A**.

| Phôi (tệp STEP) | Mã | Cách phân loại |
| --- | :---: | --- |
| [Tròn](Phôi%20phân%20loại/phôi%20tròn.step) | `C` | Khi phôi vừa đi qua cảm biến E3F B, M2 gạt phôi vào máng tại trạm B. |
| [Vuông](Phôi%20phân%20loại/phôi%20vuông.step) | `S` | Phôi đi qua trạm B. Khi phôi vừa đi qua cảm biến E3F A, M3 gạt phôi vào máng tại trạm A. |
| [Tam giác](Phôi%20phân%20loại/phôi%20tam%20giác.step) | `T` | Phôi đi thẳng qua cả hai trạm. Cảm biến hồng ngoại ở cuối băng xác nhận phôi đã đi qua. |

Băng tải chạy liên tục trong chu trình. Trong lúc ESP32 theo dõi tối đa hai phôi trên băng, máy tính có thể nhận dạng phôi tiếp theo trong buồng chụp.

## Lưu đồ thuật toán phân loại phôi

Người vận hành kiểm tra vùng nhận dạng trên ảnh camera, kết nối ESP32 rồi nhấn **Về gốc**. Khi cả bốn cơ cấu đã về gốc và đường đi của phôi trống, hệ thống sẵn sàng chạy (`READY`). Lưu đồ mô tả hành trình của một phôi. Mũi tên nét đứt cho biết lúc hệ thống có thể cấp phôi tiếp theo.

```mermaid
flowchart TD
    START(["Nhấn Chạy máy"]) --> FEED["M0 cấp phôi rồi thu về gốc<br/>Chờ 500 ms"]
    FEED --> PRESENT{"Có phôi trong<br/>buồng chụp?"}
    PRESENT -->|Không| DRAIN["Xử lý và đếm nốt<br/>các phôi trên băng"]
    DRAIN --> EMPTY(["Dừng máy<br/>NO_PART_IN_CHAMBER"])
    PRESENT -->|Có| VISION["Bỏ qua 5 khung hình đầu<br/>Tách nền và xét đường bao<br/>trên 7 khung tiếp theo"]
    VISION --> VOTE{"Ít nhất 6 khung<br/>cùng cho một mã<br/>C, S hoặc T?"}
    VOTE -->|Không| UNKNOWN(["Gửi mã U · Dừng máy<br/>VISION_UNKNOWN"])
    VOTE -->|Có| TRANSFER["Chờ băng tải đủ chỗ<br/>M1 chuyển phôi lên băng"]
    TRANSFER -.->|M1 về gốc<br/>và buồng trống| FEED
    TRANSFER --> SHAPE{"Mã phôi?"}
    SHAPE -->|C · Tròn| CIRCLE["Phôi vừa rời E3F B<br/>M2 gạt rồi thu về gốc"]
    SHAPE -->|S · Vuông| SQUARE["Phôi qua B rồi rời E3F A<br/>M3 gạt rồi thu về gốc"]
    SHAPE -->|T · Tam giác| TRIANGLE["Đi thẳng qua B và A<br/>Chờ phôi rời IR cuối băng"]
    CIRCLE --> CLEAR["Xác nhận các cảm biến<br/>trên tuyến đã báo trống"]
    SQUARE --> CLEAR
    TRIANGLE --> CLEAR
    CLEAR --> COUNT(["Tăng bộ đếm theo loại phôi"])

    classDef terminal fill:#0f766e,stroke:#115e59,color:#fff,stroke-width:2px
    classDef action fill:#e7f2ff,stroke:#3972a8,color:#143653
    classDef decision fill:#fff4d9,stroke:#ba7b19,color:#623805
    classDef fault fill:#ffebe9,stroke:#c94b45,color:#852a2a
    classDef route fill:#e5f6f1,stroke:#258270,color:#134d44
    class START,COUNT terminal
    class FEED,VISION,TRANSFER,CLEAR,DRAIN action
    class PRESENT,VOTE,SHAPE decision
    class EMPTY,UNKNOWN fault
    class CIRCLE,SQUARE,TRIANGLE route
```

Nếu phôi đi sai tuyến, cơ cấu không về gốc đúng hạn hoặc máy tính mất liên lạc với ESP32, bộ điều khiển dừng băng tải và báo lỗi. Sau khi xử lý nguyên nhân, người vận hành cần đưa các cơ cấu về gốc trước khi chạy lại.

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
