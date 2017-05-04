## demo 3
Demo cũng tương tự như Demo#2 tuy nhiên thiết kế theo kiến trúc Flux và cấu trúc thư mục app như sau

![see](https://github.com/UDPT-2017/seminar-react-flux-1312415-1312420/blob/master/images/image5.png)

Dựa vào kiến trúc flux

![see](https://github.com/UDPT-2017/seminar-react-flux-1312415-1312420/blob/master/images/image3.png)

Thay vì ta lưu dữ liệu todo trong state của ManagerList như ở Demo 2 ta tạo TodoStore lưu dữ liệu trong Store và cho truy xuất lấy hết todo hoặc tạo todo mới.
````
import {EventEmitter} from "events";
import Dispatcher from "../dispatcher/dispatcher";

class TodoStore extends EventEmitter {
    constructor() {
        super();
        this.todo = [];
    }

    createTodo(text) {
        this.todo.push(text);
        this.emit('change');
    }

    getAll() {
        return this.todo;
    }

}
const todoStore = new TodoStore;
```` 

Vậy mỗi lần ManagerList khởi tạo hay cập nhật sẽ lấy dữ liệu trực tiếp từ store
````
var TodoStore = require('../store/TodoStore');

class ListManager extends Component {
    constructor(props) {
        super(props);
        this.state = {
            items: TodoStore.getAll(),
            newItemText: ''
        }
    }
    getTodo() {
        this.setState({
            items: TodoStore.getAll(),
            newItemText: ''
        })
    }
.....
````
Tiếp theo ta tạo dispatcher từ Dispatcher của Flux
````
var Dispatcher = require('flux').Dispatcher;
var dispatcher = new Dispatcher;

module.exports = dispatcher;
````
Ta cũng tạo action và thêm 1 action "createTodo" giúp tạo todo và cho dispatcher dispatch action nếu như action được gọi
Action gồm 2 phần tử là loại action giúp phân biệt các action và dữ liệu cho action đó
````
import dispatcher from '../dispatcher/dispatcher';

export function createTodo(text) {
    dispatcher.dispatch({
        type: 'CREATE_TODO',
        text
    })
}
````
Quay về store ta phải đăng ký action handler để xử lý các action theo từng loại
````
Dispatcher.register(function (action) {
    switch (action.type) {
        case "CREATE_TODO": {
            todoStore.createTodo(action.text);
            return;
        }
    }
});
````
ta nhớ hàm createTodo nếu như todo của store được thêm vào thành công store sẽ phát tín hiệu change cho các component đang nghe store này
````
createTodo(text) {
        this.todo.push(text);
        this.emit('change');
    }
````
quay về ListManager nếu như 1 todo được submit thì ta gọi action để xử lý 
````
handleSubmit(e) {
        e.preventDefault();

        TodoAction.createTodo(this.state.newItemText);

    }
````
Ở ListManager ta thêm 1 listener sau khi ListManager render bằng componentDidMount() và bỏ listener bằng componentWillUnmount()
Listener này khi nhận được event change từ TodoStore sẽ cập nhập toàn bộ ListManager lấy toto từ Store
````
getTodo() {
        this.setState({
            items: TodoStore.getAll(),
            newItemText: ''
        })
    }

    componentDidMount() {
        TodoStore.on('change', this.getTodo.bind(this));
    }

    componentWillUnmount() {
        TodoStore.removeListener("change",this.getTodo.bind(this))
    }
````
Sau đó ta gán ListManager  cho id todo và todo2 giống như demo#2
### Kết luận 
Vậy thì todoApp cũng tương tự như Demo#2 tuy nhiên có sử dụng kiến trúc Flux và hoạt động như sau
ListManager lấy dữ liệu todo cho state từ TodoStore và listen theo Store nếu Store phát tín hiệu change

ListManager thêm 1 todo thì gọi cho Action, Action tạo 1 action mới với loại action là CREATE_TODO và dữ liệu là todo đó dispatch bằng Dispatcher, Dispatcher sẽ gọi hàm mà Store đã đăng ký để xử lý action, sau khi xử lý action đó Store sẽ phát tín hiệu "change" cho tất cả ListManager đang listen Store, ListManager nhận tín hiệu "change" sẽ cập nhập toàn bộ ListManager bằng cách lấy toto từ Store

## demo

![see](https://github.com/UDPT-2017/seminar-react-flux-1312415-1312420/blob/master/images/demo%233.gif).

Theo demo ta thấy 2 ListManager cùng cập nhật khi Store thay đổi

