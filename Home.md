# Welcome to the Mandelbrot-viewer wiki!
*here we'll write how to use this **precious** tool, so please don't hurt us too bad*

### Crappiest design in the world
*yup, i know it's bad. And i don't want to use libraries*

  - Windows with *original* styles in general
    - Drag them with `shift` held (you'll see a cross appearing)
    - Almost certainly window will close if you press `ESC`

  - Viewer *(the thing that is used to look at pictures)*
    - **First.** You will see a two red crossing lines at your cursor position, some people might think this gross-looking 
    ~but i don't really care~. They are good at representing your position and drawing a rectangles.

    ![Cross](https://github.com/OpenGames/Mandelbrot-viewer/blob/master/GitStuff/cross.jpg)

    - **Second**. There is a coordinates at right-top corner, they *can* overflow, and they ***will***

    ![Coordinates](https://github.com/OpenGames/Mandelbrot-viewer/blob/master/GitStuff/coordinates.jpg)

    - **Third**. *ReCtAnGlEs*, yay. As i'm have ~autism~ some mental dysfunctions, i though it would be very intuitive to set center of your wanted position with first click and zoom with second. So the rectangle you'll draw with **holding** left mouse button will rely only on:
      - Mouse start position.
      - Aspect ratio in your settings.
      - Mouse end `X` position.

    ![Zoom rectangle](https://github.com/OpenGames/Mandelbrot-viewer/blob/master/GitStuff/rectangle.jpg)

    - **Fourth**. if you have `Immediate rendering` option, you're still have to press `Enter` in Viewer to render new image
*(to prevent things like missed new position or zoom)*

    - **Fifth**. Result values *(zoom, x, y)* are always rewritten when you close Viewer

*more info is gonna to be added...*


