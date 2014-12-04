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