The primary design driver comes from the ruby implementation. However, rust is not object oriented, and ruby is _extremely_ object oriented. This pushes us in a different direction.

## Modules

The following is a list of top level modules. (When this document is complete) Each module links to more in depth design documentation.

For now, these modules exist in the same repo. Some may move out as the project matures. This list should be considered a draft until we have a stable, usable implementation, and should mostly be used to understand the design in progress.

#### utilities

 - **db**: low level database connection code 
 - **identity**: functions to create identifiers
 - **clock**: a trait for accessing now, as well as generating / parsing timestamps
 - **stream_name**: tools for reading and writing stream name strings
 - **retry**: tools to work with re-running code when a known error occurs

#### core

 - **message_store**: Access to message db (link)
 - **messaging**: User facing tools for working with messages
 - **entity_store**: Projection of a stream into an entity, for use in handlers
 - **component**: Tools to observe a stream, and react to events
 - **component_host**: Run multiple consumers in their own threads

#### third party code

 - **chrono**: time library that is the defacto standard
 - **log**: facade for libraries that users can plug logging implementations into
 - **postgres**: sychronous postgres driver for rust
 - **openssl**: clib openssl ffi crate
 - **postgres-openssl**: ties postgres to openssl
 - **rand**: library for generating random sequences. Used by `identity`
 - **serde**: defacto standard serialization / deserialization library for rust.
 - **serde_json**: json support for serde
 - **thiserror**: utility to simplify error composition
 - **uuid**: uuid support

Not depended upon yet, but will almost certainly be in the future

 - **actix**: lightweight actor implementation

# Design Considerations

This is intended as a short primer on how we think about rust, as well as common idioms that will be seen in the codebase. It is less a style guide, and more a philosophy.

## Modern Procedural

Most languages in the current age are hard to pigeon hole, since they draw language features from multiple paradigms. But that being said, they have a "primary" paradigm, with affordences for other styles. Going against that primary paradigm means you are going against the grain of the language. You can do functional programming in ruby, or object oriented programming in clojure. In both cases, you will be doing the wrong thing, and not playing to the strengths of the language.

Rust is a procedural language with modern affordances. What does that mean?

Rust code should have minimal abstraction. It should be flexible, but linked together statically in a `main` function when a program starts. The main form of partitioning is a module. Modules should not reach deeply into other modules, instead respecting what is revealed by higher level interfaces. A higher level module is one closer to the top level, a lower level one is deeper. A high level module can and should coordinate with lower level modules to accomplish its purpose. A module _may_ refer to a sibling. But a module should almost never "know" about modules higher up. If you think of dependencies as arrows, all arrows should usually point in the same direction.

A "top level" module is one step down from the root. Their primary purpose is to expose an interface for code outside of that module to work with. If you find yourself deep in one module, reaching deep into another module, there is a good chance that boundaries are being violated and design needs to be re-thought.

```rust
// in evt::message_store::put
use crate::identity; // good
use crate::identity::uuid::v4; // bad (also this doesnt actually exist, just being used to illustrate the problem)
``` 

"Objects" exist, but should be seen as an "instantiation of a module", and not as a unit (like in OOP). Structs should either contain state for a module to function (like a database driver), or should be a custom, typed "value".

### Idioms

Below is the documentation of several common idioms found in this project. It may prove useful for people new to rust to familiarise themselves with this codebase.

### traits

The main form of compositional units in rust are traits. A trait can be viewed as an interface, it can also be viewed as a mixin. A trait is only "applied" to an object if it is in scope, and this property should be used to segregate the interfaces of modules.

##### `MessageStore` Example

[MessageStore](https://github.com/evt-rs/evt.rs/blob/master/src/message_store.rs#L32-L41) is the struct that contains the interface for working with the `message_store` module. You can see from its definition it contains 2 things: 1) Settings 2) A postgres client instance. These are common properties required by every behaviour exposed by `message_store`. 

[message_store::put::Put](https://github.com/evt-rs/evt.rs/blob/master/src/message_store/put.rs#L9-L23) is a trait that contains behaviour around storing low level [MessageData](https://github.com/evt-rs/evt.rs/blob/master/src/message_store.rs#L12-L21) value objects into message-db.

The [message_store::put::Put](https://github.com/evt-rs/evt.rs/blob/master/src/message_store/put.rs#L9-L23) trait is [implemented](https://github.com/evt-rs/evt.rs/blob/master/src/message_store/put.rs#L25-L43) for [MessageStore](https://github.com/evt-rs/evt.rs/blob/master/src/message_store.rs#L32-L41). That implementation is quite simple, it delegates to the [functions](https://github.com/evt-rs/evt.rs/blob/master/src/message_store/put.rs#L69-L107) where the behaviour resides, using values from the [MessageStore](https://github.com/evt-rs/evt.rs/blob/master/src/message_store.rs#L32-L41) struct.

If we examine this, our [function](https://github.com/evt-rs/evt.rs/blob/master/src/message_store/put.rs#L69-L107) is what you would expect in a procedural language. The [implementation](https://github.com/evt-rs/evt.rs/blob/master/src/message_store/put.rs#L25-L43) of the trait for the module struct is there as a convenience for the user. From the user perspective, if they want a "Message Store Putter" they would put this import in their code:

```rust
use evt::message_store::{MessageStore, Put};
```

The act of bringing the `Put` trait into scope "activates" the extensions it provides to the `MessageStore` interface.

Finally, if a user wants to provide their own implementation of a trait. This is quite simple, they write their own `impl Put for TheirStruct`. 

These properties of traits allow for a thin layer of flexibility, interface segregation, and composition over the static nature of procedures in namespaces.

##### `Clock` Example

Composition is better explained with the [Clock](https://github.com/evt-rs/evt.rs/blob/master/src/clock.rs) trait. 

```rust

pub mod controls;

use crate::{DateTime, Utc};

pub trait Clock {
    fn now(&self) -> DateTime<Utc> {
        Utc::now()
    }

    fn rfc3339(&self) -> String {
        self.now().to_rfc3339()
    }
}

#[cfg(test)]
mod tests {
    use crate::clock::{controls, Clock};
    use chrono::{DateTime, Utc};

    struct TestClock {
        now: DateTime<Utc>,
    }

    impl Clock for TestClock {
        fn now(&self) -> DateTime<Utc> {
            self.now
        }
    }

    #[test]
    fn creates_rfc3339_timestamps() {
        let now = controls::time();
        let expected = controls::rfc3339();

        let clock = TestClock { now };

        let time = clock.rfc3339();

        assert_eq!(expected, time);
    }
}
```

The `Clock` trait provides two things: 1) a way to attain the current time 2) a way to format that time as a string in a standardized way. 

Any struct can implement a `Clock` and gain this behaviour. Any trait can demand that `Clock` is also implemented, via the syntax `trait MyTrait: Clock {}`. This allows for methods attached to a trait to depend on methods defined on `Clock`. Finally, if a user wants to override a portion of that behaviour, they could do that easily in the `impl` block. This can be observed in the tests for `Clock`, changing `now()` to use a static value, instead of reading the system clock.

Via careful segregation of behaviour through traits, we can keep some measure of flexibility, albeit in a static way.
