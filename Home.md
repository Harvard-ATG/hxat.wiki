Welcome to the annotationsx wiki!

### Linking directly to assignments ###

To link the tool directly to a particular assignment object, modify the launch URL like so:

```
/lti_init/launch_lti/?collection_id=<collection_id>&object_id=<object_id>
```

Where *collection_id* is the assignment ID, and *object_id* is the source material ID.

See [PR#30](https://github.com/Harvard-ATG/annotationsx/pull/30) for implementation details.