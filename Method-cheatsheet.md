This article lists useful classes and methods for module authors or people who are modifying the bot.

## Text snippets
See `util/ext/snippets`.
The base class for text snippets is `Snippet`. Do not use it directly, instead, create a child class. The child classes `Response` (for `responses/`) and `Template` (for `templates/`) are already available.

You can use snippets like this:
```ruby
comment = Response.new('incomplete', 'generic')
comment.base   # ==> '/usr/lib/arisa/responses'
comment.exist? # ==> true (false for missing snippet files)
comment.body   # ==> 'This issue is incomplete blah blah'
```
There are also the methods `valid?` and `valid!` for making sure that `Snippet` only reads files from the `comment.base` directory. However, the `Snippet` class performs these checks automatically and you probably won't need them.

## Extensions
Arisa patches many existing classes to add new methods to them.  
You can find these additional methods in the `util/ext` directory.

### Hash

#### Filters
Adds `Hash.traverse()`, which allows you to access nested values in hashes without throwing an exception if one of the parent values is `nil`.
```ruby
{}.traverse('universe', 'planet', 'molecule') # ==> nil
```

### JIRA Resources

#### Issue transitions
```ruby
issue.transition('Resolve Issue')
issue.transition('Resolve Issue', update:{comment:[add:{body:'Resolved'}]})
```

#### Versions
```ruby
version.released? # ==> Whether the version is released according to
                  #     VERSION_UNRELEASED_REGEXP (config/versions.rb)
version.type      # ==> :release, :snapshot or nil if unknown
```
This class also allows you to use the `<=>`, `==`, `<` and `>` operators to compare two versions. If release dates are set on both versions, they are compared. Otherwise, the `VersionName` classes are compared. See `util/versions/version_name.rb` for more information.

#### Issue link
Allows you to create links between two issues.  
The following example has been taken from `modules/duplicates.rb` and slightly modified.
```ruby
def link_data(issue_key, parent_key)
  {
    type:         { name: 'Duplicate' },
    inwardIssue:  {  key:  issue_key  },
    outwardIssue: {  key:  parent_key }
  }
end

data = link_data('MC-123', 'MC-297')
client.IssueLink.build.save(data)
```

### String

#### Filters
Adds the `squish` and `squish!` modules from [Ruby on Rails](https://github.com/rails/rails).

#### Inflections
Adds the `symbolify` and `symbolify!` methods, which convert the string to lower case, remove leading/trailing whitespace and replace invalid characters with an underscore. You can use `#to_sym` on the result of these methods to create an actual symbol.
```ruby
result = "\t Hello there ".symbolify # ==> 'hello_there'
result.to_sym                        # ==> :hello_there
```

## Comments
You can use the `Comment` class in `util/comment.rb` for manipulating comments.
```ruby
reply = Comment.new(issue, 'This issue is still incomplete. Example text. Blah.')
reply.exist? # ==> Whether an identical comment already exists
reply.save   # ==> Posts the comment on the issue
```

## Crash reports
You can use the `CrashReport` class in `util/crash_report.rb` for parsing crash reports.
```ruby
reports = CrashReport.parse(long_text)   # ==> array of parsed CrashReports
report  = CrashReport.new(single_report) # ==> parses a single report
report.data       # ==> parsed values
report.stacktrace # ==> stack traces on the crash report
report.data.traverse(:system, :is_modded) # ==> "Definitely; Client brand changed to 'moo'"
```
Crash report sections are customizable in `config/crash_report.rb`.

## Guidelines
The class `Guidelines` in `util/guidelines.rb` checks if issues comply with the issue reporting guidelines. In other words, this currently only checks for incomplete issues.
```ruby
Guidelines.complete?(issue) # ==> Whether 'issue' is complete
```

## Issue parser
The `IssueParser` class in `util/issue_parser.rb` is used internally by the `Dispatcher` to obtain a list of crash reports for an issue by parsing different issue fields using `CrashReport.parse(..)` and merging the outputs.

## Issue pool
The `IssuePool` class in `util/issue_pool.rb` is used internally by the `Dispatcher` to obtain a list of new, unprocessed issues and issues that have recently been updated.

## Transition
The `Transition` class in `util/transition.rb` provides methods for retrieving a list of available transitions for an issue.
```ruby
Transition.all(client, issue)       # ==> Array of all possible transitions for the issue
Transition.get(client, issue, name) # ==> Returns the transition with the given name, or nil
```

## Logging
The `Client.log` method can be used to print a log message. `issue.log` calls `Client.log` but adds the issue key at the beginning of the message.  
There are three different levels for log messages:
* `:verbose` messages are only shown if the bot was started using `-v` or `--verbose`.
* `:info` messages are shown by default.
* `:error` messages are shown even if the bot was started using `-q` or `--quiet`. Unlike the other types, these messages are printed to `stderr` instead of `stdout`.
 
Code sample:
```ruby
Client.log :verbose, 'Starting the bot' # prints 'Starting the bot' if --verbose
issue.log :info, 'Updating labels'      # prints '[KEY-12345] Updating labels'
```

***

If this article didn't answer your question, try looking at modules that solve the same problem or try searching the source code. You could also check the documentation of jira-ruby and the JIRA API itself.