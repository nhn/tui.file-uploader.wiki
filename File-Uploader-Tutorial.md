### Load required files

```html
<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <title>Uploader page</title>
    <script type="text/javascript" src="../bower_components/jquery/jquery.js"></script>
    <script type="text/javascript" src="../bower_components/ne-code-snippet/code-snippet.js"></script>
    <script type="text/javascript" src="../uploader.js"></script>
</head>
<body>
</body>
</html>
```

If you use this component at x-domain environment, you have to prepare [helper page](https://github.nhnent.com/fe/component-uploader/wiki/Cross-Domain-helper-page).

### Create uploader with options

```html
<body>
<div id="uploader"></div>
<div id="list">
    <div class="count">count : <strong id="file_count"></strong></div>
    <div class="size">size : <strong id="size_count"></strong></div>
    <ul id="files">
    </ul>
</div>
</body>
```

```javascript
    var uploader = new tui.component.Uploader({
        url: {
            send: "http://fe.nhnent.com/etc/etc/uploader/uploader.php",
            remove: "http://fe.nhnent.com/etc/etc/uploader/remove.php"
        },
        helper: {
            url: 'http://10.77.34.126:8009/samples/response.html',
            name: 'REDIRECT_URL'
        },
        resultTypeElementName: 'RESPONSE_TYPE',
        formTarget: 'hiddenFrame',
        callbackName: 'responseCallback',
        listInfo: {
            list: $('#files'),
            count: $('#file_count'),
            size: $('#size_count')
        },
        sizeunit: "KB",
        separator: ';'
    }, $('#uploader'));
```

You can also use template options.

```javascript
    var uploader = new tui.component.Uploader({
       ....
       temlplate: {
          input: '<form enctype="multipart/form-data" id="formData" method="post">' +
                    '<input type="file" id="fileAttach" name="userfile[]" multiple="true" />' +
                '</form>',
           item : '<li class="filetypeDisplayClass">' + 
                    '<spna class="fileicon {{filetype}}">{{filetype}}</spna>' +
                    '<span class="file_name">{{filename}}</span>' +
                    '<span class="file_size">{{filesize}}</span>' +
                    '<button type="button" class="{{deleteButtonClassName}}">Delete</button>' +
                '</li>'
        }
    };
```

Template is belong to server-side, because that has form element.<br>
So you have to use right parameter matched with server.