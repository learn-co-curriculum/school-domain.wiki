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


