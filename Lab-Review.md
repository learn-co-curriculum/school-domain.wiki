## Objectives

+ Create objects that initialize with default attribute values without taking in arguments
+ Define custom methods to update attributes
+ BONUS: Use the `||=` operator to assign variables without value. 

## Overview

Start with a stubbed out school class that takes a name on initialization and assigns it to an instance variable. 

```ruby
class School

  attr_reader :name

  def initialize(name)
    @name = name
  end

end
```

We want our School to have a roster, which we'll represent as a hash. We also want a method to update the roster, given a grade and student name. We can't do something like this:

```ruby
def roster
  {}
end
```

Because roster will return a new empty hash every time. Instead, we can instantiate our schools with an empty hash, use our reader method to return the hash, and update it in our other methods. 

```ruby
class School

  attr_reader :name, :roster

  def initialize(name)
    @name = name
    @roster = {}
  end
end
```

BONUS: Our students should be added to an array, but we need to check if the array exists before we add them. We can do this quickly using Ruby's `||=` operator, which only assigns value if the value is undefined.

```ruby
def add_student(grade, student)
  roster[grade] ||= []
  roster[grade].push(student)
end
```

This only assigns `roster[grade]` to an empty array if nothing was previously defined. 




