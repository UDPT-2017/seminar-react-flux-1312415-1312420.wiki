demo này cũng tương tự như Todo với Flux tuy nhiên store sẽ sử dụng Ajax để gọi tới API của github để lấy dữ liệu và app này cũng có sử dụng react router v4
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

