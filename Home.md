Welcome to the Imagica wiki!
# **Generate Access Key**
* **URL :** https://imagicaa.herokuapp.com/getKey/
* **Request Type :** GET
* **Parameters :** NONE
* **Response :** Dictionary
`{
    "error": False,
    "accessKey": "accessKey"
}` 
<br/>
If error comes, the error key will be `TRUE` and another key will be there `description`, describing the errors.

# **Get Detail of Single Image**
* **URL :**  https://imagicaa.herokuapp.com/api/?key=accessKey&type=detail&iname=image_name
* **Request Type :** GET
* **Response :** `{
    "error": False,
    "accessKey": "accessKey",
    "name": name of the image,
    "location": where the photo was taken as per details,
    "partial-url" : to be directly used by client with same origin,
    "http-url": Can be used used by any one to get the access of image
}`
<br/>
If error comes, the error key will be `TRUE` and another key will be there `description`, describing the errors.

# **Get Detail of Multiple Images**
* **URL :** https://imagicaa.herokuapp.com/api/?key=accessKey&type=list
* **Request Type :** GET
* **Response :** `{
    "error": False,
    "accessKey": "accessKey",
    "count": total no. of images,
    "images": [dictionaries that contain details of image ]
}`
<br/>
If error comes, the error key will be `TRUE` and another key will be there `description`, describing the errors.

# **Post A New Image**
* **URL :** https://imagicaa.herokuapp.com/api/
* **Request Type :** POST
* **Parameter Type :** Json(application/json)
* **Parameter :** `{
    "accessKey": "accessKey",
    "iname": full name of image with it's extension,
    "icode": base64:string of image,
    "location": location of image where it was taken,
}`
* **Response :** If image got successfully posted`{
    "error": False,
}`
otherwise `{
    "error": True,
    "description" : "Error Message"
}`


# **Update any Image**
* **URL :** https://imagicaa.herokuapp.com/api/
* **Request Type :** PATCH
* **Parameter Type :** Json(application/json)
* **Parameter :** `{
    "accessKey": "accessKey",
    "iname": full name of image with it's extension that is to be updated,
    "updateAttr": any attribute like ("location","iname","icode"),
    "updateVal": value to be updated,
}`
* **Response :** If image got successfully updated`{
    "error": False,
}`
otherwise `{
    "error": True,
    "description" : "Error Message"
}`

# **Delete any Image**
* **URL :** https://imagicaa.herokuapp.com/api/
* **Request Type :** DELETE
* **Parameter Type :** Json(application/json)
* **Parameter :** `{
    "accessKey": "accessKey",
    "iname": full name of image with it's extension that is to be updated
}`
* **Response :** If image got successfully deleted`{
    "error": False,
}`
otherwise `{
    "error": True,
    "description" : "Error Message"
}`