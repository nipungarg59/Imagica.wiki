Welcome to the Imagica wiki!
# **Generate Access Key**
* **URL :** https://imagicaa.herokuapp.com/getKey/
* **Request Type :** GET
* **Parameters :** NONE
* **Response :** Dictionary
`{
    "error": False,
    "accessKey": "accessKey"
}` If error comes the erreor key will be true and another key will be there "description", describing the errors.

# **Get Detail of Single Image**
* **URL :**  https://imagicaa.herokuapp.com/api/
* **Request Type :** GET
* ## USAGE 1
* **URL :** https://imagicaa.herokuapp.com/api/?key=accessKey&type=list
* **Response :** `{
    "error": False,
    "accessKey": "accessKey",
    "count": total no. of images,
    "images": [dictionaries that contain details of image ]
}`