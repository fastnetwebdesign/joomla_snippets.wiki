Add form response message some where else, rather than in the Joomla 'message container'.

Add to form:

    <div id="form-response"></div>

Add JavaScript:

    // show the Joomla System Message somewhere else in the Page 
    // and place above inside the div with id="form-response" 
    function initSystemMessage () {   
      // get the message html   
      var message = $('#system-message-container').html();   
      // remove the system message container from page   
      $('#system-message-container').remove();   
      // wrap the message in the new div container for styling   
      $('#form-response').html(message); 
    } 
    // call the function and initiate moving the system message 
    if ( $('.form').length ) {   
      initSystemMessage(); 
    }