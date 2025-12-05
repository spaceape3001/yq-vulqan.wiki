Posts are the basic missives sent between tachyons.  

## Categories

* Command -- Directive to do something, can't be ignored unless it's impossible
* Event -- Notification that something happened (ie, user clicked, window moved, etc)
* Message -- General informational (not particularly used...yet)
* Request -- Request to do something, get something, and should issue a reply (yes, no, ignored, error, etc)
* Reply -- Response to a request, with success/failure/information

## Attributes

These attributes are always available:

*  ID (unique)
*  Time of creation
*  Source -- who first sent the post
*  Target -- who's the intended recipient (important for commands & requests, but can be empty)
*  Cause -- Set IF there's a post triggering, otherwise, null.
*  Trace -- capture of the log printable information (id, type, source, target), useful while debugging
*  Claimed -- can be used to "claim" a post, when it needs to be conditionally acted upon by the first recipient who can act.  (Note, this isn't as thoroughly supported as it ought to be.)

## Rebinding

The header can be rewritten into a new post using the clone feature.

```
   newPost = oldPost->clone(REBIND, {.target=Newbie});
```

## Custom Posts

Custom posts can be created, and leverages the object meta system.

```
class MyCommand : public Command {
    YQ_OBJECT_DECLARE(MyCommand, Command)
public:
    MyCommand(const Header&, parameters...);    // custom parameters as desired
    MyCommand(const MyCommand&, const Header&); // copy constructor *MUST* be done
    virtual ~MyCommand(); // destructor, highly recommend
    virtual PostCPtr    clone(rebind_k, const Header&) const;  // CLONE must be present
    static void init_meta(); // meta definition, highly recommend

    // parameter accessors here
private:
    //  parameters

    //  delete the copy & move, constructors & operators
    MyCommand(const MyCommand&) = delete;
    MyCommand(MyCommand&&) = delete;
    MyCommand& operator=(const MyCommand&) = delete;
    MyCommand& operator=(MyCommand&&) = delete;
};
```

And to implement...
```
#include "MyCommand.hpp"
#include <yq/tachyon/tags.hpp> // to tag the properties
#include <yq/tachyon/api/CommandMetaWriter.hpp>

YQ_OBJECT_IMPLEMENT(MyCommand)

MyCommand::MyCommand(const Header&h, parameters...) : Command(h), m_parameters(parameters...)
{
}

MyCommand::MyCommand(const MyCommand&cp, const Header&h) : Command(cp, h), m_parameters(cp.m_parameters)
{
}

MyCommand::~MyCommand(){}

PostCPtr    MyCommand::clone(rebind_k, const Header& h) const
{
   return new MyCommand(*this, h);
}

void MyCommand::init_meta()
{
    auto w = writer<MyCommand>();
    w.description("This is my command");
    // and properties here (suggested)
    // tag them with kTag_Log to allow for the log utilities to pick up and spit them out
}
```

Adding properties tagged with the `kTag_Log` will let the logger box utility auto-print them to the logger along with the trace information.  (This can be useful.)

