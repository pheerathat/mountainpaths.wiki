# API Document

# Driver Class
## `public static void main(String[] args)`

 * **Parameters:** `args` — the command line arguments

# MapDataDrawer Class
## `public int findMinValue()`

 * **Returns:** the min value in the entire grid

## `public int findMaxValue()`

 * **Returns:** the max value in the entire grid

## `public int indexOfMinInCol(int col)`

 * **Parameters:** `col` — the column of the grid to check
 * **Returns:** the index of the row with the lowest value in the given col for the grid

## `public void drawMap(Graphics g)`

Draws the grid using the given Graphics object. Colors should be grayscale values 0-255, scaled based on min/max values in grid

## `public int drawLowestElevPath(Graphics g, int row)`

Find a path from West-to-East starting at given row. Choose a foward step out of 3 possible forward locations, using greedy method described in assignment.

 * **Returns:** the total change in elevation traveled from West-to-East

## `public int indexOfLowestElevPath(Graphics g)`

 * **Returns:** the index of the starting row for the lowest-elevation-change path in the entire grid.

# DrawingPanel Class

## `public class DrawingPanel extends FileFilter implements ActionListener, MouseMotionListener, Runnable, WindowListener`


## `public static final String ANIMATED_PROPERTY = "drawingpanel.animated"`

## `public static final String DIFF_PROPERTY = "drawingpanel.diff"`

## `public static final String HEADLESS_PROPERTY = "drawingpanel.headless"`

## `public static final String MULTIPLE_PROPERTY = "drawingpanel.multiple"`

## `public static final String SAVE_PROPERTY = "drawingpanel.save"`

## `public static final String ANIMATION_FILE_NAME = "_drawingpanel_animation_save.txt"`

## `public DrawingPanel(int width, int height)`

 * **Parameters:**
   * `width` — 
   * `height` — 

## `public void zoom(int zoomFactor)`

 * **Parameters:** `zoomFactor` — 

## `public Graphics2D getGraphics()`

 * **Returns:** 

## `public void save(String filename) throws IOException`

 * **Parameters:** `filename` — 
 * **Exceptions:** `IOException` — 

## `public void saveAnimated(String filename) throws IOException`

 * **Parameters:** `filename` — 
 * **Exceptions:** `IOException` — 

## `public void setBackground(Color c)`

 * **Parameters:** `c` — 

## `public void setVisible(boolean visible)`

 * **Parameters:** `visible` — 

## `public int getWidth()`

 * **Returns:** 

## `public Dimension getSize()`

 * **Returns:** 

## `public void setWidth(int width)`

 * **Parameters:** `width` — 

## `public void setHeight(int height)`

 * **Parameters:** `height` — 

## `public void setSize(int width, int height)`

 * **Parameters:**
   * `width` — 
   * `height` — 

## `public void setImage(BufferedImage img)`

 * **Parameters:** `img` — 

## `public Image getBufferedImage()`

 * **Returns:** 

## `public void sleep(int millis)`

 * **Parameters:** `millis` — 

## `public void toFront()`

## `class DirectGif89Frame extends Gif89Frame`

either in the form of an Image object or a pixel array.

There is an important restriction to note. It is only permissible to add DirectGif89Frame objects to a Gif89Encoder constructed without an explicit color map. The GIF color table will be automatically generated from pixel information.

 * **Version:** 0.90 beta (15-Jul-2000)
 * **Author:** J. M. G. Elliott (tep@jmge.net)
 * **See also:**
   * Gif89Encoder
   * Gif89Frame
   * IndexGif89Frame

## `public DirectGif89Frame(Image img) throws IOException`

 * **Parameters:** `img` — A java.awt.Image object that supports pixel-grabbing.
 * **Exceptions:** `IOException` — If the image is unencodable due to failure of pixel-grabbing.

## `public DirectGif89Frame(int width, int height, int argb_pixels[])`

 * **Parameters:**
   * `width` — Width of the bitmap.
   * `height` — Height of the bitmap.
   * `argb_pixels` — Array containing at least width*height pixels in the format returned by

     java.awt.Color.getRGB().

## `class Gif89Encoder`

