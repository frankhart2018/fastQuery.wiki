# Documentation

## 1. Simple AJAX Post

```js
function simple_ajax_post(url, data) { ... }
```

Pass the endpoint url and data object. And from your backend return json with a status field.

### Example

[Front End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/static/js/main.js#L3)
<br><br>
[Back End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/app.py#L20)

## 2. Simple AJAX Post with Reload

```js
function simple_ajax_post_reload(url, data) { ... }
```

Reloads the page after alert is exited. Pass the endpoint url and data object. And from your backend return json with a status field.

### Example

[Front End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/static/js/main.js#L15)
<br><br>
[Back End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/app.py#L20)

## 3. Simple AJAX Post with Redirect

```js
function simple_ajax_post_redirect(url, data) { ... }
```

Redirects to another page after alert is exited. Pass the endpoint url and data object. And from your backend return json with status and url (which the page will be redirected to) fields.

### Example

[Front End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/static/js/main.js#L15)
<br><br>
[Back End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/app.py#L20)
