# Custom events fired during "data-remote" requests

Forms and links marked with "data-remote" attribute are submitted with `jQuery.ajax()`. In addition to normal jQuery [Ajax "global" events][global], these custom events are fired from those DOM elements:

<table>
  <thead>
    <tr>
      <th>event name</th>
      <th>parameters after <i>event</i>*</th>
      <th>when</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>ajax:before</code></td>
      <td></td>
      <td>before the whole ajax business , aborts if stopped</td>
    </tr>
    <tr>
      <td><code>ajax:beforeSend</code></td>
      <td>[xhr, settings]</td>
      <td>before the request is sent, aborts if stopped</td>
    </tr>
    <tr>
      <td><code>ajax:send</code></td>
      <td>[xhr]</td>
      <td>when the request is sent</td>
    </tr>
    <tr>
      <td><code>ajax:success</code></td>
      <td>[data, status, xhr]</td>
      <td>after completion, if the HTTP response was a success</td>
    </tr>
    <tr>
      <td><code>ajax:error</code></td>
      <td>[xhr, status, error]</td>
      <td>after completion, if the server returned an error **</td>
    </tr>
    <tr>
      <td><code>ajax:complete</code></td>
      <td>[xhr, status]</td>
      <td>after the request has been completed, no matter what outcome</td>
    </tr>
    <tr>
      <td><code>ajax:aborted:required</code></td>
      <td>[elements]</td>
      <td>when there are blank required fields in a form, submits anyway if stopped</td>
    </tr>
    <tr>
      <td><code>ajax:aborted:file</code></td>
      <td>[elements]</td>
      <td>if there are non-blank input:file fields in a form, aborts if stopped</td>
    </tr>
  </tbody>
</table>

### Important
_* All handlers bound to jQuery events are always passed the event object as the first argument. Extra parameters denotes the parameters passed *after* the event argument. E.g. if the Extra parameters are listed as `[xhr, settings]`, then to access them, you would define your handler with `function(event, xhr, settings){}`. See [this article](http://blog.bigbinary.com/2012/05/11/jquery-ujs-and-jquery-trigger.html) for a more in-depth explanation._

_** Opera is inconsistent in its handling of jQuery ajax error responses, so relying on the values of `xhr.status`, `status`, or `error` in an `ajax:error` callback handler may cause inconsistent behavior in Opera._

## Stoppable events

If you stop `ajax:before` or `ajax:beforeSend` by returning `false` from the handler method, the Ajax request will never take place. The `ajax:before` event is also useful for manipulating form data before serialization. The `ajax:beforeSend` event is also useful for adding custom request headers.

If you stop the `ajax:aborted:required` event, the default behavior of aborting the form submission will be canceled, and thus the form will be submitted anyway.

If you stop the `ajax:aborted:file` event, the default behavior of allowing the browser to submit the form via normal means (i.e. non-AJAX submission) will be canceled and the form will not be submitted at all. This is useful for implementing your own AJAX file upload workaround.

## Example usage

When processing a request failed on the server, it might return the error message as HTML:

```js
$('#account_settings').on('ajax:error', function(event, xhr, status, error) {
  // insert the failure message inside the "#account_settings" element
  $(this).append(xhr.responseText)
});
```

Set custom HTTP headers just for a specific type of forms:

```js
$('form.new_conversation').on('ajax:beforeSend', function(event, xhr, settings) {
  xhr.setRequestHeader('X-Awesome', 'enabled');
});
```

[global]: http://docs.jquery.com/Ajax_Events