supports more features of the extended GIF spec than any other Java open source encoder. Some sections of the source are lifted or adapted from Jef Poskanzer's <cite>Acme GifEncoder</cite> (so please see the <a href="../readme.txt">readme</a> containing his notice), but much of it, including nearly all of the present class, is original code. My main motivation for writing a new encoder was to support animated GIFs, but the package also adds support for embedded textual comments.

There are still some limitations. For instance, animations are limited to a single global color table. But that is usually what you want anyway, so as to avoid irregularities on some displays. (So this is not really a limitation, but a "disciplinary feature" :) Another rather more serious restriction is that the total number of RGB colors in a given input-batch mustn't exceed 256. Obviously, there is an opening here for someone who would like to add a color-reducing preprocessor.

The encoder, though very usable in its present form, is at bottom only a partial implementation skewed toward my own particular needs. Hence a couple of caveats are in order. (1) During development it was in the back of my mind that an encoder object should be reusable - i.e., you should be able to make multiple calls to encode() on the same object, with or without intervening frame additions or changes to options. But I haven't reviewed the code with such usage in mind, much less tested it, so it's likely I overlooked something. (2) The encoder classes aren't thread safe, so use caution in a context where access is shared by multiple threads. (Better yet, finish the library and re-release it :)

There follow a couple of simple examples illustrating the most common way to use the encoder, i.e., to encode AWT Image objects created elsewhere in the program. Use of some of the most popular format options is also shown, though you will want to peruse the API for additional features.



<strong>Animated GIF Example</strong> <pre> import net.jmge.gif.Gif89Encoder; // ... void writeAnimatedGIF(Image[] still_images, String annotation, boolean looped, double frames_per_second, OutputStream out) throws IOException { Gif89Encoder gifenc = new Gif89Encoder(); for (int i = 0; i < still_images.length; ++i) gifenc.addFrame(still_images[i]); gifenc.setComments(annotation); gifenc.setLoopCount(looped ? 0 : 1); gifenc.setUniformDelay((int) Math.round(100 / frames_per_second)); gifenc.encode(out); } </pre>

<strong>Static GIF Example</strong> <pre> import net.jmge.gif.Gif89Encoder; // ... void writeNormalGIF(Image img, String annotation, int transparent_index, // pass -1 for none boolean interlaced, OutputStream out) throws IOException { Gif89Encoder gifenc = new Gif89Encoder(img); gifenc.setComments(annotation); gifenc.setTransparentIndex(transparent_index); gifenc.getFrameAt(0).setInterlaced(interlaced); gifenc.encode(out); } </pre>

 * **Version:** 0.90 beta (15-Jul-2000)
 * **Author:** J. M. G. Elliott (tep@jmge.net)
 * **See also:**
   * Gif89Frame
   * DirectGif89Frame
   * IndexGif89Frame

## `public Gif89Encoder()`

constructed from RGB data (i.e., AWT Image objects or ARGB-pixel arrays).

## `public Gif89Encoder(Image static_image) throws IOException`

encoding a static GIF from an image.

 * **Parameters:** `static_image` — Any Image object that supports pixel-grabbing.
 * **Exceptions:** `IOException` — See the addFrame() methods.

## `public Gif89Encoder(Color[] colors)`

of a palette from ARBG pixels.

Use of this constructor imposes a couple of restrictions: (1) Frame objects can't be of type DirectGif89Frame (2) Transparency, if desired, must be set explicitly.

 * **Parameters:** `colors` — Array of color values; no more than 256 colors will be read, since that's

     the limit for a GIF.

## `public Gif89Encoder(Color[] colors, int width, int height, byte ci_pixels[]) throws IOException`

Adds a single frame as specified.

 * **Parameters:**
   * `colors` — Array of color values; no more than 256 colors will be read, since

     that's the limit for a GIF.
   * `width` — Width of the GIF bitmap.
   * `height` — Height of same.
   * `ci_pixels` — Array of color-index pixels no less than width * height in length.
 * **Exceptions:** `IOException` — See the addFrame() methods.

## `public int getFrameCount()`

 * **Returns:** *  Number of frame items.

## `public Gif89Frame getFrameAt(int index)`

 * **Parameters:** `index` — Zero-based index of the frame in the sequence.
 * **Returns:** *   Gif89Frame object at the specified position (or null if no such frame).

