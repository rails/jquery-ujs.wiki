# Custom events fired during "data-remote" requests

Forms and links marked with "data-remote" attribute are submitted with `jQuery.ajax()`. In addition to normal jQuery [Ajax "global" events][global], these custom events are fired from those DOM elements:

<table>
  <thead>
    <tr>
      <th>event name</th>
      <th>extra parameters</th>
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
      <td><code>ajax:success</code></td>
      <td>[data, status, xhr]</td>
      <td>after completion, if the HTTP response was a success</td>
    </tr>
    <tr>
      <td><code>ajax:error</code></td>
      <td>[xhr, status, error]</td>
      <td>after completion, if the server returned an error</td>
    </tr>
    <tr>
      <td><code>ajax:complete</code></td>
      <td>[xhr, status]</td>
      <td>after the request has been completed, no matter what outcome</td>
    </tr>
  </tbody>
</table>

If you stop `ajax:beforeSend`, the Ajax request will never take place. This event is also useful for adding custom request headers.

## Example usage

When processing a request failed on the server, it might return the error message as HTML:

    $('#account_settings').live('ajax:error', function(event, xhr, status) {
      // insert the failure message inside the "#account_settings" element
      $(this).append(xhr.responseText)
    })

Set custom HTTP headers just for a specific type of forms:

    $('form.new_conversation').live('ajax:beforeSend', function(event, xhr, settings) {
      xhr.setRequestHeader('X-Awesome', 'enabled');
    })


[global]: http://docs.jquery.com/Ajax_Events
