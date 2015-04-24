Here's a relatively trivial example of how to add new Ruby functionality - in this case, adding a simple MUSH command that uses the [Github API](http://developer.github.com/v3/) to show the number of open issues on the [wcnh](https://github.com/tkrajcar/wcnh) repo.

### Step 1: Set up directories and Gemfile:
The Ruby systems are split into `lib` and `remote` directories. The `lib` directory contains all of the supporting methods and so on; the `remote` directory just has simple passthroughs to call the underlying methods. This provides an elementary security against arbitrary code being executed. In this case we'll skip the `lib` portion and just work directly in the `remote` directory, so create a `systems/remote/github` directory.

Since this project depends on the [github\_api](https://github.com/peter-murach/github) gem, you should also add that to the `Gemfile` in the project root, and run `bundle` to install it.

### Step 2: Set up our Ruby module files
In your new `systems/remote/github` directory, create a file named `Github.rb` (caps matters!). The Ruby JSON client matches names from MUSH requests very strictly, so this structure (`remote/Module.rb`) is important.

For the contents of this file, let's start with something very simple:

```
module Github
  PennJSON::register_object(self)

  def self.pj_pennjson_issue_count
    "Hello!"
  end
end
```

At this point, you should be able to start the MUSH, login as #1, and be able to do the following (if you get a #-1 instead, check `game/logs/json-server.log` for more information):

    think [rpc(Github.pennjson_issue_count)]
    >> Hello!

So, what happened here? Here's a quick rundown of our new `Github.rb`:

```
module Github
```

As you may have already guessed, this needs to match the filename (Github.rb) and forms the part before the `.` in the call to `rpc()`.

```
  PennJSON::register_object(self)
```

This is a required call for all of your modules to make them available to PennJSON - this is one half of how we prevent arbitrary code from being executed.

```
  def self.pj_pennjson_issue_count
    "Hello!"
  end
```

All method names that are to be called from PennMUSH need to start with `pj_` (this is the other half of arbitrary code execution protection). They also **all need to return a ``String`` object** - all input in and out of the Ruby layer is via ``String``. Returning anything else will get you a ``#-1 INTERNAL ERROR``.

### Step 3: Using the `github_api` gem
Now that you've seen the basics of communication between PennMUSH and the Ruby client, alter the contents of your `Github.rb` file to be:

```
require 'github_api'
module Github
  PennJSON::register_object(self)

  def self.pj_pennjson_issue_count
    repo = Github.repos.get 'tkrajcar', 'pennjson'
    repo.open_issues_count.to_s
  end
end
```

Now we've got some code that actually uses the `github_api` gem. The `Github.repos.get` method is documented in [the github\_api docs](http://developer.github.com/v3/repos/#get). You should be able to start your MUSH, login as #1, and run:

    think [rpc(Github.pennjson_issue_count)]
    >> 0 - or possibly a different number if there are some issues :)

Great! But let's say we want to put this on a global:

    @create Github Global
    >> Created: Object #3.
    @set #3=!no_c
    >> Github Global - NO_COMMAND reset.
    &cmd.issue_count #3=$+issues:@pemit %#=[rpc(Github.pennjson_issue_count)]
    >> Github Global/CMD.ISSUE_COUNT - Set.
    @tel #3=#2
    >> Teleported.
    +issues
    >> #-1 PERMISSION DENIED

What happened here? Since `rpc()` calls might be computationally expensive, we don't let just any mortal object kick them off. The executor object needs to have a `WIZARD` flag.

    @set #3=wiz
    >> Github Global - WIZARD set.
    +issues
    >> 0

It works! One thing - right now, our code is all in the `pj_` method. This is fine for this simple example, but for more complex things, you should write your code so that the MUSH-interface stuff is separated out and the 'innards' of your code are all in a `lib/` directory - and the `remote/` directory just does very basic calls into `lib/`. This allows for you to test the code locally before going through the MUSH layer.

### Step 4: Adding some MUSH calls
This is a good start, but it would be nice if our method allowed you to pull issue count from any repo, not just the pennjson repo, and if it only showed the count for #1 (okay, contrived example, but bear with me). Let's add a new method to `Github.rb` (inside the `module` definition:)

```
  def self.pj_any_issue_count(repo_name)
    if R["enactor"] == "#1"
      repo = Github.repos.get 'tkrajcar', repo_name
      "Hello O Godly One, your issue count is #{repo.open_issues_count} and your lastsite was #{R.xget(R["enactor"],"lastsite")}."
    else
      "Hello #{R.penn_name(R["enactor"])}, you've been connected since #{R.xget(R["enactor"],"last")}."
    end
  end
```

Outside of the method (but inside the `module` definition), also add this line:

```
  R = PennJSON::Remote
```

Once you add these, run `@rpc stop` as a Wizard to stop the RPC server (and thereby force reloading the code). It will automatically start the next time a `rpc()` call is made.

Let's add the softcode to trigger this command, and give it a try:

```
    &cmd.issue_any #3=$+issues *:@pemit %#=[rpc(Github.any_issue_count,%0)]
    >> Github Global/CMD.ISSUE_ANY - Set.
    +issues wcnh_mush
    >> Hello O Godly One, your issue count is 0 and your lastsite was localhost.
    +issues wcnh_mush [as a mortal]
    >> Hello MortalMan, you've been connected since Mon Jul 29 04:27:43 2013.
```

As you may have figured out by now, the `PennJSON::Remote` object is your key to calling PennMUSH functions and finding your enactor, executor, and caller. Running `R.anything()` is the equivalent of running `[anything()]` on the game. As with the overall method, strings in, strings out. One oddity you may have noticed: why `R.penn_name()` instead of `R.name()`? Answer: because `name` is a reserved word in Ruby. So, you can do `R.penn_anything()` as an alternate way to call `name()` or any other Penn function that has a name that's a Ruby reserved word.

This is purposefully a very simple example, and considerably more complex things are possible - interacting with external servers, storing and retrieving data in pretty much any storage system imaginable, etc. For example, the WCNH code uses MongoDB with the [Mongoid](http://mongoid.org/) gem extensively as a datastore, since MongoDB is better-suited to the way I designed the systems than a SQL/relational storage. There's also a basic implementation (in [systems/lib/web](https://github.com/tkrajcar/wcnh/tree/master/systems/lib/web)) of interacting with the game's website to create user accounts.

Also note that since this code relies on an external web API, it's kind of slow - you probably noticed a delay after executing your `rpc()` from when it came back. The whole game is blocked during that time, so it's a much better idea to do your external interactions (other than trivial ones) in a separate process, and populate a database, or use an external message queue or something like that.

It's also worth mentioning if you're going to write a lot of Ruby systems, you really should start with `wcnh` as a base - there's a lot of things you will find useful:

* A [dev console/REPL](https://github.com/tkrajcar/wcnh/blob/master/wcnh) for easy systems testing and data interactions
* An [autoloader](https://github.com/tkrajcar/wcnh/blob/master/systems/lib/wcnh.rb) (required at the top of every file) to make sure all files are loaded properly, set global configurations, and add some handy formatting
* A [module for ANSIfying](https://github.com/tkrajcar/wcnh/blob/master/systems/lib/penncolor.rb) which allow you to do things like `"Hello!".bold.green` and have it come out in proper PennMUSH ANSI