## `public void addFrame(Gif89Frame gf) throws IOException`

there are restrictions on the Gif89Frame type: if the encoder object was constructed with an explicit color table, an attempt to add a DirectGif89Frame will throw an exception.

 * **Parameters:** `gf` — An externally constructed Gif89Frame.
 * **Exceptions:** `IOException` — If Gif89Frame can't be accommodated.  This could happen if either (1) the

     aggregate cross-frame RGB color count exceeds 256, or (2) the Gif89Frame

     subclass is incompatible with the present encoder object.

## `public void addFrame(Image image) throws IOException`

constructing the requisite DirectGif89Frame.

 * **Parameters:** `image` — Any Image object that supports pixel-grabbing.
 * **Exceptions:** `IOException` — If either (1) pixel-grabbing fails, (2) the aggregate cross-frame RGB

     color count exceeds 256, or (3) this encoder object was constructed with

     an explicit color table.

## `public void addFrame(int width, int height, byte ci_pixels[]) throws IOException`

 * **Parameters:**
   * `width` — Width of the GIF bitmap.
   * `height` — Height of same.
   * `ci_pixels` — Array of color-index pixels no less than width * height in length.
 * **Exceptions:** `IOException` — Actually, in the present implementation, there aren't any unchecked

     exceptions that can be thrown when adding an IndexGif89Frame

     <i>per se</i>.  But I might add some pedantic check later, to justify the

     generality :)

## `public void insertFrame(int index, Gif89Frame gf) throws IOException`

the sequence rather than appended.

 * **Parameters:**
   * `index` — Zero-based index at which to insert frame.
   * `gf` — An externally constructed Gif89Frame.
 * **Exceptions:** `IOException` — If Gif89Frame can't be accommodated.  This could happen if either (1)

     the aggregate cross-frame RGB color count exceeds 256, or (2) the

     Gif89Frame subclass is incompatible with the present encoder object.

## `public void setTransparentIndex(int index)`

 * **Parameters:** `index` — Index of the color that should be rendered as transparent, if any.

     A value of -1 turns off transparency.  (Default: -1)

## `public void setLogicalDisplay(Dimension dim, int background)`

 * **Parameters:**
   * `dim` — Width/height of display.  (Default: largest detected frame size)
   * `background` — Color table index of background color.  (Default: 0)
 * **See also:** Gif89Frame#setPosition

## `public void setLoopCount(int count)`

 * **Parameters:** `count` — Number of times to play sequence.  Special value of 0 specifies

     indefinite looping.  (Default: 1)

## `public void setComments(String comments)`

 * **Parameters:** `comments` — String containing ASCII comments.

## `public void setUniformDelay(int interval)`

the delay parameter for each frame in the sequence to the supplied value. Since this is actually frame-level rather than animation-level data, take care to add your frames before calling this method.

 * **Parameters:** `interval` — Interframe interval in centiseconds.

## `public void encode(OutputStream out) throws IOException`

method to write the GIF to the passed stream. Multiple calls are permissible if for some reason that is useful to your application. (The method simply encodes the current state of the object with no thought to previous calls.)

 * **Parameters:** `out` — The stream you want the GIF written to.
 * **Exceptions:** `IOException` — If a write error is encountered.

## `public void startEncoding(OutputStream out, Image image, int delay) throws IOException`

method to write the GIF to the passed stream. Multiple calls are permissible if for some reason that is useful to your application. (The method simply encodes the current state of the object with no thought to previous calls.)

 * **Parameters:** `out` — The stream you want the GIF written to.
 * **Exceptions:** `IOException` — If a write error is encountered.

## `abstract class Gif89Frame`

nothing to do with GUI "frames" such as java.awt.Frame. We merely use the term in its very common sense of a still picture in an animation sequence. It's hoped that the restricted context will prevent any confusion.

An instance of this class is used in conjunction with a Gif89Encoder object to represent and encode a single static image and its associated "control" data. A Gif89Frame doesn't know or care whether it is encoding one of the many animation frames in a GIF movie, or the single bitmap in a "normal" GIF. (FYI, this design mirrors the encoded GIF structure.)

