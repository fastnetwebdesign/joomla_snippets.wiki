``Add form response message some where else, rather than in the Joomla 'message container'.


Add to form:

    <div id="form-response"></div>

Add JavaScript:

    // To show the System Message from somewhere in the Page, ...
    // ...  to the required place i.e. in the "form-response"
    function initSystemMessage () {
       // If normal 1 form per page
       // Get message html
       var message = $('#system-message-container').html();
       // remove message from page
       $('#system-message-container').remove();
       // Warp message in container for styling
       $('#form-response').html(message);
    }
    // Init moving system message above the form head
    if ( $('.form').length ) {
       initSystemMessage();
    }