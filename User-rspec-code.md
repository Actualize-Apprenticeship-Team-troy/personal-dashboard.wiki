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

NOTE: work in progress below do not move past this point
```ruby
require "rails_helper"

RSpec.describe ApplicationController, type: :controller do
  # create test user
  let!(:user) { create(:user) }
   # set headers for authorization
  let(:headers) { { 'Authorization' => token_generator(user.id) } }
  let(:invalid_headers) { { 'Authorization' => nil } }

  describe "#authorize_request" do
    context "when auth token is passed" do
      before { allow(request).to receive(:headers).and_return(headers) }

      # private method authorize_request returns current user
      it "sets the current user" do
        expect(subject.instance_eval { authenticate_request }).to eq(user)
      end
    end

    context "when auth token is not passed" do
      before do
        allow(request).to receive(:headers).and_return(invalid_headers)
      end

      it "raises InvalidToken error" do
        expect { subject.instance_eval { authenticate_request } }.
          to raise_error(ExceptionHandler::InvalidToken, /Nil JSON web token/)
      end
    end

    context "when auth token is missing parts" do
      before do
        allow(request).to receive(:headers).and_return(invalid_headers)
        invalid_headers["Authorization"] = 'ljdfsjkldfs'
      end

      it "raises MissingToken error" do
        expect { subject.instance_eval { authenticate_request } }.
          to raise_error(ExceptionHandler::InvalidToken, /Not enough or too many segments/)
      end
    end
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
