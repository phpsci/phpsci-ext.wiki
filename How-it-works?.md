Internally CArrays are just C structures that can handle multiple arrays of
data.

```C                    
/*************          /*************** /***************
/*  CARRAY   *  ====>   /*   array1d   * /*  double[]   *
/*************          /*************** /***************
                        /*************** /*************** /************
                        /*   array2d   * /*   array1d   * /*  double  *
                        /*************** /*************** /************
                                     ...      
```
A buffer called `MemoryStack` handles all CArrays storage within your PC memory:
```php
/**********************           /*******************
/*   MEMORYSTACK      *           /   CArray UUID 0  *
/* Dynamic Allocated  *   =====>  /*******************
/*     Buffer         *           /*  CArray UUID 1  *
/**********************           /*******************
                                  /*  CArray UUID 2  *
                                  /*******************
                                                   ...
```
CArray talks with PHP frontend using only the `MemoryPointer` object, it's the
`stdClass` you see returned during use and contains the `uuid` property with
the position of your `CArray` inside the `MemoryStack`

So, when you do operations like `transpose`, the operation itself is only performed
with `C` objects and absolutely no PHP arrays are involved in the process.

That's what makes PHPSci so much faster them PHP Arrays.
