**Load helper file for FieldsAttach**

```
JLoader::register('fieldattach', 'components/com_fieldsattach/helpers/fieldattach.php');
```

**Get FieldsAttach data**

```
$nameID = fieldattach::getValue($this->item->id, 10, false);
$telephoneID = fieldattach::getValue($this->item->id, 14, false);
```

**Normal HTML to pull in $telephoneID data**

```
<div class="tel">Dir: <?= $telephoneID ?></div>
```

**HTML - remove div if no FieldsAttach data**

```
<?php if ( $telephoneID != '' ) : ?>
   <div class="tel">Dir: <?= $telephoneID ?></div>
<?php endif; ?>
```

**Alternatively - If using regularly for a lot of FieldAttach fields, it might make sense to wrap it in a function**

Makes it clearer what you're printing and puts the logic in one place

```
function printField($item, $fieldId, $className) {
  $value = fieldattach::getValue($item->id, $fieldId, false);
  if ( $value )
    printf('<div class="%s">%s</div>', $className, $value);
}
```

Then let's output the above _printf(...)_ div

```
<?php
printField($this->item, 14, 'tel');
?>
```