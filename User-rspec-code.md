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
require 'rails_helper'

RSpec.describe User, type: :model do
  describe "User validations" do
    describe "validates the presence of expected attributes" do
      it "positive result" do
        expect(User.new(username: 'username', email: 'email@test.com', password: 'password'))
          .to be_valid
      end

      it "negative result, missing attributes" do 
        expect(User.new(username: 'username')).to_not be_valid
      end
    end

    describe "validates that username is unique, and more then 3 characters" do
      it "negative result, username to short" do 
        expect(User.new(username: 'us', email: 'email@test.com', password: 'password'))
          .to_not be_valid
      end

      it "negative result, username is not unique" do 
        user1 = User.new(username: 'username', email: 'email@test.com', password: 'password')
        user1.save
        user2 = User.new(username: 'username', email: 'email2@test.com', password: 'password')
        result = user2.save
        expect(result).to be(false)
      end
    end

    describe "validates that emails is valid and unique" do
      it "negative result email is not valid" do
        expect(User.new(username: 'username', email: 'test.com', password: 'password'))
          .to_not be_valid
      end

      it "negative result email is not unique" do
        user1 = User.new(username: 'username', email: 'email@test.com', password: 'password')
        user1.save
        user2 = User.new(username: 'username2', email: 'email@test.com', password: 'password')
        result = user2.save
        expect(result).to be(false)
        expect(user2.errors[:email]).to eq(['has already been taken'])
      end
    end

  end

  describe "validates that password is of valid length - 6 characters" do
    it "negative result, password to short" do 
      expect(User.new(username: 'username', email: 'email@test.com', password: 'pass'))
        .to_not be_valid
    end
  end
end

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

Should have 12 examples, 7 failures, and 2 pending

Now fix the failing tests

[Validation resources](https://guides.rubyonrails.org/active_record_validations.html)

### Write tests for the Users controller

```ruby

```

# Glossary
=>  `run command in terminal`
