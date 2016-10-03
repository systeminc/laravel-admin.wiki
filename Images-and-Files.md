With our panel, your can simply manipulate with image and files, just type our build in facade `SLA` instance.

All our files are stored at `storage/app` and saved in our database by `storage_key` so we need to provide you URL to file. 
It is tested for Local storage, but feel free to send a review on another storage driver.

To generate link to a file use:

`SLA::getFile($file_name)`

## Note

Some of our modules, like `Gallery`, have built in `url()` method that can return a URL of the image or a file. This is useful because we store storage key as a source.