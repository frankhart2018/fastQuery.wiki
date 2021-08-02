# Form Validation and AJAX Post

## Validate form and submit with AJAX Post

```js
function validate_and_post(url, data, function) { ... }
```

URL is the endpoint to post data to once all validations are successfull. <br><br>

Data is a JS object of the following format:-

```js
{
    "field_name": ["validation_name", "validation_name", ....],
}
```

Currently the following validations are added:-

1. **empty**:- To check whether the field is empty or not.

The function is the name of the function that will be used to post, it can be any one of the <a href="https://github.com/frankhart2018/fastQuery/wiki/AJAX-Post">AJAX Post functions</a>.<br><br>

If the function name starts with "simple" then all the errors in validation will be displayed as JS alerts, but if they start with "swal" then errors in validation will be displayed as Sweet Alerts.

### Example

[Front End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login-validation/static/js/main.js#L3)
<br><br>
[Back End](https://github.com/frankhart2018/fastQuery/blob/ffd536454f68e571f7c8c73f5fab6993680b9036/examples/login/app.py#L20)