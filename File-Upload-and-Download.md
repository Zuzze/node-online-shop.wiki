
## Multer
Bodyparser handles just url encoded data (=text). To handle files, use `multer`:

````
npm install --save multer
````

in view use `enctype="multipart/form-data"`
````
<form class="product-form" action="/admin/add-product" method="POST" enctype="multipart/form-data">
...
   <input 
    type="file" 
    name="image" 
    id="image" >
...
</form>
````

Config multer and serve images from /images folder and save img path to database
````
const fileStorage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, "images");
  },
  filename: (req, file, cb) => {
    cb(null, new Date().toISOString() + "-" + file.originalname);
  }
});

// define accepted image types
const fileFilter = (req, file, cb) => {
  if (
    file.mimetype === "image/png" ||
    file.mimetype === "image/jpg" ||
    file.mimetype === "image/jpeg"
  ) {
    console.log("IMAGE TYPE: accepted");
    cb(null, true);
  } else {
    console.log("IMAGE TYPE: not valid");
    cb(null, false);
  }
};

app.use(
  multer({ storage: fileStorage, fileFilter: fileFilter }).single("image")
);

app.use('/images', express.static(path.join(__dirname, "images")));
````

## PDFKit
Generate PDF files yourself on the fly using [PDFKit](http://pdfkit.org/docs/getting_started.html)
````
 npm install --save pdfkit
````