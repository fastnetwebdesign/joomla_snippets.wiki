```
<?php 

// Render modules
$doc         = JFactory::getDocument();
$renderer = $doc->loadRenderer('modules');
$raw         = array('style' => 'xhtml');

?>

<body>

   <?php if (count(JModuleHelper::getModules('right-position'))): ?>  
      <!-- Render right-position module inside article override -->
      <?= $renderer->render('right-position', $raw, null); ?>
   <?php endif; ?>

</body>
```