# Reading images
You can read images by calling the correct constructors of `SimpleImage`.

The `SimpleImage(int[][])` constructor takes in a two dimensional integer array.
Each integer should represent a pixel in the ARGB color model.
If one of the arrays in the second dimension are shorter or longer than others, errors may occur.

The `SimpleImage(Image)` constructor takes an `Image` object and converts it into a SimpleImage.

The `SimpleImage(File)` constructor reads an image from a file.

The `SimpleImage(URL)` constructor reads an image from an URL.

The `SimpleImage(InputStream)` constructor reads an image from an `InputStream`.
However, the `InputStream` will not be closed.
Let's say we want to read an image from the class path. We would do it like this:
```java
SimpleImage myImage = null;

// MyClass.class.getClassLoader inside of static methods
try(InputStream inputStream = this.getClass().getClassLoader().getResourceAsStream("full/name/of/my/image.png")) {

	myImage = new SimpleImage(inputStream);

} catch(IOException exception) {

	exception.printStackTrace();
}
```

# Writing images

# Converting between SimpleImage & `BufferedImage`

# JavaFX

# Screenshots

# The `show` method

# The methods `combine` and `mix`

# Clipboard 

# Mapping images with the `Atlas` class