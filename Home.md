Welcome to the selftaught-wp wiki!

https://stackoverflow.com/questions/44186218/yii-2-populate-another-table-after-saving-data-to-one-table-using-values-of-the

The site seen here was made as part of a udemy course. Also listed below are some resources that I found in the process
Resources:
Get Lorem Ipsum text here: https://lipsum.com/
Online photoshop alternative: https://www.photopea.com/
Get free images here: https://www.unsplash.com/
Online HTML-CSS-JS editor: https://codepen.io/

Extras:
Very nice simple developer portfolio: https://bricampgomez.com/
How to overlap images using html/css: 
 -> https://bricampgomez.com/blog/how-to-overlap-images-in-css/#:~:text=We%27re%20applying%20a%20negative,HTML
 -> http://www.corelangs.com/css/box/ontop.html
 
Overlapping images using above methods worked out in codepen.io (Click "Edit" to see the html-css code) :
  ###  HTML  ###
<!-- <body>
  <div style="position: relative; left: 0; top: 0;">
    <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/110238/portrait1.jpeg" class="fishes"/>
    <img src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/110238/texture-waves-cropped.jpg" class="fish"/>
  </div>
</body> -->

  ### CSS  ###
// Non relevant styles
* {
  box-sizing: border-box;
}

p {
  font-size: 20px;
  font-family: sans-serif;
  color: #6439a9;
}

.container {
  padding: 100px 30px;
  width: 100%;
  margin: 0 auto;
  max-width: 900px;
}

.fishes
{
  width: 180px;
  position: relative;
  top: 0;
  left: 0;
}
.fish
{
  width: 80px;
  position: absolute;
  // top: 60px;
  left: 48px;
  bottom: 10px;
}
