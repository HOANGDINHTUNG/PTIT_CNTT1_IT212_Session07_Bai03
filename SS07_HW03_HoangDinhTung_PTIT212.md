# MÔN HỌC: AI APPLICATION IN ACTION

# BÀI TẬP VỀ NHÀ SESSION 07 - HW 03

# HỌC VIÊN: HOÀNG ĐÌNH TÙNG - PTIT212

---

# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

## 1. Phân tích các vi phạm Clean Code của mã nguồn ban đầu

Đoạn mã thô chứa hàng loạt "Mùi code" (Code Smells) điển hình cần khử ngay:

- **Tên biến lười biếng (Poor Naming Conventions):** Đặt tên biến tối nghĩa, viết tắt 1 chữ cái (`f`, `out`, `r`, `l`, `t`, `p`, `w`, `amt`). Điều này gây ức chế cho người đọc và người bảo trì sau này vì không thể hiểu biến này đại diện cho cái gì nếu không dò từng dòng.
- **Vi phạm SRP (Nguyên lý Đơn trách nhiệm):** Hàm `gen` ôm đồm 3 việc cùng lúc: Open/Read File IO -> Tính toán phân tích nghiệp vụ (Parse, lọc trạng thái, cộng dồn) -> Ghi xuất File Output. Nếu sau này ta muốn thay đổi cách xuất (ví dụ xuất ra CSV thay vì TXT) hoặc đọc từ DB thay vì File, toàn bộ hàm sẽ vỡ nát.
- **Throw Exception mù quáng:** Việc ném phăng lệnh `throws Exception` lên chữ ký hàm thay vì bắt từng lỗi IO hay ép kiểu cụ thể (NumberFormatException) khiến chương trình quá mỏng manh. Khi có 1 dòng dữ liệu hỏng, ứng dụng sẽ sập ngay lập tức thay vì bỏ qua.
- **Tài nguyên mở hớ hênh (Resource Leak):** Không dùng khối `try-with-resources`. Phương thức `.close()` bị gọi tay thủ công. Nếu Exception nổ giữa chừng, BufferReader và File I/O sẽ bị kẹt không bao giờ được giải phóng (Memory/File lock leak).
- **Hardcode và Blind Logging:** Sử dụng `System.out.println` làm giảm hiệu năng I/O ngầm của Console và không định tuyến file log được. Hardcode `System.out` "COMPLETED" và số "100" không chuẩn chỉ cho Production.

## 2. Chi tiết Thiết kế Chuỗi 3 Prompt Cải tiến (Refinement Chain)

> **Vòng 1 (Robustness - Tăng cường phòng thủ):**
> "Chào bạn, hãy refactor phương thức `gen(String f, String out)` của lớp `ReportGenerator`.
>
> 1. Thay thế câu lệnh `.close()` thủ công bằng cú pháp tự đóng (Try-with-Resources).
> 2. Bọc thân vòng lặp đọc dòng trong khối `Try-Catch` hẹp để đón `NumberFormatException`. Nếu 1 dòng dữ liệu bị hỏng định dạng số tiền, hãy bỏ qua nó và đọc tiếp dòng sau, tuyệt đối không được làm luồng chính bị sập."

> **Vòng 2 (Clean Code & SRP - Tách lớp và Minh bạch hóa):**
> "Đã an toàn hơn. Giờ tôi cần chuẩn hóa kiến trúc bù nhìn đó thành Clean Code chuẩn:
>
> 1. **Khử viết tắt:** Thay tên tất cả các biến 1 chữ (`f`, `out`, `r`, `l`, `t`, `p`...) thành chuỗi từ vựng rõ ý nghĩa (như `inputFile`, `outputFile`, `reader`, `line`, `totalAmount`, `parts`).
> 2. **Phá vỡ khối Monolithic (SRP):** Hàm `gen(...)` đang gánh quá nhiều việc. Hãy chẻ đứng lớp này thành 3 nhiệm vụ (Hàm) riêng biệt:
>    - Hàm `parseOrdersFromFile(...)` để xử lý đọc và lấy list.
>    - Hàm `calculateTotal(...)` để xử lý nghiệp vụ toán.
>    - Hàm `exportReport(...)` để phụ trách ghi File kết quả."

> **Vòng 3 (Logging & Context Tuning - Trưởng thành hóa Enterprise):**
> "Kiến trúc giờ rất đẹp mắt. Yêu cầu cuối cùng:
>
> 1. Xóa sổ triệt để lệnh `System.out.println()`. Hãy tích hợp cấu trúc `@Slf4j` (của Lombok) thay thế vào đó và phân cấp sử dụng `log.info` cho thành công, `log.warn` khi dòng lệnh hỏng định dạng số.
> 2. Hardcode chữ `COMPLETED` và Hạn ngức tiền `100` trong ruột hàm tính toán phải được vứt ra thành tham số phụ thuộc cấu hình (Constants) hoặc chèn thẳng qua đối số linh động (Configuration Params).
>    Trình bày toàn bộ mã nguồn Java sau bước này."

