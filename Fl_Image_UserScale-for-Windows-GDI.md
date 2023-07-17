## What is Fl_Image_UserScale ?

* Windows GDI implementation is not supporting RGB/RGBA scaling method by `Fl_Image::scaling_algorithm( FL_RGB_SCALING_BILINEAR );`.
* `fltk-custom` supports additional callback based user scaling by `Fl_Image:: scaling_algorithm( FL_RGB_SCALING_USER, usr_scale );`

## `Fl_Image_UserScale` callback
```
typedef void (Fl_Image_UserScale)(Fl_RGB_Image*, int, int, int, int, Fl_RGB_Image**);
typedef Fl_Image_UserScale* Fl_Image_UserScale_p; // needed for BORLAND
```

## `Fl_Image::scaling_algorithm()`
```
static void scaling_algorithm(Fl_RGB_Scaling algorithm) {scaling_algorithm_ = algorithm; }
```

## Usage on user application,
### Implement callback
```
#include <fl_imgtk.h>

void usr_scale(Fl_RGB_Image* s, int x, int y, int w, int h, Fl_RGB_Image** o)
{
    printf( "(debug)usr_scale( %p, %d, %d, %d, %d, .. );\n",
            s, x, y, w, h );

    if ( s != NULL )
    {
        *o = fl_imgtk::rescale( s, w, h, fl_imgtk::BICUBIC );
    }
}

int main( ... )
{
    ... 
#ifdef FLTK_EXT_VERSION
    Fl::scheme( "flat" );
    
    Fl_Image:: scaling_algorithm( FL_RGB_SCALING_USER, usr_scale );
#endif /// of FLTK_EXT_VERSION

    ...
    return 0;
}

```
