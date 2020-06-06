#### SVG generation

An image of either a grid or a puzzle can generated.
I use [SVG (Scalable Vector Graphics)](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics)
as the image format, for several reasons:
- It is represented in text format (XML), rather than some obscure binary format.
This makes it much easier to generate
- It is human-readable
- It is scalable, meaning that images can easily be resized

##### Problems with SVG

I had trouble with using SVG at the start because the images were
getting clipped.  I learned the following:
- The grid size (visually) needs to be cellsize * number of cells.
The cell size is 50 pixels.
- In the XML, the `<svg>` element needs to have the following attributes:
    - A `width` attribute equal to "100%"
    - A `height` attribute also at "100%"
    - The `viewbox(0 0 xwidth ywidth)`attribute
    needs to have the grid size (see above) as both
    `xwidth` and `ywidth`
    - There needs to be a `transform"scale(d)"` attribute
    that causes the whole image to be resized to the correct
    scale.  The `d` above I have found heuristically to be
    a function of the grid size n:
```python
    def scale(n):
        m = -1 / 30
        b = 1.3
        return n * m + b
```    
The bounding rectange `<rect>` also needs to have 
`width` and `height` equal to the grid size (e.g., 750)

- In the HTML, the puzzle should be rendered simply as
an `<img>` element
    - The `src` attribute should be the simple name
    of the `.svg` file in the same directory as the `.html` file
    - There should be a `width` attribute equal to the visual grid size
    (see above)
    - There should be a `height` attribute equal to the visual grid size
    (see above)
    

