GG means Gerade-Gerade, or segment-segment, ore Line-Line.
Schnitt means intersection, as in SchnittKK.

> If there exists a SchnittKK then there should also be a SchnittGG.

![screenshot of drawing Z15](https://github.com/federgraph/documentation-drawings/blob/main/images/Z15-SchnittGG.png)

While TSchnittKK is a built in class (part of library unit), the code for the computation of SchnittGG is part of the drawing sample.

This drawing shows how the intersection between two Lines can be computed.
Otherwise there is nothing new in this sample.

The help text Label and the computed intersection point (Circle S) do not respond to mouse wheel scrolling;
all other elements (Lines and Circles) do.

## Home work

- Make the Lines parallel.
- Where is the intersection point S (Circle S) when lines are parallel?

The function to compute the intersection of two lines is a candidate for reuse.
Think about where it should be placed, and when it should be moved to the new location, and other things.