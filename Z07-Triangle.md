It should not come as a surprise that I am using triangles as an example more than once.

![screenshot of drawing Z07](https://github.com/federgraph/documentation-drawings/blob/main/images/Z07-Triangle.png)

Try and improve the colors for the dark mode.

Note that I have used TRggColor as the type for the colors.
This is mainly because there will be multiple implementations of the documentation drawing code,
for the different platforms, like FMX, VCL and LCC, to start with.
The colors to draw to the canvas of the platform (graphics technology) are different.
I wanted or needed to abstract the sample code from the actual colors used,
so that I do not get unnecessary noise when comparing examples.

Some of the examples are similar and it makes sense to compare them.
But more importantly I need to compare the *same* examples between platforms.
They are not actually the same, just *semantically*.

> I am using a good diff tool to do the diff.

```delphi
procedure TRggDrawingZ07.GoDark;
begin
  inherited;
  A.StrokeColor := TRggColors.Tomato;
  BC.StrokeColor := TRggColors.Tomato;

  B.StrokeColor := TRggColors.Dodgerblue;
  AC.StrokeColor := TRggColors.Dodgerblue;

  C.StrokeColor := TRggColors.Lime;
  AB.StrokeColor := TRggColors.Lime;

  T.StrokeColor := TRggColors.Gray;
end;
```

You should use *intellisense* (that appears after input of the dot) in the source code editor to select a color.
You should find the same color names no matter what color type is actually used.

## Home work

- Be an artist and improve the colors.
- Show and hide the captions of individual elements.
- Force all captions elements to be shown, even the hidden ones.

You hide and show captions on runtime.
The initial value, whether a caption is initially hidden or visible, can be specified in code.