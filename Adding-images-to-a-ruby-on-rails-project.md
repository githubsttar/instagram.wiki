To include images to a ruby on rails project, firstly got to app/assets/images/<add_your_image_here>.

Then go to app/views and find the folder which contains the HTML page where you want the images to be included, and add the images with the image_tag **<%= image_tag("your_image.jpg") %>**

You do not need to include directory path, just the name of the image will let the built in helper know where to go and find it.