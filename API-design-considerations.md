# API design considerations

This is about API design for use by the [Elemental UI](https://github.com/rancher/elemental-ui)

See issue [#228](https://github.com/rancher/elemental-operator/issues/228) for reference.

Elemental APIs should

* be RESTful
  * (given that it uses the login credentials/auth token (not sure which we use currently) for rancher API so that we don't need to provide a new token for a new API.)
* must be async, as things might take longer to perform
  * usually kick-off with POST request, return handle, use handle to get status, result or error message
* results might be large (like ISO download)