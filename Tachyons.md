Tachyons are the fundamental heavy object in the library.  They generally reside on a thread, get ticked, have state, and will send/receive posts.

## Lifecycle

### Creation

Tachyons are generally created via the static method helpers.
```
   // create & schedule on the current thread
   Ref<MyTachyon> tac = Tachyon::create<MyTachyon>( /* constructor arguments */ );          

   
   // create & schedule on a different thread (auxillary for the example)
   Ref<MyTachyon> tac = Tachyon::create_on<MyTachyon>( AUX, /* constructor arguments */ );

   // create & schedule a child tachyon on the same thread as the parent
   Ref<MyTachyon> tac = someTachyon -> create_child( /* constructor arguments */ );
```

### Setup

Setup is the chance the tachyon has to build itself up, and can wait for excitement.

_Note: If your class isn't particular caring, you can omit this override, let the base class handle it._

```
    Execution MyTachyon::setup(Context&ctx)
    {
        Execution ex = MyBase::setup(ctx);
        if(is_error(ex))  
            return ex;  // which will send us straight into teardown
        
        if(needs_to_wait)
            return WAIT;
        if(danger_ahead)
            return ABORT; // which also sends us straight into teardown

        return ACCEPT;    // explicitly gets us ticking
        return {};        // implicitly gets us ticking
    }
```

### Ticking

This is the normal tick mode.

_Note: This only needs to be present if you're doing work, the default underlying tick is fine if you've got nothing._

```
    Execution MyTachyon::tick(Context& ctx)
    {
        Execution ex = MyBase::tick(ctx);
        if(is_error(ex))
            return ex;  // sends us into teardown/destruction
    
        /* do my action */

        return {}; // continue normally
        return TEARDOWN; // We're done, onto teardown
    }
```

### Teardown

This is the destruction phase, and the thread will call the teardown method.

```
    Execution MyTachyon::teardown(Context& ctx)
    {
        // do teardown
        return WAIT; // if I need more time... (ie, waiting for a reply before this tachyon terminates)

        return MyBase::teardown(ctx);  // most likely order
    }
```

### Deletion

Final phase, done by the thread itself.

## Messages

### Slots

Upon receiving a message, all message slots are called _FIRST_ in the order the messages are put into the mailbox.

```
   void MyTachyon::on_my_command(const MyCommand& cmd)  // OR...
   void MyTachyon::on_my_command(const Ref<const MyCommand>& cmd)
   {
       /* react */
   }
   void MyTachyon::init_meta()
   {
       auto w = writer<MyTachyon>();
       w.slot(&MyTachyon::on_my_command);
   }
```

// and more to come... getting some of this down.



