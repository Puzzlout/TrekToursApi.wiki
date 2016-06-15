### FOSRest Bundle ###

FOSRest Bundle comes with versioning system in versions 1.8+.
There are 3 ways of integrating versioning in our application.
* URL/Query
* Customer header ("X-Accept-Version")
* Media type

With URL/Query method we can add prefix to our api routes like this: `/v{version}` and add in our config `fos_rest.versioning: true`. Or we can go with query to add the version on the end `/path/to/resource?version=1`

With custom header we can require the application which uses our API to send us "X-Accept-Version" header with value which will represent the version.

Or we can use media type header in this format: `application/json;version=1`

### JMS Serializer ###

We already use serializer to customize the view of the entity objects with `@Groups` annotations. There are two more annotations which can help us, they are `@Until` and `@Since`. Just use the annotation with the field we want to exclude for specific versions like this `@Until("1.0.x")` and field will not be displayed for versions above 1.0.x. If we want to replace that old field with a new field we mark new field with `@Since("1.1.x")` or whatever version system we use, also if we want to "fake" the name of new field we can just add `@SerializedName("old_field")` and we make a request to fetch that object new field will be serialized with old field's name.
Make sure that we add version to serialization context, just like we add groups.
I.E. we have `$view->setSerializationContext(SerializationContext::create()->setGroups(['details']));` in which we set group of fields and we can just add version number with `setVersion($version)` in chain: `$view->setSerializationContext(SerializationContext::create()->setVersion($version)->setGroups(['details']));`

