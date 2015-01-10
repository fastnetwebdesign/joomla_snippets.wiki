
				<?php 
					$this->item = &$item;
					$subcat = $this->item->category_title;
					if ($subcat != $psubcat) :
					echo "<h3>" . $subcat . "</h3>";
					endif;
					$psubcat = $subcat;
				?>