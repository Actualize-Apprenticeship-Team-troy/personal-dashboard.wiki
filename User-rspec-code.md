```ruby
# user_spec.rb
it { should validate_presence_of(:name) }
it { should validate_presence_of(:email) }
it { should validate_presence_of(:password_digest) }
```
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

`mkdir spec/support`

`touch spec/support/controller_spec_helper.rb`

```ruby
#spec/support/controller_spec_helper.rb
module ControllerSpecHelper
  # generate tokens from user id
  def token_generator(user_id)
    JsonWebToken.encode(user_id: user_id)
  end

  # generate expired tokens from user id
  def expired_token_generator(user_id)
    JsonWebToken.encode({ user_id: user_id }, (Time.now.to_i - 10))
  end

  # return valid headers
  def valid_headers
    {
      "Authorization" => token_generator(user.id),
      "Content-Type" => "application/json"
    }
  end

  # return invalid headers
  def invalid_headers
    {
      "Authorization" => nil,
      "Content-Type" => "application/json"
    }
  end
end
```

for us to use this code above we need to include these files in `rails_helper.rb`

add `require 'support/controller_spec_helper'` at the top level

```ruby
RSpec.configure do |config|
  config.include ControllerSpecHelper
  # [...]
end
```

- now we are ready to roll with some tests

`mkdir spec/auth`

`touch spec/auth/authorize_api_request_spec.rb`

```ruby

```
