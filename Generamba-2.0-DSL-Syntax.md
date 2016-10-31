### Warning: this is just a discussion, these features aren't implemented yet!

```ruby
# Different ways of importing plugins - from local path and remote git repository
# There'll be multiple types of plugins: for saving files, validating the environment and custom actions.
ramba_import_local('path')
ramba_import_git('git', 'branch')

# Here we define custom variables and do any other actions. Called before any 'ramba'.
before_all do |options|
  options[:company] = Rambler&Co
  options[:project_name] = LiveJournal
  options[:xcodeproj_path] = LiveJournal.xcodeproj
  options[:project_targets] = [LiveJournal1, LiveJournal2]
  options[:test_target] = LiveJournalTests
end

# This is called by `generamba viper_module`
desc "Creates a simple VIPER module"
ramba :viper_module do |options|
  # That's a pre-generation hook. 'plugin_validate_name' - is a custom plugin which includes an environment validation logic.
  # A common example - verifying packages versions.
  validate :plugin_validate_name do |options|
    option[:some_option] = '456'
    any_custom_action()
  end

  gen :template_name do |options|
    option[:some_option] = '123'
    any_custom_action(parameter1)
  end

  # That's a post-generation hook. 'file_system' is a plugin capable of saving generated content, whih is passed automatically, in the filesystem.
  save :file_system do |options|
    option[:some_option] = '789'
  end

  # Another one hook of type 'save'. It's a clean way of using it without defining any custom block.
  # In this example it saves generated content to xcode project
  save :xcode_proj
end

desc "Creates a new Xcode project"
ramba :create_project do |options|
  sh("liftoff") # Calling a shell script which invokes a 'liftoff' utility
  add_pods(["Typhoon", "MagicalRecord"]) # A custom action which installs new packages

  gen :app_delegate do |options|
    options[:template_name] = 'AppDelegate'
  end

  gen :core_data_stack do |options|
    options[:template_name] = 'core_data_stack_template'
  end

  save :file_system
  save :xcode_proj
end

# It's called after each 'ramba' execution
after_all do |options|
  # Some logic here
end

# It's called in case of an error in any 'ramba'
error do |options|
  # Some error handling logic here
end
```

### Some diagrams

`ramba viper_module`

![](http://i.imgur.com/yxjTxHZ.png)

`ramba create_project`

![](http://i.imgur.com/e1zz30K.png)