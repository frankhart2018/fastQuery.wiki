# Documentation

## 1. Simple AJAX Post

```js
function simple_ajax_post(url, data) { ... }
```

Pass the endpoint url and data object. And from your backend return json with a status field. Make sure you have sweet alert and jQuery included in your code before you include fastquery. 

### Example

[Front End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/static/js/main.js#L3)
<br><br>
[Back End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/app.py#L20)

## 2. Simple AJAX Post with Reload

```js
function simple_ajax_post_reload(url, data) { ... }
```

Reloads the page after alert is exited. Pass the endpoint url and data object. And from your backend return json with a status field. Make sure you have sweet alert and jQuery included in your code before you include fastquery. 

### Example

[Front End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/static/js/main.js#L15)
<br><br>
[Back End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/app.py#L20)

## 3. Simple AJAX Post with Redirect

```js
function simple_ajax_post_redirect(url, data) { ... }
```

Redirects to another page after alert is exited. Pass the endpoint url and data object. And from your backend return json with status and url (which the page will be redirected to) fields. Make sure you have sweet alert and jQuery included in your code before you include fastquery. 

### Example

[Front End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/static/js/main.js#L27)
<br><br>
[Back End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/app.py#L26)

## 4. Sweet Alert AJAX Post

```js
function swal_ajax_post(url, data) { ... }
```

Pass the endpoint url and data object. And from your backend return json with icon, title, and text fields, you can add your status to text field. The 'icon' should either be 'success' or 'error' depending on the response from the server, and the 'title' field can be set to anything you like. Make sure you have sweet alert and jQuery included in your code before you include fastquery. 

### Example

[Front End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login-with-swal/static/js/main.js#L3)
<br><br>
[Back End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login-with-swal/app.py#L23)

## 5. Sweet Alert AJAX Post with Reload

```js
function swal_ajax_post_reload(url, data) { ... }
```

Pass the endpoint url and data object. And from your backend return json with icon, title, and text fields, you can add your status to text field. The 'icon' should either be 'success' or 'error' depending on the response from the server, and the 'title' field can be set to anything you like. Make sure you have sweet alert and jQuery included in your code before you include fastquery. 

### Example

[Front End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login-with-swal/static/js/main.js#L15)
<br><br>
[Back End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login-with-swal/app.py#L23)

## 6. Sweet Alert AJAX Post with Redirect

```js
function swal_ajax_post_redirect(url, data) { ... }
```

Pass the endpoint url and data object. And from your backend return json with icon, title, text, and url (which the page will be redirected to) fields, you can add your status to text field. The 'icon' should either be 'success' or 'error' depending on the response from the server, and the 'title' field can be set to anything you like. Make sure you have sweet alert and jQuery included in your code before you include fastquery. 

### Example

[Front End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login-with-swal/static/js/main.js#L27)
<br><br>
[Back End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login-with-swal/app.py#L29)
