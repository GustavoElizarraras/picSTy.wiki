# Welcome to the picSTy wiki!
### Simple web interface, pure HTML and CSS
![interface](https://i.ibb.co/8rrQmCC/picSTy1.png)
### Uploading user picture and selecting an artwork
![uploading&selecting](https://i.ibb.co/ryJbdJW/picSTy2.png)
### Processed image in a new tab (Handler)
![processed](https://i.ibb.co/BqrDmtr/picSTy3.png)
### Results
The processed image appers in less than 5 seconds
### How this project works?
I did my development in two docker containers, one is for the web server in Golang, the other for a neural style transfer process in Python. When starting the web server, in the front end I did a form, an input file to load an image and nine radio buttons that displayed like images, after the user submit the form, the request sends the image to the server and store it in a folder, for the selected artwork, it sends its name in a string. After this, I connect my golang container with the python one via ssh in order to run the python script that process the user selections, and then, export the styled user picture in a folder. Finally, a template is executed and display the result image, it can be downloaded by right-clicking it.




