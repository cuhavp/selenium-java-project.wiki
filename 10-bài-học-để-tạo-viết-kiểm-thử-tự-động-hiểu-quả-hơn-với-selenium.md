## 1. Hạn chế sử dụng **Sleep**
```java
driver = webdriver.Chrome()
driver.get(“https://www.testingvn.com/")
 
time.sleep(5000)
```
Selenium có 3 cách sử wait: 
- 👎 Implicit wait (chờ "cứng")
```java
driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);

```
- 👍 Explicit wait (chờ "mềm" )

```java
try:
 element_present = EC.presence_of_element_located((By.LINK_TEXT, ‘Sitemap’))
 WebDriverWait(driver, timeout).until(element_present)
except TimeoutException:
 print(“Timed out while waiting for page to load”)
```

- 👍 Fluent wait( dạng cải tiến của chờ "mềm")


## 2. Đặt tên test case & test suite thích hợp

Khi làm việc theo nhóm, có những trường hợp các thành viên trong nhóm của bạn có thể được yêu cầu  tiến những test case mà bạn đã viết. Nếu bạn  lại một test case sau một vài tháng, bạn có thể không tìm ra mục đích của test case cho đến khi bạn thực hiện đầy đủ.

Nếu một số  case không thành công trong giai đoạn thực thi, bạn sẽ dễ dàng tìm ra chức năng nào bị hỏng bằng cách chỉ cần xem nhanh tên test case. Những vấn đề này có thể dễ dàng được khắc phục bằng cách đặt tên cho các trường hợp thử nghiệm theo cách mà chúng có thể tự giải thích để cả bạn và đồng đội của bạn đều không mất thời gian cuộn qua việc triển khai một cách không cần thiết.

## 3. Set the Browser Zoom Level to 100 percent

Cái này là lỗi dẫn đến bạn mở browser lên mà không thực thi được các bước trong test case và lỗi này thường gặp đối với IE.

## 4. Maximize the Browser Window

Lỗi này có thể  dẫn đến việc bạn chụp màn hình ko hết hoặc là nếu trang web ko được xây dựng theo Responsive thì selenium cũng ko tìm thấy đối tượng.

## 5. Xác định Locator tốt nhất có thể

Các bước để tìm ra được locator nào tốt nhất theo thứ tự:
- Tìm các locator có thể làm được việc bạn muốn.
- Dựa vào danh sách đó chọn locator nào linh hoạt nhất
- Dựa vào đó chọn locator mà chính nó có thể mô tả được đối tượng mà bạn đang lấy.
- Chọn cái nào ngắn nhất trong số đó

## 6. Xác định chiến lược đối với kiểm thử trên nhiều browsers (cross browser testing)

Nếu dự án của bạn phải thực hiện việc kiểm thử trên nhiều browsers khác nhau, thì việc đầu tiên là xác định đâu là main browser. Main browser là browser mà người dùng sử dụng nhiều nhất.Thông số này có thể lấy được từ rất nhiều nguồn.
Sau khi có main browser thì bạn nên tập trung viết test case tự trọng trên đó là chủ yếu sau đó chia theo từng giai đoạn (phase). Đem những test case đã viết trên main browser chạy trên các trình  duyệt còn lại.

## 7. Logging và reporting

Đây là yếu tố quan trọng giúp team bạn xác định được lỗi đến từ đâu khi run các test case automation. Không cần tạo ra quá nhiều log dẫn tới rối rắm và quá nhiều thông tin. Thông thường bạn nên chụp lại màn hình khi test case lỗi đồng thời ghi là log dòng code bị lỗi xem nó đến từ việc thay đổi đối tượng hay tự hệ thống đang có lỗi thật hoặc là do cách bạn viết code chưa có tối ưu.

## 8. Sự dụng Design pattern và cách nguyên tắc viết code (Coding Standard)

Cách này dùng bạn dễ dàng sữa chữa sau này cũng như dễ đọc dễ làm theo và dễ review code của bạn khác. Để làm việc này bạn cần có  kinh nghiệm lập trình và tránh lạm dùng quá nhiều kỹ thuật viết code vì như thế bạn sẽ làm tăng độ phức tạp dẫn tới sau này bạn ko biết sửa như thế nào. 👍 

## 9. Thử kết hợp BDD framework

rất nhiều dự án đang làm theo cách này, ưu điểm là dễ đọc và hiểu được nội dung của test case.


## 10. Xác định 1 cấu trúc chung cho các framwork

Cấu trúc giúp cho người khác dễ sử dụng framework mà bạn tạo ra cũng như tối ưu được phần sửa chữa cho sau này.
