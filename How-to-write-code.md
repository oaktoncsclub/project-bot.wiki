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
- returns Mono<Void> (`reactor.core.publisher.Mono`)
- takes in Context (`win.oakcsclub.api.Context`)
- has no other arguments
- is static
- is public

The name of the method should be specific. Failure to follow these rules will result in nasty runtime errors with exceptions that are >1 page. :(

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
Flux<T> is 0 or more elements of T, which either completes, stays open forever, or crashes due to a exception
Mono<T> is 0 or 1 elements of T, which either completes with 0 or 1 element, never completes, or crashed due to an exception.

But for people with a basic understanding of Java, I would recommend using blocking. This means a couple things:

- if you have Mono<T> and you want T, you call .block()
- if you have Flux<T> and you want Mono<T>, you call .collectList()
- if you have Mono<T> and you want it to run but you don't want to wait for it to run, call .subscribe()

the general rule is that if you don't call .block() or .subscribe(), it won't run.
if you return a mono from a command, it will be ran.

In pure reactor programs, there is one call to .block() for the entire program.

There is one .block() call right now, but writing non-blocking commands is hard.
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

You may need to cast `MessageChannel` to another class to use some methods.
Here is a chart of that class higherarchy:
![image](https://cdn.discordapp.com/attachments/451125724766535710/583071759155068928/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3231303933383535323536.png)

A `Snowflake` object represents an internal discord ID. These ID's include the time they were created, and can be stored as `long`s. Try and use the wrapper class as much as possible.