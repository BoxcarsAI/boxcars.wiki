
## What is it?
This boxcar enables the engine to make calls to a SQL Database.

## Why do you use it?
Use this box car when you want to ask questions of data in the database.

## How do you use it?



```ruby
# run a Train for an Active Record
boxcars = [Boxcars::ActiveRecord.new]
train = Boxcars.default_train.new(boxcars: boxcars)

puts train.run "How many tickets does Pedro have open?"
```
