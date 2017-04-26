# Welcome to the seminar-react-flux-1312415-1312420 wiki!
# REACT
## React là gì?
* React là 1 thư viện JavaScript được phát triển bởi facebook dùng để xây dựng giao diện người dùng. React không phải là 1 framework MVC mà chỉ là View. React không thể một mình xây dựng 1 web app chỉ dùng react
## Ưu điểm của react
* Dễ dàng biết được components sẽ render gì
* Dễ dàng sử dụng cả JS và Html
* React rất nhanh không sử dụng DOM mà sử dụng virtual DOM
* Có extension giúp debug dễ hơn
* Dễ đọc và hiểu các views
* Nếu trang web cần cập nhật dữ liệu nhiều hoặc là dữ liệu  thời gian thật thì React rất hiệu quả
* Component được tái sử dụng nhiều lần
* Sau khi hiểu về react thì tốc độ việc phát triển ứng dụng sẽ được cải thiện
## Component là gì?
* Component giúp giao diện tách thành các khối cách biệt và có thể tái sử dụng
* Tạo bởi “React.createClass()” hoặc “extends React.Component” ![see](https://github.com/UDPT-2017/seminar-react-flux-1312415-1312420/blob/master/images/image1.png).
## Props và State
* Props được đẩy xuống từ parent component và chứa dữ liệu của component 
* State chứa trạng thái của component
* Nếu component xác nhận state đã thay đổi component sẽ xác nhận lại bằng cách            re-render component
* Props được tiếp cận thông qua “this.props” và state qua “this.state”
![see](https://github.com/UDPT-2017/seminar-react-flux-1312415-1312420/blob/master/images/image2.png).
## Virtual DOM
* Được sử dụng để làm tăng tính hiệu quả cho việc re-render DOM
* Chỉ re-render khi state thay đổi
* Sử dụng 2 cây ảo (mới và cũ) để tìm điểm khác biệt và cập nhật DOM thật
* Không cập nhật toàn bộ component trong DOM mà chỉ tính toán và cập nhật 1 phần
# FLUX
## Flux là gì
* Flux là 1 kiến trúc ứng dụng javascript, không phải là 1 framework
* Flux gồm các thành phần chính sau: Action , Dispatcher, Stores, view
### 1 kiến trúc flux đơn giản
![see](https://github.com/UDPT-2017/seminar-react-flux-1312415-1312420/blob/master/images/image3.png).
### 1 kiến trúc flux phức tạp hơn
![see](https://github.com/UDPT-2017/seminar-react-flux-1312415-1312420/blob/master/images/image4.png).
## Dispatcher
* Dispatcher  quản lý tất cả dòng dữ liệu
* Dùng để đăng ký các hàm callback mà  Store đăng ký 
* Có Action mới thì các hàm callback sẽ được gọị
## Store
* Chứa tất cả các State và Logic của ứng dụng
* Đăng ký hàm callback với dispatcher
* Hàm callback nhận tham số là 1 action
## Action và Action creator
* Action được tạo bằng hoạt động cần xử lý
* Action là Object Javascript chứa loại action và dữ liệu
* Store sử dụng loại action để phân biệt giữa các action
* Action creator là phương thức dùng để tạo action
## View
* View là react component 
* Sử dụng Store để lấy dữ liệu và nghe những thông báo thay đổi của store 
* Bảo đảm dữ liệu chảy theo 1 chiều và cập nhật những component con nếu store thay đổi 
