### Class Diagram
![Class Diagram](https://cloud.githubusercontent.com/assets/11814228/8701522/32db1cc6-2b4d-11e5-8b5a-5de1f164cf0a.png)


### Sequence Diagram

#### Add file

![Add file Sequence Diagram](https://cloud.githubusercontent.com/assets/11814228/8514651/2a4b7f22-23cf-11e5-830d-157713c47dba.png)

* response form
```javascript
{  
    "filelist":[  
        {  
            "massage":"success",
            "name":"AutoComplete.js",
            "size":14824,
            "fileID":1436251202
        },
        {  
            "massage":"success",
            "name":"DataManager.js",
            "size":4476,
            "fileID":1436251202
        },
        {  
            "massage":"success",
            "name":"InputManager.js",
            "size":11304,
            "fileID":1436251202
        },
        {  
            "massage":"success",
            "name":"ResultManager.js",
            "size":17706,
            "fileID":1436251202
        }
    ],
    "success":4,
    "faild":0,
    "count":4
}
```
<br>
fileId value is identification to request for remove file.

#### Remove file

![remove file Sequence Diagram](https://cloud.githubusercontent.com/assets/11814228/8514661/701ceae0-23cf-11e5-8da1-65f2d716f9b5.png)

* request form
```javascript
{
	"filename" : "fe_test.jpg"
}
```
* response form

```javascript
{  
    "massage":"success",
    "name" : "fe_test.jpg"
}
```
