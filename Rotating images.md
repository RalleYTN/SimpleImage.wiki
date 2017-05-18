It is as easy as it could be.
Just call the `rotate(double)` method and say by how much degrees it should rotate.
Optional you can also say what algorithm to use.
By default it is nearest neighbour interpolation.

Example:
```java
SimpleImage orig = new SimpleImage("myImage.jpg");
SimpleImage rotated = orig.rotate(90, SimpleImage.ROTATE_NEAREST_NEIGHBOUR);
```

Original:  
![Original](images/orig.jpg)

Rotated:  
![Rotated](images/rotated.jpg)