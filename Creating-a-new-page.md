In order to create a new page, follow these steps:

# Creating the page
1. Create a HTML file and add the following contents:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
```
(This is the `HTML:5` preset in VSCode)

2. Change `Document` (in the `title` tag) to the name you want to have appear.
3. Add an empty `header` as first element in the `body`.
4. Add an empty `main` underneath the header in the `body`.
5. Add an empty `footer` as last element in the `body`.
6. Add the following *underneath* the `footer`:
```html
<!-- Scripts that require page to be loaded -->
<script src="js/page.js"></script>
```
7. In the `main` tag you can now add an `section` element.
8. Inside the `section` you can add the `article` elements as you please.

# Notes
When run locally this has to run in a server, just running the HTML file will not work.