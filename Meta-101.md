The entire project uses a custom runtime introspection solution.  

_Tip: DECLARE/IMPLEMENT macros generally come in pairs.  If there's a declare, somewhere there's an implement._

## Accessing

Accessing meta is easy, so long as a declaration has been done.

```
   const auto& theMeta = meta<T>();
```

_Note: Using the information within might require including the relevant header files._

## Registering Types

Types are unobtrusive, so anything can be registered here; if it's registered, then it can be held in the `Any` class.

```
struct MyType;
YQ_TYPE_DECLARE(MyType)
```
And the implementation will be similar to
```
#include "MyType"
#include <yq/core/DelayInit.hpp>
#include <yq/meta/Init.hpp>

YQ_TYPE_IMPLEMENT(MyType)
namespace {
    static void reg_myType()
    {
        auto w = writer<MyType>();
        w.description("MyType is fancy");
        // and add whatever else is needed, recommend a printer though for debugging
    }
    YQ_INVOKE(reg_myType();)
}
```

## Registering Objects

Objects (and things derived from object) are intrusive, the meta is bound as a virtual method.

```
class MyObject : public Object {
    YQ_OBJECT_DECLARE(MyObject, Object)
public:
    static void init_meta(); // optional, though makes meta easier
};
```
And the required source would be:
```
#include "MyObject.hpp"
#include <yq/meta/ObjectMetaWriter.hpp>  // this will depend on what you're deriving from, as meta writer can be overridden

void MyObject::init_meta()
{
    auto w = writer<MyObject>();
    w.description("MyObject's cool!");
    // properties, methods, etc
}
```

Note, there's nothing special to the `init_meta()` routine other than it'll be called at application startup, at a time it's safe to edit the meta.

## Registering Resources

Resource is an object, the macros are updated.
```
    #include <yq/resource/ResourceMetaWriter.hpp>
    YQ_RESOURCE_DECLARE(MyResource, Resource)
    YQ_RESOURCE_IMPLEMENT(MyResource)
```

## Registering Tachyons

Tachyons are objects, the macros are updated.
```
   #include <yq/tachyon/api/TachyonMetaWriter.hpp>
   YQ_TACHYON_DECLARE(MyTachyon, Tachyon)
   YQ_TACHYON_IMPLEMENT(MyTachyon)
```

## Nomeclature

* Meta: General purpose base, terminology.  The root used on most data structures used to be "info" until there was naming conflict, so it was switched to "meta"