This a 3D example with two lines.

- Which line is on top of the other may change as you rotate the drawing in 3D space.
- There is a boolean property of the drawing which controls whether the elements will sorted before drawing to the canvas.
- This is important because normal 2D drawing technology is used to render the drawing (by *drawing* to the Canvas).

![screenshot of drawing Z11](https://github.com/federgraph/documentation-drawings/blob/main/images/Z11-Above.png)

- This example is used to test whether the line sorting code works.
- As I have claimed elsewhere the documentation drawings can be used for interactive unit testing, especially in cases that are not easy to test otherwise.
- It is obvious that a test is needed which only features two lines.
- I needed the test.

## Home work

> Retest and fix all errors!

Haha, I was just kidding.
It will be enough if you test it out that the line above is actually drawn on top.

Then you will be more confident that it (at least) works for two lines and hopefully for a few more, like for example the lines in the tetrahedron example.
If you encounter problems with depth sorting of elements (mostly lines) in the future than remember that it can be turned off.