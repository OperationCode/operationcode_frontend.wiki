## Pre-reqs

* Photoshop, Sketch, GIMP, or a similar graphics editor (image modification).
* Access to the AWS Management Console (for S3 image upload).
* Access to Operation Code's Admin dashboard (to update code school logo field).

## Image modification
Image requirements:
* Background color: white or transparent
* Dimensions: 200px by 200px
* 15px padding on all edges
* File size: Less than 0.4MB
* File type: JPEG (preferably), or PNG (if transparent background)

Existing examples: code school logos at https://operationcode.org/code_schools

## Image upload
* Upload to Operation Code's AWS S3 at bucket: `operationcode-assets`, folder: `codeSchoolLogos`
* Grant public read access to the image file.

## Admin Dashboard
Enter the S3 image URL for the Code School's `Logo` field in the Admin Dashboard