```
$(function($) {
    // the div's we want to hide
    var contentContainers = $('.strapline-top,.container.inner,.gallery,.boxes');
    // the divs we want to show when hiding the above divs
    var toggleContainers = $('nav#menu, .search-wrapper, .mywinkworth-wrapper');
    // the class we want to toggle the icons on
    var toggleButtons = $('.navbar-toggle');

    function showContent() {
         contentContainers.show();
    }

    function hideContent() {
         contentContainers.hide();
    }

    var toggleTopReveal = function() {
        var currentState = $(this).hasClass('show');
        // 1. hide all containers
        toggleContainers.slideUp();
        // 2. Remove all the 'show' classes from the links
        toggleButtons.removeClass('show');
        // 3. Check if we need to open one of them
        if ( !currentState ) {
            // need to open a panel
            // first close the page content
            hideContent();
            // then open the chosen panel
            var openContainer = $(this).data('action');
            $(openContainer).slideDown();
            // Add the 'show' class to the clicked link
            $(this).addClass('show');
        }
        else {
            // All containers are now closed
            // Reveal the content again
            showContent();
        }
    }

    toggleButtons.on('click', toggleTopReveal);
});
```