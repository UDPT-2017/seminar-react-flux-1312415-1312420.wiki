## demo 2
Với demo này ta sử dụng npm để tạo package.json và download các gói cần thiết để biên dịch script react
````
"dependencies": {
    "babel-preset-react": "^6.23.0",
    "babelify": "^7.3.0",
    "react": "^15.4.2",
    "react-dom": "^15.4.2",
    "watchify": "^3.9.0",
    "babel-preset-react-es2015": "^1.2.0"
  }
```` 
ở phần script ta tạo 1 lệnh để biên dịch script react
````
"scripts": {
    "start": "watchify src/main.jsx -v -t [ babelify --presets [ es2015 react] ] -o public/js/main.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  }
````
với câu lệnh trên mỗi lần ta gõ npm start thì npm sẽ thực hiện câu lệnh trên và câu lệnh dịch script của react ở src/main.jsx và trả về script ở public/js/main.js. Script này browser có thể đọc 1 cách dễ dàng và mỗi lần file src/main.jsx thay đổi thì npm sẽ lại tự động biên dịch thông qua watchify 

App này có 3 component gồm ListManager, List, ListItem
### ListItem
ListItem nhận 1 prop text của component bên trên đổ xuống và trả về xml h4 của chuỗi text đó
````
class List extends React.Component{
   render () {
       var createItem = function (text, index) {
           return <ListItem key={index + text} text={text}/>
       };
       return ( <ul>{this.props.items.map(createItem)}</ul>);
   }

}
````
#### List
ListItem nhận các prop items của component bên trên đổ xuống và với mỗi item trả về 1 ListItem và đổ vào đó text là item đó
````
class List extends React.Component{
   render () {
       var createItem = function (text, index) {
           return <ListItem key={index + text} text={text}/>
       };
       return ( <ul>{this.props.items.map(createItem)}</ul>);
   }

}
```` 
### ListManager
ListManager gồm có props là title và state là chuỗi items và biến newItemText, List Manager trả về 1 h3 của title của props, 1 form và 1 component List với props là items của ListManager. Mỗi khi form submit thì state sẽ chèn thêm dữ liệu vào items và thực hiện setState để reRender toàn bộ component ListManager khi đó List cũng sẽ được update do items đã thay đổi
````
constructor(props){
        super(props);
        this.state = {
            items: [],
            newItemText: ''
        }
    }
    onChange(e) {
        this.setState({newItemText: e.target.value});
    }
    handleSubmit(e) {
        e.preventDefault();

        var currentItems = this.state.items;
        currentItems.push(this.state.newItemText);
        this.setState({items: currentItems, newItemText:''});
    }
    render() {
        return (
            <div>
                <h3>{this.props.title}</h3>
                <form onSubmit={this.handleSubmit.bind(this)}>
                    <input onChange={this.onChange.bind(this)} value={this.state.newItemText} />
                    <button>Add</button>
                </form>
                <List items={this.state.items}/>
            </div>
        )
    }
````
sau đó ta gán component ListManager cho id todo1 và todo2 đổ vào dữ liệu props title cho mỗi component
````
ReactDOM.render(<ListManager title="todo"/>, document.getElementById('todo'));
ReactDOM.render(<ListManager title="todo2"/>, document.getElementById('todo2'));
````
sau đó trên trang view ta có thể sử dụng chỉ việc gọi id
````
    <div id="todo">

    </div>
    <div id="todo2">

    </div>
````
### DEMO

![see](https://github.com/UDPT-2017/seminar-react-flux-1312415-1312420/blob/master/images/demo%232.gif).


Ta có thể thấy React giúp tái sử dụng các component dễ dàng tuy nhiên 2 component là riêng biệt không có liên lạc với nhau mặc dù cùng xử lý todo, ta sẽ xử lý vấn đề này bằng kiến trúc Flux ở demo 3