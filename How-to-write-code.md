This project is structured into commands. Each command has some data. This data includes
- names (first is considered the main name)
- short help menu
- long help menu
- needed permission level
- the method that is ran

Now, there is a top-level interface [`Command`](https://github.com/oaktoncsclub/project-bot/blob/master/src/main/java/win/oakcsclub/api/Command.java).
This is an interface that has a method for each of these data elements. This can be pretty verbose, requiring a separate class for every command. 

Now, you can still write your own entire class. It's much preferred to use the annotations api, because it's much easier.

As an example, we are going to implement a `ping` command.

To use the annotations api create a class under
[`win.oakcsclub.commands`](https://github.com/oaktoncsclub/project-bot/tree/master/src/main/java/win/oakcsclub/commands)
or use an existing class. Classes can hold multiple commands.

For this, we will use the class `TestingCommands`. It doesn't matter that much.

You need to create a static method that follows very specific rules.
- returns Mono\<Void> (`reactor.core.publisher.Mono`)
- takes in Context (`win.oakcsclub.api.Context`)
- has no other arguments
- is static
- is public

The name of the method should be specific. Failure to follow these rules will result in nasty runtime errors with exceptions that are over 1 page.

To make this method a command, you need to add an *annotation*. Specifically, the `@CommandX` annotation.

If this is our method:
```java
public static Mono<Void> pingCommand(Context context){
    // code
}
```
our annotation goes on the line before the method
```java
@CommandX()
public static Mono<Void> pingCommand(Context context){
    // code
}
```
That still won't compile though - we need to add our data to the Command annotation.
This is data list names, help, and permission level
```java
@CommandX(names = {"ping"}, /* this is a list, with one element */
          shortHelp = "Time the connection to Discord", 
          longHelp = "...etc...",
          permissionsNeeded = PermissionLevel.MEMBER) // no simicolon
public static Mono<Void> pingCommand(Context context){
    // code
}
```
Now, the `CommandLoader` class will create an instance of `Command` that uses the values you put in the annotation.
This reduces redundancy and makes code look pretty good.

## Actually writing the command

Now, [discord4j](https://github.com/Discord4J/Discord4J/) uses something called
[reactor streams](https://projectreactor.io/).
This is a unique tool that minimizes thread blocking,
and is very helpful for optimizing programs with a lot of blocking api
calls that leave a thread waiting and doing nothing.

It's kinda complicated. It's somewhat like a monad, for people who know what that is.

you don't have to use it. If you want to use it, you can dm me (arson#5069) and I can send you the links to the docs and beginner guides.

here's a crash-course:

- `Flux<T>` is 0 or more elements of T, which either completes, stays open forever, or crashes due to a exception.
- `Mono<T>` is 0 or 1 elements of T, which either completes with 0 or 1 element, never completes, or crashed due to an exception.

But for people with a basic understanding of Java, I would recommend using blocking. This means a couple things:

- if you have `Mono<T>` and you want `T`, you call `.block()`
- if you have `Flux<T>` and you want `Mono\<T>`, you call `.collectList()`
- if you have `Mono<T>` and you want it to run but you don't want to wait for it to run, call `.subscribe()`

the general rule is that if you don't call `.block()` or `.subscribe()`, it won't run.
if you return a mono from a command, it will be ran.

In pure reactor programs, there is one call to `.block()` for the entire program.

There is one `.block()` call right now, but writing non-blocking commands is hard.
Nobody is expecting you too, so don't worry about it.

**If you don't know what to return for your method, just `return Mono.empty()`**

## A quick overview on the `Context` class
```java
// a simplified list of variables
class Context {
    final Message message;
    final PermissionLevel highestPermission;
    final String content;
    final String prefixUsed;
    final String commandNameUsed;
[..]
```
Now, there is three Strings here that make up the message content.
For example,
```
>>>>>help ping
  |    |   |\- getArguments()
  |    |\----- commandNameUsed
  |\---------- prefixUsed
```
`Message` is a `discord4j` class that contains all the information about the message

Some methods in it return `Optional<T>`. **this means it may or may not have that information, and calling `.get` without checking `.isPresent` will someday crash your command**

A `Snowflake` object represents an internal discord ID. These ID's include the time they were created, and can be stored as `long`s. Try and use the wrapper class as much as possible.

If you want to send a message, call `Context#createMessage` and handle accordingly (block/subscribe/return).

Now, let's write the code.
First, we need to create a message.
We want, for the ping command, to get the delta time between the user's message and this message.
```java
@CommandX(names = "ping-blocking",shortHelp = "ping but use blocking code",
        longHelp = "this ping implementation blocks a thread until it completes.")
public static Mono<Void> pingCommandBlocking(Context context){
    Message m1 = context.createMessage("Pinging....").block();

}
```
Let's check for null.
This will prevent `NullPointerException`s from being thrown,
and instead it will contain a more descriptive error message.

```java
@CommandX(names = "ping-blocking",shortHelp = "ping but use blocking code",
    longHelp = "this ping implementation blocks a thread until it completes.")
public static Mono<Void> pingCommandBlocking(Context context){
    Message m1 = context.createMessage("Pinging....").block();
    if(m1 == null){
        throw new IllegalStateException("message1 can not be null");
    }
}
```
Now, let's compare times
```java
long msPing = m1.getTimestamp().toEpochMilli() - context.message.getTimestamp().toEpochMilli();
```
and then we need to edit the message we sent to include the time we got.
The `Message` class has an `edit` method that takes in a `Consumer<MessageEditSpec>`

Now, you could write an entire anonymous class to deal with this, like this.
```java
m1.edit(new Consumer<MessageEditSpec>() {
    @Override
    public void accept(MessageEditSpec messageEditSpec) {
        messageEditSpec.setContent("Ping" + msPing + "ms");
    }
}).block();
```
But this is verbose, and only has one line of actual functionality.

You should instead use a [lambda](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)!

Lambda's an essential tool to writing good Java code on a larger scale.
Here's the edit call rewritten using one.
```java
m1.edit(spec -> spec.setContent("Ping:" + msPing + "ms")).block();
```
see? much better.

You can find a lot of examples of lambdas in the `Main.java` file.
For example, the `loadCommands` is entirely made up of, sometimes nested, lambdas.


And finally, we need to return something.
Any mono will work, but `Mono.empty()` is probably the best call.