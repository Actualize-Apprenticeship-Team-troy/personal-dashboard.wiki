See glossary at the bottom of this wiki
## Generate a User Model

=> `rails g model user username email encrypted_password salt`

=> `rails db:migrate`

## Generate the User Controller

=> `rails g controller users new create`

### Write tests for user model
Add the following to the user spec file
```ruby
# user_spec.rb
it { should validate_presence_of(:name) }
it { should validate_presence_of(:email) }
it { should validate_presence_of(:encrypted_password) }
```
create a factory for the user
```ruby
# spec/factory/users.rb
FactoryBot.define do
  factory User do
    name { Faker::Name }
    email 'foo@bar.com'
    password 'password'
  end
end
```
=> `rspec`

Should have 8 examples, 3 failures, and 2 pending
Now fix the failing tests

# Glossary
=>  `run command in terminal`
