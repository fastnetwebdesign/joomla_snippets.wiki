```
<?php
$dpfields = array();
foreach ($this->item->dpfields as $f) {
	$dpfields[$f->alias] = $f;
}
$testfield = $dpfields['testfield'];
$firstname = $dpfields['firstname'];
?>

<p>
<?php if (!empty($testfield)) : ?>
 <?php echo $testfield->value; ?>
<?php endif; ?>
</p>
<p>
<?php if (!empty($firstname)) : ?>
 <?php echo $firstname->value; ?>
<?php endif; ?>
</p>
```