## 3. Mã nguồn Java hoàn chỉnh sau 3 vòng tối ưu (Do AI cung cấp)

> **PHẢN HỒI TỪ AI:**
> Dưới đây là lớp ReportGenerator đã được "lột xác" hoàn toàn, đáp ứng trọn vẹn sự Clean Code, Thread-safe IO, Tính đơn trách nhiệm và cơ chế Logging sắc bén.
>
> ```java
> import lombok.extern.slf4j.Slf4j;
> import java.io.*;
> import java.util.ArrayList;
> import java.util.List;
>
> @Slf4j
> public class ReportGenerator {
>
>     // Rút Magic Number/String ra Constant hoặc Configuration
>     private static final String TARGET_STATUS = "COMPLETED";
>     private static final double MINIMUM_AMOUNT_THRESHOLD = 100.0;
>
>     /**
>      * Hàm đóng vai trò Nhạc trưởng (Orchestrator)
>      */
>     public void generateReport(String inputFilePath, String outputFilePath) {
>         log.info("BẮT ĐẦU xử lý báo cáo. File đầu vào: {}", inputFilePath);
>
>         List<String> validOrderIds = new ArrayList<>();
>         double totalAmount = parseOrderData(inputFilePath, validOrderIds);
>
>         if (totalAmount > 0 || !validOrderIds.isEmpty()) {
>             exportReportData(outputFilePath, totalAmount, validOrderIds);
>         } else {
>             log.warn("CẢNH BÁO: Không có dữ liệu hợp lệ nào được sinh ra từ file.");
>         }
>
>         log.info("HOÀN TẤT quá trình xuất báo cáo tới: {}", outputFilePath);
>     }
>
>     /**
>      * Trách nhiệm 1 (Đọc tệp tin và bóc tách dữ liệu)
>      * Try-With-Resources tự động quét rác tài nguyên IO mà không cần `.close()`
>      */
>     private double parseOrderData(String inputFilePath, List<String> validOrderIdsOut) {
>         double totalValidAmount = 0.0;
>
>         try (BufferedReader reader = new BufferedReader(new FileReader(inputFilePath))) {
>             String currentLine;
>
>             while ((currentLine = reader.readLine()) != null) {
>                 String[] rowParts = currentLine.split(",");
>
>                 // Bỏ qua dòng thiếu tham số
>                 if (rowParts.length < 3) continue;
>
>                 String orderId = rowParts[0];
>                 String amountString = rowParts[1];
>                 String orderStatus = rowParts[2];
>
>                 // Chặn lỗi vỡ luồng bằng Local Try-Catch
>                 try {
>                     if (TARGET_STATUS.equalsIgnoreCase(orderStatus)) {
>                         double parsedAmount = Double.parseDouble(amountString);
>
>                         if (parsedAmount > MINIMUM_AMOUNT_THRESHOLD) {
>                             totalValidAmount += parsedAmount;
>                             validOrderIdsOut.add(orderId);
>                         }
>                     }
>                 } catch (NumberFormatException e) {
>                     log.warn("BỎ QUA Giao dịch [ID: {}]. Số tiền [{}] lỗi Format chữ cái.", orderId, amountString);
>                 }
>             }
>
>         } catch (IOException e) {
>             log.error("LỖI IO (File In): Hệ thống không thể đọc tệp {} - Chi tiết: {}", inputFilePath, e.getMessage());
>         }
>
>         return totalValidAmount;
>     }
>
>     /**
>      * Trách nhiệm 2 (Ghi tệp tin kết quả)
>      */
>     private void exportReportData(String outputFilePath, double accumulatedTotal, List<String> targetOrderIds) {
>         try (PrintWriter writer = new PrintWriter(new FileWriter(outputFilePath))) {
>
>             writer.println("Tổng Doanh Thu Hợp Lệ: " + accumulatedTotal);
>             writer.println("--- Danh sách vé Giao dịch xuất xưởng ---");
>
>             for (String orderId : targetOrderIds) {
>                 writer.println("Mã Đơn hàng: " + orderId);
>             }
>
>             log.info("Thành công - Đã đẩy {} bản ghi xuống tệp tin.", targetOrderIds.size());
>
>         } catch (IOException e) {
>             log.error("LỖI IO (File Out): Không thể ghi xuất file tới {} - Chi tiết: {}", outputFilePath, e.getMessage());
>         }
>     }
> }
> ```
