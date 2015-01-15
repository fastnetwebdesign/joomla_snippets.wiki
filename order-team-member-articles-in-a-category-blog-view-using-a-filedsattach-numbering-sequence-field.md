```
<?php
// require helper file for extra fields
JLoader::register('fieldattach', 'components/com_fieldsattach/helpers/fieldattach.php');
?>

<?php if (!empty($this->lead_items)) : ?>

	<!-- order team members article via memberSequence filedsattach ID22 -->
	<?php foreach ($this->lead_items as $key => &$item) {
	$item->memberSequence = fieldattach::getValue($item->id, 22, false);
	} 
	usort($this->lead_items, function ($a, $b)
	{
	    return strcmp($a->memberSequence, $b->memberSequence);
	});
	?>

		<div class="items-leading clearfix">
			<?php foreach ($this->lead_items as &$item) : ?>
				<div class="leading-<?php echo $leadingcount; ?><?php echo $item->state == 0 ? ' system-unpublished' : null; ?>"
					itemprop="blogPost" itemscope itemtype="http://schema.org/BlogPosting">

					<?php
					$this->item = & $item;
					echo $this->loadTemplate('item');
					?>
				</div>
				<?php $leadingcount++; ?>
			<?php endforeach; ?>
		</div><!-- end items-leading -->
	<?php endif; ?>
```