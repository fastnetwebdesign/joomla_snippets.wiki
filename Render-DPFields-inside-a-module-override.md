**Render DPFields inside a module override**

Prepare like in an article view:

```
$dispatcher->trigger('onContentPrepare', array ('com_content.article', &$item, &$item->params, $offset));
```

See here:

https://github.com/joomla/joomla-cms/blob/staging/components/com_content/views/article/view.html.php#L161

Then you have a dpfield's array attached to the item which you can loop over.