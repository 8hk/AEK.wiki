# W3C Web Annotation Data Model 
W3C aims to create web standarts for a website work same at all web browsers. Web Annotation aims to standardize a model and format for sharing annotations between systems. This can be done with either distributing with others or migrate the private annotations between platforms. Of course the shared annotations should be reused without any loss information. The implementation efforts  for both producers and consumers should be minimum.

## Examples
The examples were taken from [W3 Data Model Wiki Page](https://www.w3.org/TR/annotation-model/#lifecycle-information)
### Lifecycle 
Every contributor is responsible for their contribution for credit, also filtering the content by the date is important feature for websites. That's why lifecycle features are implemented.

Example Use Case: Jane writes a review of a restaurant online, and wishes to be associated with that review so that her friends know that it was her review and can trust it. Her client adds her account's identity, and its own identity, to the Annotation and the appropriate timestamps for when the resources were created.

```
{       
 "@context": "http://www.w3.org/ns/anno.jsonld",    
 "id": "http://example.org/anno11",
 "type": "Annotation",
 "creator": "http://example.org/user1",
 "created": "2015-01-28T12:00:00Z",
 "modified": "2015-01-29T09:00:00Z",
 "generator": "http://example.org/client1",
 "generated": "2015-02-04T12:00:00Z",
 "body": {
    "id": "http://example.net/review1",
    "creator": "http://example.net/user2",
    "created": "2014-06-02T17:00:00Z"
 },
"target": "http://example.com/restaurant1"
}
```

### Classes

Identifying the resource types saves the customer from chaos. That's why the main classes are identified by their types.

Example Use Case: Corina shoots a video of her comment about a website on her phone and uploads it. She associates the video with the website via an Annotation, and her client adds types as a hint to consuming systems.

|Term|Type|Desc|
|:---:|:---:|:---:|
|type|Relationship|The type of the Body or Target resource.|
|Dataset|Dataset|The class for a resource which encodes data in a defined structure.|
|Image|Class|The class for image resources, primarily intended to be seen.|
|Video|Class|The class for video resources, with or without audio.|
|Sound|Class|The class for a resource primarily intended to be heard.|
|Text|Class|The class for a resource primarily intended to be read.|

```
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno3",
  "type": "Annotation",
  "body": {
    "id": "http://example.org/video1",
    "type": "Video"
  },
  "target": {
    "id": "http://example.org/website1",
    "type": "Text"
  }
}
```


# References
1. https://www.w3.org/TR/annotation-model/#lifecycle-information
