```
<?php
$dpfields = array(); // grabbing dpfields
foreach ($this->item->dpfields as $f) {
	$dpfields[$f->alias] = $f; // using field alias name
}
$testfield = $dpfields['testfield']; // [..] is the field alias name
$firstname = $dpfields['firstname']; // [..] is the field alias name
?>

<?php if (!empty($testfield)) : ?> // remove if no field value
 <p>
  <?php echo $testfield->value; ?> // field value
 </p>
<?php endif; ?>
<?php if (!empty($firstname)) : ?> // remove if no field value
 <p>
  <?php echo $firstname->value; ?> // dpfield field value
 </p>
<?php endif; ?>
```