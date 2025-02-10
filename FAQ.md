# Frequently Asked Questions

## Which image formats are supported by Thumbnailator?

The image reading and writing functionality of Thumbnailator is dependent on the capability of the [Java Image I/O API][imageoio-api-doc] which the library uses.

By default, Java 6 and beyond support reading and writing of JPEG, PNG, GIF, BMP and WBMP formats; Java 5 did not support writing GIF files.

List of supported formats for each Java release:

  * [Java 5](http://docs.oracle.com/javase/1.5.0/docs/api/javax/imageio/package-summary.html#package_description)
  * [Java 6](http://docs.oracle.com/javase/6/docs/api/javax/imageio/package-summary.html#package_description)
  * [Java 7](http://docs.oracle.com/javase/7/docs/api/javax/imageio/package-summary.html#package_description)
  * [Java 8](http://docs.oracle.com/javase/8/docs/api/javax/imageio/package-summary.html#package.description)

The Image I/O API has a plug-in mechanism to support additional image formats.

As Thumbnailator uses the Image I/O API, by using additional Image I/O plug-ins, it is possible to support more formats from within Thumbnailator.

For example, the [TwelveMonkeys ImageIO](https://github.com/haraldk/TwelveMonkeys) library provides additional support for many image formats which are not by default in the Java runtime.


## Why am I getting "No suitable ImageReader found for ..." / "No suitable ImageWriter found for ..." errors?

This error means that Thumbnailator is unable to retrieve an appropriate image read/writer from the [Java Image I/O API][imageoio-api-doc].

The image reading and writing functionality of Thumbnailator is dependent on the capability of the Java Image I/O API.
To read/write image formats, an suitable Image I/O plugin for that format is required.

For example, Java does not come bundled with a suitable plugin for WebP graphics, so Thumbnailator cannot handle them.
To enable Thumbnailator to read/write WebP graphics, a suitable WebP plugin is required.

For more information, refer to [Which image formats are supported by Thumbnailator?](#which-image-formats-are-supported-by-thumbnailator) 


## Why am I getting `OutOfMemoryError`s and what can I do about it?

Thumbnailator needs to load the original image in order to resize the image.
This requires (roughly speaking) at least double of `width * height * 4` bytes of heap space.
For example a 20 megapixel image requires 160 MB of heap.

If the Java Virtual Machine does have enough heap allocated to it, you'll likely encounter `OutOfMemoryError`s.
You'll need to adjust the JVM heap memory based on the expected image sizes that your application will handle.

How to configure the JVM heap is outside the scope of the Thumbnailator project.
Please consult your JVM documentation on how to configure it. 

There is a temporary workaround (not guaranteed to always work) to reduce the necessary memory.
This workaround can be enabled by adding the `-Dthumbnailator.conserveMemoryWorkaround=true` JVM option.
However, it can cause quality reduction in the final thumbnail.
More information about this workaround can be [[found here|Changes#outofmemoryerror-workaround]].

[imageoio-api-doc]: https://docs.oracle.com/javase/7/docs/technotes/guides/imageio/