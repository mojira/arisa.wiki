First, think about which module type is the best for the task you're trying to achieve.
* [Issue modules](#issue-modules-and-update-modules) are called once for every new issue.
* [Update modules](#issue-modules-and-update-modules) are called for every updated issue. Note that, due to technical limitations, it's possible that they are called multiple times per update.
* [Query modules](#query-modules) are called after `TASK_DELAY` seconds. They are intended for uses where it's desirable to run the module's JQL query yourself. Note that every additional query slows things down, so please avoid query modules whereever feasible.
* [Crash modules](#crash-modules) are called on updated issues, but only if the issue contains crash reports. The parsed crash reports are passed to the module as an argument. Just like **update modules**, they're sometimes called multiple times per update.

You will be creating the module in the Arisa namespace, so please add `Arisa::YourModule` to `config/modules.rb`. **The module won't be loaded otherwise**.

## Issue modules and update modules
```ruby
module Arisa
  # Write a short comment about what the module does.
  class YourModule # <-- don't forget to change the name
    def initialize(core, dispatcher)
      # If you want this to be an "Issue module":
      dispatcher.issue_modules << self
      # If you want this to be an "Update module":
      dispatcher.updtd_modules << self
      # Update modules are also triggered when a new issue is created,
      # so there's no need to use both types for a single module.
    end

    # Return a list of issue files this module uses. For example,
    # if you need to use issue.status, add the :status symbol to
    # this array. Many fields are included by default, but it's
    # a good idea to specify them anyways in case the default
    # behaviour changes. Please note that the field name is not
    # always identical to the name of the method you use to access
    # the field (for example `:attachment` [singular]
    # vs. `issue.attachments` [plural]). If you're not sure or
    # something isn't working, access the JIRA API manually through
    # your browser and make sure you're using the correct field name.
    # You can delete this method if you don't want to specify any fields.
    def fields
      [:attachment]
    end

    # [issue_modules]: This method runs whenever an issue is created.
    #                  The method will only run once per issue.
    # [updtd_modules]: This method runs whenever an issue is updated.
    #                  Please note that it might run multiple times.
    # If you're resolving issues:
    #     Use `return if issue.resolution`
    #     to make sure the issue is still open.
    # If you're creating comments:
    #     Use comment.exist? to check for identical comments first.
    def process(client, issue)
      # This example deletes all attachments on any issues it processes.
      issue.attachments.each(&:delete)
    end
  end
end
```

## Query modules
**Before you continue**: Query modules that run JQL queries manually use up a lot of additional bandwidth over the time, and slow things down quite a bit. If somehow possible, please use `issue_modules` or `updtd_modules`.

```ruby
module Arisa
  # Write a short comment about what the module does.
  class YourModule # <-- don't forget to change the name
    def initialize(core, dispatcher)
      dispatcher.query_modules << self
    end

    # Use this method to create your JQL query. The
    # method will be called every TASK_DELAY seconds.
    def query(client)
      # Keep your module's code clean by storing the query
      # in config/queries.conf and adding a reference here.
      query = QUERIES[:query_name]
      options = {
        max_results: JQL_RESULTS_DFL # Default number of results
        # Issue fields to request (like #fields for issue modules):
        fields: [:attachment]
      }

      client.Issue.jql(query, options).each do |issue|
        # Do something with 'issue'
        puts "I found #{issue.key}"
      done
    end
  end
end
```

## Crash modules
```ruby
module Arisa
  # Write a short comment about what the module does.
  class YourModule # <-- don't forget to change the name
    def initialize(core, dispatcher)
      dispatcher.crash_modules << self
    end

    # This method behaves exactly like the process method on
    # issue modules, except that this one also contains an
    # array of parsed crash reports for the issue. If no
    # reports are found, this method isn't called.
    # If you're resolving issues:
    #     Use `return if issue.resolution`
    #     to make sure the issue is still open.
    # If you're creating comments:
    #     Use comment.exist? to check for identical comments first.
    def process(client, issue, reports)
      # `reports.length` will never be zero because
      # this method wouldn't be called in that case.
      puts "#{issue.key} has #{reports.length} crash reports"
    end
  end
end
```

***

Not sure what to do next? Take a look at the [Module cheatsheet](Module-cheatsheet).