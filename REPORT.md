PHẦN 1: LÝ THUYẾT NGẮN (20 phút)
Viết câu trả lời ngắn gọn vào file REPORT.md trong thư mục bài làm.

C1: Internet & Web: Giải thích ngắn gọn điều gì xảy ra khi bạn gõ google.com vào trình duyệt và nhấn Enter? (Nhắc đến DNS và IP).
- Khi mình gõ google.com vào trình duyệt, trình duyệt sẽ kết nối với server thông qua dns để có được ip của google.com. Từ đó trình duyện gửi request để tải các dữ liệu của website. server sẽ trả dữ liệu về và trình duyệt sẽ render nó, cuối cùng là hiển thị lên màn hình để chúng ta có thể đọc được

C2: Git: Phân biệt git add và git commit. Tại sao chúng ta nên chia nhiều nhánh (branch) thay vì làm việc thẳng trên nhánh main/master?
- git add là thêm file vào trong git local ở máy mình, git commit là để xác nhận sự thay đổi git ở trên máy mình. 
- Chúng ta nên chia nhiều nhánh thay vì làm việc thẳng trên main/master để có thể tránh lỗi code khi cần sửa hoặc thêm chức năng mới cho code. 


C3: HTML: Tại sao nên dùng các thẻ ngữ nghĩa (semantic tags) như `<header>`, `<main>`, `<footer>` thay vì chỉ dùng toàn thẻ `<div>`?
- thẻ ngữ nghĩa không có tác dụng thay đổi cấu trúc của code nhưng nó giúp bố cục code mạch lạc, rõ ràng cho mình có thể dễ dàng đọc lại đoạn code để sửa sau này. <br>
`<header>` tiêu đề<br>
`<main>` nội dung chính<br>
`<footer>` thẻ ở dưới chân.<br>

C4: CSS: Phân biệt Margin và Padding. Nếu một phần tử có width: 100px, padding: 20px, border: 5px, thì tổng độ rộng thực tế nó chiếm trên màn hình là bao nhiêu (theo Box Model chuẩn)?
- Margin là thay đổi khoảng cách bên ngoài elements, không làm ảnh hưởng đến kích cỡ của elements mà chỉ đẩy khoảng cách giữa các box
- Padding là thay đổi khoảng cách bên trong elements, khoảng trống giữa nội dung và viền, có thể ảnh hưởng đến kích cỡ của box và elements.
- Nếu một phần tử có width: 100px, padding: 20px, border: 5px, thì tổng độ rộng thực tế nó chiếm trên màn hình <br>
width = content là 100px<br>
padding ở 2 bên là 20x2 = 40px<br>
border ở 2 bên là  5x2 = 10px<br>
vậy độ rộng thực tế nó chiếm trên màn hình là 150px
