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
ListItem nhận các prop items của component bên trên đổ xuống và với mỗi items trả về 1 ListItem với text là text của item đó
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

