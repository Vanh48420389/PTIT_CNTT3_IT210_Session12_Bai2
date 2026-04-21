Trong Spring Boot, khi thêm các thư viện thuộc hệ sinh thái Spring (và nhiều thư viện phổ biến khác), chúng ta thường không cần ghi rõ số phiên bản (version) nhờ vào cơ chế Dependency Management thông qua BOM (Bill of Materials).

Cụ thể:

Khi bạn tạo một dự án Spring Boot, nó thường kế thừa từ một cấu hình gốc (plugin org.springframework.boot). Cấu hình này chứa sẵn một danh sách khổng lồ các thư viện kèm theo số phiên bản đã được nhà phát hành (Spring) kiểm thử kỹ lưỡng để đảm bảo chúng tương thích hoàn toàn với nhau.

Việc này giúp lập trình viên tránh được "Dependency Hell" (xung đột phiên bản giữa các thư viện). Bạn chỉ cần khai báo tên thư viện, Spring Boot sẽ tự động "rút" phiên bản phù hợp nhất từ BOM ra để sử dụng. Trừ khi bạn có nhu cầu ép (override) dự án dùng một phiên bản cụ thể nào đó, nếu không, cách tốt nhất là để Spring Boot tự quản lý.