Since Gif89Frame is an abstract class we don't instantiate it directly, but instead create instances of its concrete subclasses, IndexGif89Frame and DirectGif89Frame. From the API standpoint, these subclasses differ only in the sort of data their instances are constructed from. Most folks will probably work with DirectGif89Frame, since it can be constructed from a java.awt.Image object, but the lower-level IndexGif89Frame class offers advantages in specialized circumstances. (Of course, in routine situations you might not explicitly instantiate any frames at all, instead letting Gif89Encoder's convenience methods do the honors.)

As far as the public API is concerned, objects in the Gif89Frame hierarchy interact with a Gif89Encoder only via the latter's methods for adding and querying frames. (As a side note, you should know that while Gif89Encoder objects are permanently modified by the addition of Gif89Frames, the reverse is NOT true. That is, even though the ultimate encoding of a Gif89Frame may be affected by the context its parent encoder object provides, it retains its original condition and can be reused in a different context.)

The core pixel-encoding code in this class was essentially lifted from Jef Poskanzer's well-known <cite>Acme GifEncoder</cite>, so please see the <a href="../readme.txt">readme</a> containing his notice.

 * **Version:** 0.90 beta (15-Jul-2000)
 * **Author:** J. M. G. Elliott (tep@jmge.net)
 * **See also:**
   * Gif89Encoder
   * DirectGif89Frame
   * IndexGif89Frame

## `public static final int DM_UNDEFINED = 0`

display area.

 * **See also:** Gif89Frame#setDisposalMode

## `public static final int DM_LEAVE = 1`

 * **See also:** Gif89Frame#setDisposalMode

## `public static final int DM_BGCOLOR = 2`

background color.

 * **See also:** Gif89Frame#setDisposalMode

## `public static final int DM_REVERT = 3`

previous frame's bitmap.

 * **See also:** Gif89Frame#setDisposalMode

## `public void setPosition(Point p)`

 * **Parameters:** `p` — Coordinates of the frame's upper left corner in the display space.

     (Default: The logical display's origin [0, 0])
 * **See also:** Gif89Encoder#setLogicalDisplay

## `public void setInterlaced(boolean b)`

 * **Parameters:** `b` — true if you want interlacing.  (Default: false)

## `public void setDelay(int interval)`

 * **Parameters:** `interval` — Centiseconds to wait before displaying the subsequent frame.

     (Default: 0)

## `public void setDisposalMode(int code)`

done with this frame's display area before the subsequent frame is displayed. For instance, a setting of DM_BGCOLOR can be used for erasure when redrawing with displacement.

 * **Parameters:** `code` — One of the four int constants of the Gif89Frame.DM_* series.

     (Default: DM_LEAVE)

## `class IndexGif89Frame extends Gif89Frame`

form of color-index pixels, which accords with a GIF's native palettized color model. The class is useful when complete control over a GIF's color palette is desired. It is also much more efficient when one is using an algorithmic frame generator that isn't interested in RGB values (such as a cellular automaton).

Objects of this class are normally added to a Gif89Encoder object that has been provided with an explicit color table at construction. While you may also add them to "auto-map" encoders without an exception being thrown, there obviously must be at least one DirectGif89Frame object in the sequence so that a color table may be detected.

 * **Version:** 0.90 beta (15-Jul-2000)
 * **Author:** J. M. G. Elliott (tep@jmge.net)
 * **See also:**
   * Gif89Encoder
   * Gif89Frame
   * DirectGif89Frame

## `public IndexGif89Frame(int width, int height, byte ci_pixels[])`

 * **Parameters:**
   * `width` — Width of the bitmap.
   * `height` — Height of the bitmap.
   * `ci_pixels` — Array containing at least width*height color-index pixels.

## `public static void putAscii(String s, OutputStream os) throws IOException`

encoding seems inapplicable to a binary file ID string. I would think flexibility is just what we don't want - but then again, maybe I'm slow.)

 * **Parameters:**
   * `s` — 
   * `os` — 
 * **Exceptions:** `java.io.IOException` — 

## `public static void putShort(int i16, OutputStream os) throws IOException`

 * **Parameters:**
   * `i16` — 
   * `os` — 
 * **Exceptions:** `java.io.IOException` — 