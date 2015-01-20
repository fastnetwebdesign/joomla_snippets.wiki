```
<?php

// query to grab office title/name for url $articleId
$sql = $db->getQuery(true);
$sql->select('id');
$sql->from('#__content');
$sql->where('title LIKE ' . $db->quote( '%' . $this->item->getOffice()->name . '%') );
$db->setQuery($sql);
$articleId = (int) $db->loadResult();


JLoader::register('fieldattach', 'components/com_fieldsattach/helpers/fieldattach.php');
// get fieldsattach fields for $asaText & $asaTerms, dependant on the office article ($articleId) from above sql query
$asaText = fieldattach::getValue($articleId, 19, false);
$asaTerms = fieldattach::getValue($articleId, 20, false);

?>

<p><?php echo $asaText; ?></p>
<p><?php echo $asaTerms; ?></p>
```