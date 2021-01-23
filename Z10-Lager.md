Lager is German for bearing.

You will need a new drawing to test out any new custom element.
Here I have a test drawing which uses the TRggLagerLine element, which inherits from TRggLine.

One end of the Line will be drawn as a **Festlager** and the other end as a **Loslager**.

```
  L := TRggLagerLine.Create('AX');
  L.StrokeColor := TRggColors.Red;
  L.Point1 := Origin;
  L.Point2 := AX;
  Add(L);
```

I expect that you will need your own special elements.

![screenshot of drawing Z10](https://github.com/federgraph/documentation-drawings/blob/main/images/images/Z10-Lager.png)

Since there is not much need for special help in this example I have used the free space to show some keyboard shortcuts.

## Home work

Create a little sticker that reminds you to go to sample Z10 if you need to look up the shortcuts.
Alternatively, just remember that help is available as part of the example drawings somewhere.

The **Trimm420** application has documentation drawings built in.
If you can  access the Trimm320 app from the Windows start menu, then help is only four button clicks away:

- click Start.
- click the tile for the App.
- click on button FD to bring up the documentation drawings.
- click on drawing Z10.

Think briefly about where you want to access help for the shortcuts if needed.
Should they be part of the topmost item in the list of drawings?

- Reorder the samples in the init method of the drawing registry such that sample Z10 is the first in the list.

It is up to you to do your home work or not. I tried something.
Please show some creativity an let me know what works best.
