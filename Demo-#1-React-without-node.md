## demo1
Ta sử dụng CDN của React ,dom và Babel thay vì download bằng npm 
Ta biên dịch phần javascript Xml của React thành javascript bình thường mà browser có thể đọc được thông qua babel và tạo component đầu tiên sau đó render nó cho id "buttonhere"<div id="buttonhere"></div>
````
<div id="buttonhere"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.4.2/react.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/15.4.2/react-dom.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.23/browser.min.js"></script>
<script type="text/babel">
    var btnStyle = {
        background: "pink"
    };
    class PinkButton extends React.Component{
        onClick(e) {
            alert('hello');
        }
        render() {
            return (
                    <button onClick={this.onClick} style={btnStyle}> Click me</button>
            )
        }
    };
    ReactDOM.render(<PinkButton />, document.getElementById("buttonhere"));
</script>
````
Vậy là đã có thể ứng dụng react vào html thông qua biên dịch của babel, tuy nhiên mỗi lần reload browser thì babel lại phải biên dịch script của react nên tốc độ bị hạn chế rõ rệt nếu sau này bạn viết nhiều component hơn nữa nên ở demo 2 sẽ chỉ cách biên dịch react hiệu quả hơn 