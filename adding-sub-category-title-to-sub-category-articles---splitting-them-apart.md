```
<?php 
   $this->item = &$item;
   $subcat = $this->item->category_title;
   if ($subcat != $psubcat) :
      echo "<h3>" . $subcat . "</h3>";
   endif;
   $psubcat = $subcat;
?>
```

Like this:

![](https://www.dropbox.com/s/m0x8pdteegg0og0/Screen%20Shot%202015-01-10%20at%2014.56.51.png?dl=0)