```ruby
# user_spec.rb
it { should validate_presence_of(:name) }
it { should validate_presence_of(:email) }
it { should validate_presence_of(:password_digest) }
```
```ruby
# spec/factory/users.rb
FactoryBot.define do
  factory Uuser do
    name { Faker::Name }
    email 'foo@bar.com'
    password 'password'
  end
end
```
