##Overview

Asynchronous Javascript, and XML (i.e. [AJAX](http://en.wikipedia.org/wiki/Ajax_%28programming%29)), is an approach that allows [client-side](http://en.wikipedia.org/wiki/Client-side) code to interact with [server-side](http://en.wikipedia.org/wiki/Server-side) logic, without changing the layout and design of webpage (i.e. reloading the page).

Though, the `X` in AJAX generally stands for [XML](https://github.com/jeff1evesque/machine-learning/wiki/XML), [JSON](http://en.wikipedia.org/wiki/JSON) is most often preferred.  JSON has the advantage of being both lighter, and an existing component of javascript.

###AJAX Parameters

An AJAX process is defined simplistically as follows:

```javascript
$.ajax( url [, settings] )
```

The following are parameters to the above`$.ajax()` instance:

- `url`: (required) URL where the request is sent
- `type`: type of request to make (defaults to `GET`)
- `data`: data to be sent to the action script defined by `url`
- `dataType`: type of data expected back from the server. If none is specified, jQuery will try to infer it based on the MIME type of the response.
- `beforeSend`: a callback executed before the request is sent.
- `contentType`: the *MIME* type when sending data to the server. This property tells the browser, or server, how to open the specified file.  The Default is `application/x-www-form-urlencoded`. Setting this attribute to `false`, forces jQuery not to add a `Content-Type` header.
- `processData`: boolean value specifying whether or not data sent to server should be transformed into a query string.  The default is 'true'.  Setting this value to 'false' tells jQuery not to convert the 'data' object into a serialized parameter string, which would be done before sending the 'data' to the server.

###Deferred Methods

The following callbacks execute when their *deferred* object resolve, or fail respectively:

- `[deferred].done( function(data) { ... } )`: replaces the deprecated `jqXHR.success()` method
  - `data`: an optional parameter representing the response data from the server-side

- `deferred.fail( function(jqXHR, textStatus, errorThrown) { ... } )`: replaces the deprecated `jqXHR.error()` method
  - `jqXHR`: string describing the type of error that occurred and an optional exception object, if one occurred
  - `textStatus`: possible values for this argument are `timeout`, `error`, `abort`, and `parsererror`
  - `errorThrown`: textual portion of the HTTP status

**Note:** in context of AJAX, `[deferred]` can be represented by `$.ajax({ ... })`.

###Example #1

This is an example of an ajax process, that submits form field values, to an `action` script.  This script, is predefined by the AJAX `url` attribute.  In this case, the value corresponds to the `action` attribute defined within the HTML form.

```javascript
$(document).ready(function() {
  $('form').on('submit', function(event) {
    event.preventDefault();

  // Serialize Form
    var data_formatted = $('form').serializeArray();

  // AJAX Request
    $.ajax({
      url: $(this).attr('action'),
      type: 'POST',
      data : data_formatted,
      dataType : 'json',
      beforeSend: function() {

    // Add AJAX overlay, and Form Validation
      [...]

      }
    }).done(function(data) {

  // Server Response
      [...]

  // Remove AJAX overlay
      [...]

    }).fail(function(jqXHR, textStatus, errorThrown) {

  // Error Message
      [...]

    });

  });
});
```

###Example #2

This is an example of an ajax process, that submits form file-upload(s), to an `action` script predefined by the AJAX `url` attribute.  Specifically, an array `input` elements with attribute, `name="svm_dataset[]"`, is appended to the `FormData()` object.  This object is submitted to a fixed `action` script.

```javascript
$(document).ready(function() {
  $('form').on('submit', function(event) {
    event.preventDefault();

  // local variables
    var form_data = new FormData();
    var dataset   = $('input[name="svm_dataset[]"]');
    var flag_ajax = true;

  // store 'file upload(s)' in array
    if ( dataset.length > 0 && dataset.attr('type') == 'file' ) {
      $( dataset ).each(function( index ) {
        var file_data = dataset[index].files[0];
        form_data.append('file_upload_' + index, file_data);
      });
    }

  // undefined 'file upload(s)' sets 'flag_ajax = false'
    dataset.each(function() {
      if ( typeof $(this).val() === 'undefined' ) {
        flag_ajax = false;
        return false
      }
    });

  // ajax request: 'svm_dataset[]' file upload(s)
    if ( flag_ajax ) {
      $.ajax({
        url: '../../php/load_dataset.php',
        type: 'POST',
        data: form_data,
        dataType: 'json',
        contentType: false,
        processData: false,
      }).done(function(data) {

  // Server Response
      [...]

      }).fail(function(jqXHR, textStatus, errorThrown) {

  // Error Message
      [...]

      });
    }

  });
});
```