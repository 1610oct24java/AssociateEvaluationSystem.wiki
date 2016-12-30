## Important Server Attribute
In order for the File uploading portion to work, one must add the attribute `allowCasualMultipartParsing="true"` into the the Tomcat "context.xml" file. This attribute MUST be attached to the `<context>` tag in "Servers/Tomcat/context.xml".

Failure to add this attribute will lead to a 500 error with the following exceptions thrown: 
* `org.springframework.web.multipart.MultipartException: Could not parse multipart servlet request`
* `java.lang.IllegalStateException: Unable to process parts as no multi-part configuration has been provided`