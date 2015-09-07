Make Bootstrap menu parent <a> in a dropdown clickable as a link:

    <script>
    jQuery('.dropdown-toggle').click(function() {
       var location = jQuery(this).attr('href');
       window.location.href = location;
       return false;
    });
    </script>

