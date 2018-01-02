File upload is supported for creation (POST) and update (PUT).
The upload is done using multipart/form-data as Content-type in the header.
The file will be saved in files-upload folder and returned as String in result JSON (it must be a String in the model).
```javascript
{
    "name": "Ultima Weapon",
    "type": "Sword",
    "attack": "9999",
    "image": "bf3fdcfb-3a12-45dd-9fcf-9ac004cf5d54-ultima_weapon.png",
    "_id": "5a4bdeeaf2fbd7270d687511"
}
```

To get the image use this string format:
```http
<route>/uploads/<image>
```

Image's name is contained in JSON response.
```http
/weapons/uploads/bf3fdcfb-3a12-45dd-9fcf-9ac004cf5d54-ultima_weapon.png
```