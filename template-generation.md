## template generation

> Note: this feature was removed in v0.5.0 as part of a general rewrite. Want it back? Add a reaction/comment to issue #6.

Configuration templates are often a means to provide end users with a description of 
the properties that should be set (or that could be overwritten) 
for the proper operation of an application or library. 
Based on the template, end users will then enter the concrete settings that are appropriate.

On the other hand, configuration "specs," as used for tscfg generation, 
are mainly intended to be used by the developer of such application or library.

tscfg can also generate template configuration files from the given spec so the developer 
does not have to manually create/edit such templates.

For example, from the configuration spec:

```properties
# Some description of the endpoint section
#@optional
endpoint {
  # The path associated with the endpoint.
  # For example, "/home/foo/bar"
  path = "string"

  # Port where the endpoint service is running
  port = "int | 8080"

  # Email to send notifications to. If missing, no emails are sent.
  email = "string?"

  # Link in emails
  link = "string | http://example.net"

  value = 3.14
}
```

the generated template (with the `--tpl all` option) will look like:

```properties
# endpoint: Optional section.
# Some description of the endpoint section
endpoint {

  # email: Optional string.
  # Email to send notifications to. If missing, no emails are sent.
  #email =

  # link: Optional string. Default value "http://example.net".
  # Link in emails
  link = "http://example.net"

  # path: Required string.
  # The path associated with the endpoint.
  # For example, "/home/foo/bar"
  path =

  # port: Optional int. Default value 8080.
  # Port where the endpoint service is running
  port = 8080

  # value: Optional double. Default value 3.14.
  value = 3.14
}
```
