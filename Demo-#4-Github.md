demo này cũng tương tự như Todo với Flux tuy nhiên store sẽ sử dụng Ajax để gọi tới API của github để lấy dữ liệu và app này cũng có sử dụng react router v4, kết hợp với Express

## Ajax
ở Store của app này sử dụng 2 hàm ajax để lấy dữ liệu người dùng và lấy các repository của người dùng 
````
 getUserData() {
        $.ajax({
            url: 'https://api.github.com/users/' + this.user.userName + '?client_id=' + this.defaultProps.clientId + '&client_secret=' + this.defaultProps.clientSecret,
            dataType: "json",
            cache: false,
            async: false,
            success: function (data) {
                this.user.userData = data;
            }.bind(this),
            error: function (xhr, status, err) {
                this.user.userData = null;
                alert(err);
            }.bind(this)
        });
    }

    getUserRepos() {
        $.ajax({
            url: 'https://api.github.com/users/' + this.user.userName + '/repos?per_pages=' + this.user.perPage + '&client_id=' + this.defaultProps.clientId + '&client_secret=' + this.defaultProps.clientSecret + '&sort=created',
            dataType: "json",
            async: false,
            cache: false,
            success: function (data) {
                this.user.userRepos = data;
            }.bind(this),
            error: function (xhr, status, err) {
                this.user.userRepos = null;
                alert(err);
            }.bind(this)
        });
    }
.....
````
app này sử dụng 2 action: 1 là thay đổi người dùng, 2 là làm rỗng dữ liệu  
````

import dispatcher from '../dispatcher/github-dispatcher';

function changeUser(text) {
    dispatcher.dispatch({
        type: 'CHANGE_USER',
        text
    })

}
function emptyUser() {
    dispatcher.dispatch({
        type: 'EMPTY'
    })

}

````
## React router
React router giúp phân trang đầu tiên ta phải  nhập các gói cần thiết 
````
import {
    BrowserRouter as Router,
    Route,
    Link
} from 'react-router-dom';
````
BrowserRouter bao quanh toàn bô vùng muốn phân trang
Link để giúp dẫn đường link 
Route giúp cho biết link nào thì render component nào
````
            <Router>
                <div>
                    <div className="nav nav-tabs">
                        <li role="presentation">
                            <Link to='/'>
                                HOME
                            </Link>
                        </li>
                        <li role="presentation">
                            <Link to='/about'>
                                ABOUT
                            </Link>
                        </li>
                        <li role="presentation">
                            <Link to='/test/Test-1'>
                                Test-1
                            </Link>
                        </li>
                        <li role="presentation">
                            <Link to='/test/Test-2'>
                                Test-2
                            </Link>
                        </li>
                    </div>
                    <Route exact path='/' component={App}/>
                    <Route exact path='/about' component={About}/>
                    <Route path="/test/:id" component={Test}/>

                </div>
            </Router>
````
ở <Route path="/test/:id" component={Test}/> thì component Test có thể sử dụng biến id bằng cách qua match của props
````
class Test extends Component {
    render(){
        console.log(this.props);
        return(
            <div>
                <h3>
                    {this.props.match.params.id}
                </h3>
            </div>
        )
    }
}
```` 
## Express
ta tạo 1 server đơn giản render bằng engine hbs bình thường và render index.hbs ở tất cả đường link để tránh react router không hoạt động
````
var express = require('express');
var exphbs  = require('express-handlebars');
var path = require('path');
var app = express();


app.engine('hbs', exphbs());
app.set('view engine', 'hbs');
app.use(express.static(__dirname + '/app'));

app.get('/', function (req, res) {
    res.render('index');
});
app.get('*', function (req, res){
    res.render('index');
});

app.listen(3000, function () {
    console.log('Example app listening on port 3000!')
});
````

