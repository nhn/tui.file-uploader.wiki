### Helper Page

If you use, this component on client which has different URL with server(x-domain), you have to use helper page.<br />
Server page make querystring of response and redirect to helper page with the querystring<br />
 
### Example

The following code is separating querystring.

```html
<script type="text/javascript">
    var params = document.URL.split('?')[1],
            i = 0,
            len = params.length,
            text = '',
            result = {},
            tmpArr;
    params = params.split('&');
    // translate querystring to result array
    for (; i < len; i++) {
        if (params[i]) {
            tmpArr = decodeURIComponent(params[i]).split('=');
            result[tmpArr[0]] = tmpArr[1];
        }
    }
    /* call, jsonp callback function. 
      responseCallback is callback name, 
      the name must match with uploader creator option's callbackName.
     */
    window.parent.responseCallback(result);
</script>
```

If you use this component at x-domain environment, you have to prepare helper page that make querystring to be parameter and call response callback function.<br>
In that code, **responseCallback** must have to match with [uploader option](https://github.nhnent.com/fe/component-uploader/wiki/Tutorial).<br>


